# Filas, webhooks e atualizações em tempo real

Os três pilares do plano assíncrono. A regra geral: **o caminho síncrono
(HTTP do usuário) faz o mínimo e devolve rápido; tudo que depende de
terceiros vira mensagem.**

## 1. Filas e workers

### 1.1 Topologia de filas

```mermaid
flowchart LR
    API["API"] -->|publish| EX{"Exchange / Router"}
    EX --> Q1["q.provision<br/>(alocar recurso)"]
    EX --> Q2["q.poll<br/>(consultar status)"]
    EX --> Q3["q.expire<br/>(timeouts)"]
    EX --> Q4["q.payment<br/>(processar webhook PSP)"]
    EX --> Q5["q.notify<br/>(tempo real/email)"]
    EX --> Q6["q.recon<br/>(conciliação)"]

    Q1 --> W1["Provision Workers (N)"]
    Q2 --> W2["Poll Workers (N)"]
    Q3 --> W3["Expire Workers"]
    Q4 --> W4["Payment Workers"]
    Q5 --> W5["Notify Workers"]
    Q6 --> W6["Recon Workers"]

    W1 -. erro repetido .-> DLQ["Dead Letter Queue"]
    W2 -. erro repetido .-> DLQ
```

### 1.2 Garantias e padrões

- **At-least-once delivery + consumidores idempotentes.** O broker pode
  entregar a mesma mensagem 2x; o worker precisa ser seguro nisso (chaves de
  idempotência derivadas de `order_id`, ver `04`).
- **Retry com backoff exponencial + jitter.** Falha transitória do provider →
  re-tenta (2s, 4s, 8s…); após N tentativas → **DLQ** + alerta.
- **DLQ é sagrada.** Mensagens que esgotaram retries vão para a DLQ, *não*
  somem. Há dashboard e processo de reprocessamento manual.
- **Visibility timeout / lease** maior que o pior caso do provider, senão a
  mesma ordem é processada em paralelo por dois workers.
- **Backpressure:** se a fila cresce, o autoscaler sobe workers; se o provider
  é o gargalo, rate-limit por provider evita banир/ban e degradação.

### 1.3 Quando promover para orquestração (Temporal/sagas)

O fluxo "alocar → esperar resultado (com TTL) → capturar/estornar" é uma
**saga de longa duração** com timers. Você pode implementá-la com:

- **Filas + tabela de estado + worker de timeout** (o que descrevi): simples,
  controle total, mais código de plumbing.
- **Temporal/Cadence:** modela o fluxo como workflow durável; timers,
  retries e compensações são primitivas. Recomendado quando o número de
  estados/compensações cresce. A *compensação* (estorno de saldo +
  release de inventário) vira um passo de saga explícito.

## 2. Webhooks (entrada)

Há dois fluxos críticos de webhook **de entrada**: do **PSP** (pagamento
confirmado) e dos **providers** (resultado pronto). Ambos seguem o mesmo
padrão robusto: **transactional inbox**.

```mermaid
sequenceDiagram
    autonumber
    participant EXT as PSP / Provider
    participant WH as Webhook Endpoint
    participant DB as webhook_event (inbox)
    participant Q as Fila
    participant W as Worker

    EXT->>WH: POST callback (assinado)
    WH->>WH: 1. valida assinatura HMAC
    alt assinatura inválida
        WH-->>EXT: 401 (descarta)
    else válida
        WH->>DB: 2. INSERT inbox<br/>UNIQUE(source, external_id)
        alt já existe (duplicado)
            WH-->>EXT: 200 (idempotente, no-op)
        else novo
            WH->>Q: 3. enfileira processamento
            WH-->>EXT: 200 rápido (ack)
        end
    end
    W->>Q: 4. consome
    W->>DB: 5. processa e marca processed
    W->>W: efeitos (credita saldo / entrega item)
```

Princípios não-negociáveis de webhook de entrada:

