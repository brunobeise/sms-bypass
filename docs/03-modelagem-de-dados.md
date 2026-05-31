# Modelagem de banco de dados

Banco principal: **PostgreSQL** (ACID é inegociável quando há dinheiro).
Abaixo o modelo lógico canônico. É multi-tenant desde o dia 1 (ver
`07`), por isso quase toda tabela carrega `tenant_id`.

## 1. Diagrama de entidades

```mermaid
erDiagram
    TENANT ||--o{ USER : possui
    TENANT ||--o{ API_KEY : possui
    USER ||--|| WALLET : tem
    WALLET ||--o{ LEDGER_ENTRY : registra
    USER ||--o{ ORDER : faz
    ORDER ||--o{ ORDER_STATE_TRANSITION : historiza
    ORDER }o--|| PRODUCT : referencia
    ORDER }o--o| PROVIDER_ALLOCATION : aloca
    PRODUCT }o--|| SERVICE : pertence
    PRODUCT }o--|| COUNTRY : de
    PRODUCT ||--o{ PRICE : tem
    PROVIDER ||--o{ PROVIDER_PRODUCT_MAP : oferece
    PROVIDER_PRODUCT_MAP }o--|| PRODUCT : mapeia
    PROVIDER ||--o{ PROVIDER_ALLOCATION : fornece
    USER ||--o{ PAYMENT : realiza
    PAYMENT ||--o{ LEDGER_ENTRY : gera
    ORDER ||--o{ DELIVERED_ITEM : entrega
    TENANT ||--o{ AUDIT_LOG : audita
    PROVIDER ||--o{ WEBHOOK_EVENT : emite
    PSP ||--o{ WEBHOOK_EVENT : emite
```

## 2. Tabelas principais (DDL comentado)

