# Estudo de caso: plataforma intermediária de números virtuais

> Documento de engenharia / arquitetura. Estudo de produto digital usando
> `comprarnumero.com.br/lp/whatsapp` como referência de mercado. O foco é
> exclusivamente **arquitetura de software, infraestrutura, UX, operações e
> modelo de negócio** de um marketplace que atua como **revendedor /
> intermediário** entre um usuário final e um **provedor upstream** que
> oferece o recurso via API.
>
> Nada aqui trata de contornar verificações, antifraude ou termos de
> serviço — apenas de como se constrói o *software* de uma plataforma de
> revenda de recursos digitais sob demanda.

---

## 1. O que o produto é, em termos de engenharia

Despido do domínio específico, o produto é um caso clássico e muito comum:

> **Revenda transacional de um recurso perecível, de inventário externo,
> com entrega assíncrona e cobrança pré-paga.**

Esse mesmo padrão arquitetural aparece em:

- Recarga de créditos / minutos (revenda de operadoras).
- Plataformas de gift cards e vouchers digitais.
- Revenda de capacidade de cloud / proxies / IPs.
- Agregadores de pagamento e *payment facilitators*.
- Marketplaces de APIs (você compra crédito, consome chamadas de terceiros).

As características técnicas que definem a classe do problema:

| Característica | Implicação de engenharia |
|---|---|
| **Inventário é de terceiros** | Você não controla disponibilidade; precisa de cache + reconciliação contínua com o upstream. |
| **Recurso é perecível / tem TTL** | Cada item alocado tem ciclo de vida com expiração → máquina de estados + jobs de timeout. |
| **Entrega é assíncrona** | O resultado chega *depois* da compra, por evento externo → webhooks + polling + push em tempo real. |
| **Cobrança é pré-paga** | Saldo/créditos, débito atômico, reembolso automático em falha → ledger contábil. |
| **Preço do upstream varia** | Markup dinâmico, margem por transação, sincronização de catálogo. |
| **Alta concorrência em itens escassos** | Locking, idempotência, prevenção de venda dupla do mesmo item. |

O coração do sistema **não é o frontend bonito da landing page** — é uma
**máquina de estados transacional** acoplada a um **ledger financeiro**,
ambos guiados por **eventos de um sistema externo que você não controla**.

---

## 2. Arquitetura técnica provável (e como eu construiria)

### 2.1 O que dá para inferir da vitrine

Da landing page observam-se sinais técnicos:

- *"Preços atualizados em tempo real"* → catálogo sincronizado de upstream(s),
  provavelmente com cache + job de sync e markup aplicado na borda.
- *"Confirmação instantânea via PIX"* → integração com PSP (gateway) por
  **webhook**; o fluxo destrava no callback de pagamento, não no front.
- *"Código aparece em tempo real na plataforma"* → canal de **tempo real**
  (WebSocket/SSE) alimentado por **polling/webhook do provedor upstream**.
- *"Maior taxa de sucesso"* → há **múltiplos provedores upstream** e
  roteamento/failover entre eles (senão não haveria o que "otimizar").

Isso já desenha a espinha dorsal: **catálogo + pagamento + orquestração
assíncrona de entrega + tempo real**.

### 2.2 Visão de alto nível (C4 — nível de contêineres)