1. **Valide a assinatura** (HMAC/secret do PSP/provider) antes de qualquer
   coisa. Sem isso, qualquer um forja um "pagamento confirmado".
2. **Persista antes de processar** (inbox) e **responda 200 rápido**. O
   processamento pesado é assíncrono. Provedores externos re-tentam em cima de
   timeout — se você processar inline e demorar, recebe duplicatas.
3. **Dedupe por `(source, external_id)`** — webhooks chegam repetidos por
   design (at-least-once do lado deles também).
4. **Nunca confie só no webhook.** Tenha um **poller de reconciliação** que
   busca status ativamente (o webhook pode se perder). Webhook = caminho
   rápido; polling = rede de segurança.
5. **Verifique o valor/estado no seu lado**, não no payload cru. Confirme com
   o PSP o `charge_id` e o montante esperado antes de creditar.

## 3. Webhooks (saída) — para clientes de API

Se você expõe API a revendedores (multi-tenant, ver `07`), eles vão querer
receber webhooks **seus** quando uma ordem muda de estado:

- Entrega assinada (HMAC com secret por tenant), com `event_id` para dedupe
  do lado deles.
- Retry com backoff + DLQ por endpoint; circuit breaker por endpoint morto.
- Painel para o cliente ver entregas/falhas e reenviar.
- Sempre ofereça **polling de status** como alternativa idempotente ao
  webhook (mesmo motivo do item 2.4).

## 4. Tempo real para o usuário final

A experiência "o código aparece na hora" precisa de um canal *push*.

```mermaid
flowchart LR
    W["Workers"] -->|publish evento| PS["Redis Pub/Sub<br/>(ou stream)"]
    PS --> RTS["Realtime Service<br/>(WS/SSE gateway)"]
    RTS -->|fan-out por user/order| C1["Browser do usuário"]
    DB[("Postgres")] -.fonte de verdade no reload.-> RTS
```

Escolha do transporte:

| Transporte | Quando | Notas |
|---|---|---|
| **SSE** (Server-Sent Events) | updates unidirecionais servidor→cliente (este caso!) | mais simples, reconecta sozinho, passa em proxies HTTP |
| **WebSocket** | bidirecional, baixa latência | mais flexível, mais infra (sticky/stateful) |
| **Polling** | fallback universal | sempre tenha; clientes atrás de proxies hostis |

Padrão de implementação:

- Workers publicam eventos de transição num **Redis pub/sub** (ou stream)
  com tópico `order:{id}` e `user:{id}`.
- O **Realtime Service** é stateless-ish: mantém conexões e faz fan-out;
  escala horizontal porque o estado vive no Redis, não no nó.
- **A fonte de verdade é o Postgres.** Tempo real é otimização de latência.
  No reload, a UI lê o estado atual do banco — nunca dependa de ter "ouvido"
  o evento. Isso resolve abas fechadas, quedas de conexão, etc.
- **Autorize o canal:** o usuário só assina `order:{id}` se for dono da ordem
  (cheque no handshake).

## 5. Idempotência ponta a ponta (mapa)

| Fronteira | Chave de idempotência | Proteção |
|---|---|---|
| Checkout (criar ordem) | `idempotency_key` do cliente | `UNIQUE(tenant, idempotency_key)` em `order` |
| Débito de saldo | `order_id:hold` | `UNIQUE(wallet, idempotency_key)` no ledger |
| Captura/estorno | `order_id:capture` / `:release` | idem |
| Webhook PSP/provider | `(source, external_id)` | `UNIQUE` em `webhook_event` |
| Alocação no provider | `order_id` passado ao upstream | dedupe no provider + `UNIQUE` em allocation |
| Webhook de saída | `event_id` | dedupe no cliente |

Esse mapa é o que mantém o sistema correto sob **at-least-once** em todas as
camadas. Sem ele, retries viram cobranças e entregas duplicadas.
