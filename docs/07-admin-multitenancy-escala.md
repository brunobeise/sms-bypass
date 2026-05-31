# Painel administrativo, API multi-tenant e escala

## 1. Painel administrativo (back office)

O painel é o **cockpit operacional**. Sem ele, a operação vira suporte
manual no banco de produção. Domínios que ele cobre:

```mermaid
flowchart TB
    subgraph Admin["Back office"]
        A1["Ordens<br/>busca, estado, forçar estorno/retry"]
        A2["Clientes & carteiras<br/>extrato, ajuste manual auditado"]
        A3["Catálogo & preços<br/>markup, ativar/desativar produto"]
        A4["Providers<br/>saúde, prioridade, ligar/desligar"]
        A5["Financeiro<br/>conciliação, estornos, fechamento"]
        A6["Filas & DLQ<br/>reprocessar, ver presos"]
        A7["Métricas<br/>margem, conversão, sucesso por provider"]
        A8["Auditoria<br/>quem fez o quê"]
    end
```

Funcionalidades operacionais essenciais:

- **Ordem stuck → ação manual:** reprocessar, forçar expiração, estornar.
  Toda ação grava `audit_log` com `actor=admin:<id>`.
- **Ajuste de saldo:** sempre via lançamento `ADJUST` no ledger (nunca
  `UPDATE` direto), com motivo obrigatório → rastreável.
- **Kill switch de provider:** desligar um provider degradado em 1 clique
  (muda `provider.status`), e o roteador para de usá-lo.
- **Painel de DLQ:** ver mensagens mortas, inspecionar payload, reprocessar.
- **RBAC:** papéis `support` (lê, estorna dentro de limite), `ops` (mexe em
  provider/catálogo), `finance` (concilia), `superadmin`. Toda ação sensível
  exige razão e fica auditada.
- **Segregação de funções + 4-eyes** para ações de alto valor (ex.: estorno
  acima de limite exige segundo aprovador).

## 2. API multi-tenant

A vitrine é só uma face. O ativo de plataforma é poder operar **vários
revendedores/marcas** (white-label) e **clientes de API** sobre a mesma
base. Decisões-chave:

### 2.1 Modelo de isolamento de dados

```mermaid
flowchart TB
    subgraph "Opções de isolamento"
        O1["Shared DB, shared schema<br/>tenant_id em toda tabela + RLS"]
        O2["Shared DB, schema por tenant"]
        O3["DB por tenant"]
    end
    O1 -->|"padrão recomendado p/ começar"| REC["Simples, barato, escala bem<br/>até milhares de tenants"]
    O2 -->|"isolamento médio"| MED["Mais ops, migrations multiplicadas"]
    O3 -->|"clientes enterprise/regulados"| ENT["Isolamento máximo, custo alto"]
```

Recomendado: **shared schema + `tenant_id` em todas as tabelas + Row Level
Security (RLS) do Postgres** como rede de segurança contra vazamento entre
tenants.

```sql
-- RLS: garante no banco que uma query só vê o tenant do contexto
ALTER TABLE "order" ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON "order"
  USING (tenant_id = current_setting('app.tenant_id')::uuid);

-- A aplicação seta o contexto por request/transação:
-- SET LOCAL app.tenant_id = '<uuid-do-tenant>';
```

Isso transforma "esqueci o `WHERE tenant_id` numa query" de **vazamento de
dados** em **zero linhas** — defesa em profundidade.

### 2.2 Resolução de tenant e autenticação

```mermaid
flowchart LR
    REQ["Request"] --> RES{"Tenant resolver"}
    RES -->|"API key (hash)"| T1["tenant via api_key"]
    RES -->|"subdomínio/domínio"| T2["tenant via host (white-label)"]
    RES -->|"JWT claim"| T3["tenant via token"]
    T1 & T2 & T3 --> CTX["Set app.tenant_id<br/>+ scopes + rate-limit"]
    CTX --> APP["Handler"]
```