```mermaid
flowchart TB
    subgraph Client["Camada de cliente"]
        Web["Web app (Next.js/SPA)<br/>landing + checkout + dashboard"]
        RT["Conexão tempo real<br/>(WebSocket / SSE)"]
    end

    subgraph Edge["Borda"]
        CDN["CDN / WAF"]
        GW["API Gateway / BFF<br/>auth, rate-limit, idempotência"]
    end

    subgraph Core["Núcleo de aplicação (stateless)"]
        CAT["Catalog Service<br/>produtos, preços, markup"]
        ORD["Order/Activation Service<br/>máquina de estados"]
        WAL["Wallet/Ledger Service<br/>saldo + débitos atômicos"]
        PAY["Payment Service<br/>PSP, webhooks, conciliação"]
        ADM["Admin/BackOffice API"]
        NOTI["Realtime/Notification Service"]
    end

    subgraph Async["Plano assíncrono"]
        Q["Broker de filas<br/>(SQS/RabbitMQ/Redis Streams)"]
        WPROV["Worker: provisionamento upstream"]
        WPOLL["Worker: polling de status"]
        WEXP["Worker: expiração / timeout"]
        WRECON["Worker: conciliação financeira"]
        SCHED["Scheduler (cron/Temporal)"]
    end

    subgraph Data["Persistência"]
        PG[("PostgreSQL<br/>OLTP + ledger")]
        REDIS[("Redis<br/>cache, locks, rate-limit, pub/sub")]
        OBJ[("Object storage<br/>logs/recibos/exports")]
        DWH[("Data warehouse<br/>analytics/BI")]
    end

    subgraph External["Terceiros"]
        PSP["PSP / Gateway PIX"]
        UP1["Provider Upstream A (API)"]
        UP2["Provider Upstream B (API)"]
    end

    Web --> CDN --> GW
    RT <--> NOTI
    GW --> CAT & ORD & WAL & PAY & ADM
    ORD --> Q
    PAY <--> PSP
    Q --> WPROV & WPOLL & WEXP & WRECON
    WPROV <--> UP1 & UP2
    WPOLL <--> UP1 & UP2
    SCHED --> WPOLL & WEXP & WRECON
    CAT & ORD & WAL & PAY --> PG
    Core --> REDIS
    NOTI <--> REDIS
    WRECON --> PG
    PG --> DWH
    WPROV --> NOTI
    WPOLL --> NOTI
```

### 2.3 Princípios de design que sustentam tudo

1. **Núcleo stateless, estado no Postgres/Redis.** Permite escalar
   horizontalmente os serviços de API atrás de um load balancer.
2. **Separação rígida entre o caminho síncrono (compra) e o assíncrono
   (entrega).** O usuário recebe `202 Accepted` rápido; a entrega acontece
   em workers. Nunca segure uma request HTTP esperando o upstream.
3. **Tudo que toca dinheiro é um ledger append-only**, nunca um `UPDATE
   saldo = saldo - x`. Saldo é uma *projeção* da soma de lançamentos.
4. **Idempotência em toda fronteira** (checkout, webhook de PSP, callback de
   provider, retry de worker). Chave de idempotência + dedupe.
5. **O upstream é não-confiável por definição**: timeouts, retries com
   backoff, circuit breaker, e *sempre* um caminho de reembolso.
6. **Anti-corruption layer por provider.** Cada upstream tem um adapter que
   traduz o jargão dele para o seu modelo de domínio canônico.

### 2.4 Stack de referência (uma escolha pragmática)

| Camada | Opção pragmática | Por quê |
|---|---|---|
| Frontend | Next.js (SSR landing + SPA dashboard) | SEO na LP + app reativo no painel |
| API | NestJS / FastAPI / Go | tipagem forte, ecossistema de filas |
| Tempo real | WebSocket gateway + Redis pub/sub, ou SSE | baixa latência, fan-out simples |
| Banco OLTP | PostgreSQL | transações ACID p/ ledger, `SELECT … FOR UPDATE` |
| Cache/locks | Redis | cache de catálogo, locks distribuídos, rate-limit |
| Filas | SQS (gerenciado) ou RabbitMQ; Redis Streams p/ início | desacoplamento, retry, DLQ |
| Orquestração de fluxo | Temporal (ou state machine própria) | sagas de longa duração com timeout |
| Observabilidade | OpenTelemetry + Prometheus + Grafana + Loki | traces ponta a ponta |
| Infra | Containers + orquestrador (k8s/ECS) | autoscaling por fila e CPU |

A regra: **comece monólito modular** (um deploy, módulos bem separados,
um broker e um Postgres) e só extraia microsserviços quando uma fronteira
doer de verdade. O diagrama acima é o *destino lógico*, não o ponto de
partida obrigatório.

---

Os demais tópicos estão divididos por arquivo em `docs/`:

- `02-fluxo-usuario-e-maquina-de-estados.md`
- `03-modelagem-de-dados.md`
- `04-creditos-e-ledger.md`
- `05-inventario-e-providers.md`
- `06-filas-webhooks-tempo-real.md`
- `07-admin-multitenancy-escala.md`
- `08-observabilidade-pagamentos-financeiro.md`
- `09-metricas-de-negocio-e-margem.md`