```sql
-- ============ IDENTIDADE / MULTI-TENANCY ============
CREATE TABLE tenant (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name          TEXT NOT NULL,
    status        TEXT NOT NULL DEFAULT 'active',
    -- markup padrão e moeda do tenant (revendedor white-label)
    default_markup_bps INT NOT NULL DEFAULT 3000,   -- 30,00%
    currency      CHAR(3) NOT NULL DEFAULT 'BRL',
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE app_user (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenant(id),
    email       CITEXT NOT NULL,
    role        TEXT NOT NULL DEFAULT 'customer', -- customer|admin|support
    status      TEXT NOT NULL DEFAULT 'active',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE TABLE api_key (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenant(id),
    user_id     UUID REFERENCES app_user(id),
    hashed_key  TEXT NOT NULL,         -- só o hash, nunca o segredo
    scopes      TEXT[] NOT NULL DEFAULT '{}',
    rate_limit  INT NOT NULL DEFAULT 60, -- req/min
    last_used_at TIMESTAMPTZ,
    revoked_at  TIMESTAMPTZ
);

-- ============ CATÁLOGO ============
CREATE TABLE service (             -- "o que" se compra (categoria de recurso)
    id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code  TEXT UNIQUE NOT NULL,    -- slug estável
    name  TEXT NOT NULL
);

CREATE TABLE country (
    id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    iso2  CHAR(2) UNIQUE NOT NULL,
    name  TEXT NOT NULL
);

CREATE TABLE product (             -- combinação vendável
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenant(id),
    service_id  UUID NOT NULL REFERENCES service(id),
    country_id  UUID NOT NULL REFERENCES country(id),
    sku         TEXT NOT NULL,
    is_active   BOOLEAN NOT NULL DEFAULT true,
    UNIQUE (tenant_id, service_id, country_id)
);

-- Preço como série temporal versionada (nunca UPDATE destrutivo)
CREATE TABLE price (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id    UUID NOT NULL REFERENCES product(id),
    cost_cents    INT  NOT NULL,    -- custo do upstream (em centavos)
    sell_cents    INT  NOT NULL,    -- preço de venda (custo + markup)
    markup_bps    INT  NOT NULL,    -- markup aplicado (basis points)
    valid_from    TIMESTAMPTZ NOT NULL DEFAULT now(),
    valid_to      TIMESTAMPTZ,      -- NULL = preço corrente
    source_provider_id UUID
);
CREATE INDEX ON price (product_id) WHERE valid_to IS NULL;

-- ============ PROVIDERS (UPSTREAM) ============
CREATE TABLE provider (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code        TEXT UNIQUE NOT NULL,
    status      TEXT NOT NULL DEFAULT 'active', -- active|degraded|disabled
    priority    INT NOT NULL DEFAULT 100,       -- p/ roteamento
    -- saúde p/ circuit breaker
    health_score NUMERIC(5,2) NOT NULL DEFAULT 100,
    config      JSONB NOT NULL DEFAULT '{}'      -- credenciais ref, base_url
);

-- mapeia produto canônico -> identificadores do provider + custo
CREATE TABLE provider_product_map (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id    UUID NOT NULL REFERENCES provider(id),
    product_id     UUID NOT NULL REFERENCES product(id),
    external_sku   TEXT NOT NULL,         -- jargão do provider
    cost_cents     INT  NOT NULL,
    available_qty  INT,                   -- cache de disponibilidade
    synced_at      TIMESTAMPTZ,
    UNIQUE (provider_id, product_id)
);

-- ============ ORDENS / ATIVAÇÃO ============
CREATE TABLE "order" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    user_id         UUID NOT NULL REFERENCES app_user(id),
    product_id      UUID NOT NULL REFERENCES product(id),
    state           TEXT NOT NULL DEFAULT 'CREATED',
    -- preços congelados no momento da compra
    sell_cents      INT  NOT NULL,
    cost_cents      INT  NOT NULL,
    -- chave de idempotência do checkout
    idempotency_key TEXT NOT NULL,
    next_timeout_at TIMESTAMPTZ,           -- p/ worker de expiração
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, idempotency_key)
);
CREATE INDEX ON "order" (state, next_timeout_at);

CREATE TABLE provider_allocation (         -- recurso reservado no upstream
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id        UUID NOT NULL REFERENCES "order"(id),
    provider_id     UUID NOT NULL REFERENCES provider(id),
    external_id     TEXT NOT NULL,         -- id do recurso no provider
    expires_at      TIMESTAMPTZ,           -- TTL do upstream
    raw_payload     JSONB,                 -- resposta crua p/ auditoria
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (provider_id, external_id)      -- evita dupla alocação
);

CREATE TABLE delivered_item (              -- o resultado entregue ao cliente
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id   UUID NOT NULL REFERENCES "order"(id),
    payload    JSONB NOT NULL,             -- conteúdo entregue
    received_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE order_state_transition (      -- event log da máquina de estados
    id          BIGSERIAL PRIMARY KEY,
    order_id    UUID NOT NULL REFERENCES "order"(id),
    from_state  TEXT,
    to_state    TEXT NOT NULL,
    reason      TEXT,
    actor       TEXT,                      -- system|worker|user|admin
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON order_state_transition (order_id, created_at);
```

## 3. Tabelas financeiras

