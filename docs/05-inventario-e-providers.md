# Gestão de inventário de recursos fornecidos por APIs de terceiros

O desafio central: **você revende um inventário que não é seu, que muda sem
te avisar, e que vários clientes querem ao mesmo tempo.** Toda a engenharia
de inventário gira em torno de reconciliar uma *visão local em cache* com a
*verdade remota* de um ou mais providers.

## 1. Anti-corruption layer: um adapter por provider

Nunca deixe o jargão do provider vazar para o domínio. Cada upstream ganha
um **adapter** que implementa uma interface canônica:

```typescript
interface ProviderAdapter {
  // catálogo & disponibilidade
  listCatalog(): Promise<CanonicalProduct[]>;
  getAvailability(sku: string): Promise<number>;

  // ciclo de vida do recurso
  allocate(sku: string, idempotencyKey: string): Promise<Allocation>;
  getStatus(externalId: string): Promise<AllocationStatus>;
  release(externalId: string): Promise<void>;

  // saúde
  healthCheck(): Promise<HealthReport>;
  // verificação de assinatura de webhook do provider
  verifyWebhook(req: RawRequest): WebhookVerification;
}
```

Vantagens:

- Trocar/adicionar provider = escrever um adapter, sem tocar no núcleo.
- Cada adapter encapsula auth, formato, paginação, rate-limit e *quirks* do
  provider.
- O núcleo só conhece `CanonicalProduct`, `Allocation`, `AllocationStatus`.

## 2. Sincronização de catálogo e disponibilidade

Inventário externo não é confiável em tempo real para *toda* request — você
o **espelha em cache** com graus de frescor diferentes:

```mermaid
flowchart TB
    subgraph Sync["Pipeline de sincronização"]
        S1["Scheduler<br/>(cron)"]
        S2["Catalog Sync Worker"]
        S3["Availability Poller<br/>(mais frequente)"]
    end
    UP["Providers (APIs)"]
    DB[("provider_product_map<br/>cost, available_qty, synced_at")]
    CACHE[("Redis<br/>preço+disponibilidade quentes")]

    S1 --> S2 --> UP
    S2 --> DB
    S1 --> S3 --> UP
    S3 --> DB
    DB --> CACHE
    CACHE --> API["Catalog API (markup aplicado)"]
```

Estratégia de frescor em camadas:

| Dado | Frescor | Mecanismo |
|---|---|---|
| Lista de produtos/serviços/países | minutos–horas | sync periódico completo |
| Custo (preço upstream) | minutos | sync periódico + webhook se houver |
| Disponibilidade (quantidade) | segundos–minutos | poller frequente + decremento local otimista |
| Disponibilidade no momento da compra | *agora* | confirmada na hora da `allocate()` |

**Regra de ouro:** a vitrine mostra disponibilidade *em cache* (rápida e
"boa o suficiente"), mas a **verdade só existe no momento do `allocate()`**.
Se o `allocate` falhar por indisponibilidade, você trata graciosamente
(failover ou reembolso) — nunca prometa estoque baseado só no cache.

## 3. Roteamento e failover entre providers

O "maior taxa de sucesso" da vitrine vem daqui: o mesmo produto canônico
pode ser servido por vários providers. Um **roteador** escolhe o melhor.

```mermaid
flowchart TB
    REQ["Ordem para produto X"]
    ROUTER{"Provider Router"}
    REQ --> ROUTER
    ROUTER -->|"1ª opção:<br/>menor custo + saudável"| PA["Provider A"]
    ROUTER -->|"falhou/sem estoque"| PB["Provider B"]
    ROUTER -->|"falhou"| PC["Provider C"]
    PA -->|sucesso| OK["Allocation"]
    PB -->|sucesso| OK
    PC -->|todos falharam| FAIL["FAILED -> estorna saldo"]
```

Critérios de roteamento (combináveis num score):

1. **Disponibilidade** em cache.
2. **Custo** (otimiza margem — pega o mais barato que entrega).
3. **Saúde** (`health_score`, circuit breaker — evita provider degradado).
4. **Prioridade/contrato** (`provider.priority`).
5. **Taxa de sucesso histórica** por produto (aprende com os dados).

```typescript
async function provision(order: Order): Promise<Allocation> {
  const candidates = await router.rank(order.productId); // ordenados por score
  for (const provider of candidates) {
    if (breaker.isOpen(provider.id)) continue;            // circuit breaker
    try {
      const alloc = await provider.adapter.allocate(
        provider.externalSku,
        order.id,                  // idempotency key estável
      );
      breaker.recordSuccess(provider.id);
      return alloc;
    } catch (e) {
      breaker.recordFailure(provider.id);
      if (isRetryableOnNextProvider(e)) continue;          // tenta o próximo
      throw e;
    }
  }
  throw new NoInventoryError(order.productId);              // -> FAILED + estorno
}
```

## 4. Circuit breaker e saúde de provider

Um provider lento/quebrado pode derrubar sua latência e travar workers.
Proteja-se:

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: taxa de erro > limiar
    Open --> HalfOpen: após cooldown
    HalfOpen --> Closed: chamadas de teste OK
    HalfOpen --> Open: teste falhou
    note right of Open
        Requests falham rápido,
        roteador pula este provider.
        health_score derruba prioridade.
    end note
```

- Mantenha `health_score` por provider (média móvel de sucesso/latência).
- Alimente o roteador com ele → degradação **gradual**, não binária.
- Exponha no admin (ver `07`) para a operação intervir.

## 5. Prevenção de dupla alocação e vazamento de inventário

Dois bugs caros nesse domínio:

1. **Dupla venda do mesmo item:** dois workers alocam e o provider devolve o
   mesmo recurso → a `UNIQUE(provider_id, external_id)` em
   `provider_allocation` faz o segundo `INSERT` falhar, e o worker trata como
   conflito (libera e reroteia). Idempotência na `allocate()` (passando
   `order.id`) ajuda o próprio provider a deduplicar.
2. **Inventário vazado (segurado sem uso):** ordem alocou recurso mas o
   cliente sumiu. O **worker de expiração** varre `provider_allocation` com
   `expires_at < now()` e ordens em `WAITING` estouradas → chama
   `release()` no provider (devolve estoque) e `RELEASE` no ledger (devolve
   saldo). Sem isso, você paga por inventário ocioso.

## 6. Reconciliação de inventário (loop de fechamento)

Periodicamente, um worker compara *suas* alocações ativas com as do provider:

- Alocação ativa local que o provider já encerrou → finaliza localmente
  (entrega resultado se houver, ou expira + estorna).
- Alocação no provider sem correspondência local → órfã: registra, alerta,
  libera (evita pagar por algo que ninguém pediu).

Esse loop é o equivalente, no inventário, da conciliação financeira do
`08` — fecha a lacuna entre "o que eu acho" e "o que de fato existe lá fora".