- **Chave de API por tenant**, guardada como **hash** (`hashed_key`), com
  `scopes` e `rate_limit` próprios.
- **Markup e moeda por tenant** (`tenant.default_markup_bps`) — cada
  revendedor define sua margem sobre o seu custo.
- **Rate limit e quotas por tenant** (token bucket no Redis) — um tenant
  abusivo não derruba os outros (*noisy neighbor*).
- **Versionamento de API** (`/v1`) e contratos estáveis; webhooks de saída
  por tenant (ver `06`).

### 2.3 Idempotência e contrato público

A API pública exige:

- Header `Idempotency-Key` em POSTs que criam ordem/pagamento.
- Respostas `202 Accepted` + `order_id` para operações assíncronas; status
  consultável por GET (o cliente faz polling **ou** assina webhook).
- Erros tipados e estáveis (`402 insufficient_balance`,
  `409 idempotency_conflict`, `503 no_inventory`).

## 3. Escala para milhares de operações simultâneas

A boa notícia: a arquitetura já é escalável por construção (stateless +
filas + cache). O trabalho é remover gargalos na ordem certa.

```mermaid
flowchart TB
    LB["Load Balancer"] --> API1 & API2 & API3
    API1 & API2 & API3 --> PG[("Postgres primário")]
    PG --> R1[("Réplica leitura")] & R2[("Réplica leitura")]
    API1 & API2 & API3 --> REDIS[("Redis cluster")]
    API1 & API2 & API3 -->|publish| BROKER["Broker"]
    BROKER --> WPOOL["Pool de workers (autoscale por profundidade da fila)"]
```

### 3.1 Onde cada carga vai

| Tipo de carga | Onde escala | Técnica |
|---|---|---|
| Tráfego de leitura (catálogo) | Redis + CDN + réplicas | cache agressivo de catálogo/preço; a vitrine é 95% leitura |
| Escrita transacional (ordens/ledger) | Postgres primário | manter transações curtas; pool (PgBouncer) |
| Trabalho com terceiros | Workers + filas | autoscaling por profundidade de fila |
| Tempo real | Realtime service + Redis pub/sub | fan-out stateless |

### 3.2 Princípios de escala

1. **API stateless** → escala horizontal trivial atrás do LB.
2. **Leitura no cache/réplica, escrita no primário.** Catálogo é o caso
   perfeito de cache (muda devagar, lido muito). Use TTL curto + invalidação
   no sync de preços.
3. **Postgres é o gargalo de escrita** — proteja-o: PgBouncer (pooling),
   transações curtas, índices certos, e particionamento das tabelas
   *append-only* (`ledger_entry`, `audit_log`, `webhook_event`,
   `order_state_transition`) por tempo.
4. **Workers escalam pela fila**, não por CPU da API. Autoscale com base em
   *queue depth* e *age of oldest message*.
5. **Rate-limit por provider** vira gargalo proposital: você nunca manda mais
   do que o upstream aguenta; a fila absorve picos (*buffering*).
6. **Idempotência + at-least-once** (já garantida) é o que permite reprocessar
   sob escala sem corromper dinheiro.
7. **Sharding/multi-região** só quando um único Postgres não der conta —
   normalmente *muito* depois dos "milhares simultâneos". Antes disso, vertical
   scaling + réplicas + particionamento resolvem.

### 3.3 Picos e degradação graciosa

- **Filas absorvem picos:** numa campanha/pico, ordens entram na fila e são
  processadas no ritmo dos providers; o usuário vê "processando" com tempo
  real — nada quebra.
- **Degradação por feature flags:** sob estresse, desligue features caras
  (ex.: recomputo de métricas pesadas) sem afetar o caminho crítico de
  compra/entrega.
- **Bulkheads:** pools de workers separados por tipo de tarefa, para que um
  provider lento (poll) não consuma os workers de provisionamento.