```sql
-- Carteira: NÃO guarda saldo como verdade; saldo é projeção do ledger.
CREATE TABLE wallet (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id  UUID NOT NULL REFERENCES tenant(id),
    user_id    UUID NOT NULL UNIQUE REFERENCES app_user(id),
    currency   CHAR(3) NOT NULL DEFAULT 'BRL',
    -- cache do saldo p/ leitura rápida (reconciliado contra o ledger)
    cached_balance_cents BIGINT NOT NULL DEFAULT 0,
    cached_held_cents    BIGINT NOT NULL DEFAULT 0,
    version    BIGINT NOT NULL DEFAULT 0       -- optimistic locking
);

-- Ledger append-only (double-entry simplificado por carteira)
CREATE TABLE ledger_entry (
    id             BIGSERIAL PRIMARY KEY,
    wallet_id      UUID NOT NULL REFERENCES wallet(id),
    -- tipo do lançamento
    entry_type     TEXT NOT NULL,  -- CREDIT|HOLD|CAPTURE|RELEASE|REFUND|ADJUST
    amount_cents   BIGINT NOT NULL, -- sempre positivo; tipo define o sinal
    -- referências cruzadas para rastreio
    order_id       UUID REFERENCES "order"(id),
    payment_id     UUID,
    -- idempotência: o mesmo evento não pode lançar duas vezes
    idempotency_key TEXT NOT NULL,
    balance_after_cents BIGINT NOT NULL, -- snapshot p/ auditoria
    metadata       JSONB NOT NULL DEFAULT '{}',
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (wallet_id, idempotency_key)
);
CREATE INDEX ON ledger_entry (wallet_id, created_at);
CREATE INDEX ON ledger_entry (order_id);

CREATE TABLE payment (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id     UUID NOT NULL REFERENCES tenant(id),
    user_id       UUID NOT NULL REFERENCES app_user(id),
    psp           TEXT NOT NULL,            -- ex: gateway PIX
    psp_charge_id TEXT,                     -- id no PSP
    amount_cents  BIGINT NOT NULL,
    status        TEXT NOT NULL DEFAULT 'pending', -- pending|paid|expired|refunded
    method        TEXT NOT NULL DEFAULT 'pix',
    raw_payload   JSONB,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    paid_at       TIMESTAMPTZ,
    UNIQUE (psp, psp_charge_id)
);
```

## 4. Tabelas de plataforma (webhooks, auditoria, idempotência)

```sql
-- Inbox de webhooks: registra TODO callback externo antes de processar
CREATE TABLE webhook_event (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source        TEXT NOT NULL,            -- psp|provider:<code>
    external_id   TEXT,                     -- id do evento na origem
    signature_ok  BOOLEAN NOT NULL,
    payload       JSONB NOT NULL,
    status        TEXT NOT NULL DEFAULT 'received', -- received|processed|failed
    received_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at  TIMESTAMPTZ,
    UNIQUE (source, external_id)            -- dedupe de webhooks
);

-- Trilha de auditoria genérica (quem fez o quê)
CREATE TABLE audit_log (
    id          BIGSERIAL PRIMARY KEY,
    tenant_id   UUID,
    actor_type  TEXT NOT NULL,              -- user|admin|system|provider
    actor_id    TEXT,
    action      TEXT NOT NULL,              -- order.refund, price.update...
    entity      TEXT NOT NULL,
    entity_id   TEXT,
    before      JSONB,
    after       JSONB,
    ip          INET,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON audit_log (entity, entity_id);
CREATE INDEX ON audit_log (tenant_id, created_at);
```

## 5. Decisões de modelagem que evitam dor

- **Preço versionado, não mutável.** `price` com `valid_from/valid_to`
  permite responder "qual era o preço quando o cliente comprou?" — essencial
  para conciliação e disputas.
- **Custo e venda congelados na `order`.** A ordem guarda `cost_cents` e
  `sell_cents` do instante da compra. Mudança de preço futura não reescreve
  histórico nem distorce relatórios de margem.
- **`provider_allocation` com `UNIQUE(provider_id, external_id)`** é a trava
  de hardware contra entregar o mesmo recurso a dois clientes.
- **Saldo é projeção do ledger** (`cached_balance` é só cache). A verdade é
  `SUM` dos lançamentos. Um job de reconciliação compara cache vs soma e
  alarma divergências.
- **`webhook_event` é um inbox** (padrão *transactional inbox*): persiste
  primeiro, processa depois, com dedupe por `(source, external_id)`.
- **Particionamento futuro:** `ledger_entry`, `order_state_transition`,
  `audit_log` e `webhook_event` crescem para sempre → particione por tempo
  (`RANGE` mensal) quando o volume justificar.
