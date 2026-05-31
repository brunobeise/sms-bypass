# Observabilidade, pagamentos, estornos e conciliação financeira

## 1. Observabilidade, logs, monitoramento e auditoria

Há **quatro sinais distintos** — não confunda. Cada um responde uma pergunta
diferente.

```mermaid
flowchart LR
    subgraph Sinais
        T["Traces<br/>'onde demorou/falhou nesta ordem?'"]
        M["Métricas<br/>'como está o sistema agora?'"]
        L["Logs<br/>'o que exatamente aconteceu?'"]
        A["Auditoria<br/>'quem fez/mudou o quê?'"]
    end
```

### 1.1 Tracing distribuído (OpenTelemetry)

O fluxo cruza HTTP → fila → worker → provider externo. Um `trace_id` único
precisa atravessar **tudo**, inclusive saltar a fronteira da fila (propague o
contexto no header da mensagem).

```mermaid
flowchart LR
    S1["span: checkout HTTP"] --> S2["span: débito ledger"]
    S2 --> S3["span: publish fila"]
    S3 -.trace_id propagado.-> S4["span: worker provision"]
    S4 --> S5["span: call provider A"]
    S5 --> S6["span: webhook resultado"]
```

Assim você abre **uma** ordem problemática e vê a cascata inteira com
latências por etapa, incluindo o tempo gasto *esperando o terceiro*.

### 1.2 Métricas (RED + USE + negócio)

- **RED** (por serviço/endpoint): Rate, Errors, Duration.
- **USE** (recursos): Utilization, Saturation, Errors (CPU, conexões PG,
  profundidade de fila).
- **De domínio:** ordens por estado, taxa de sucesso por provider, latência
  de entrega (compra→resultado), profundidade/idade da fila, divergência de
  conciliação, saldo total em holds.
- **Golden signals da fila:** *age of oldest message* e *DLQ size* são os
  alarmes que pegam problema de terceiro antes do cliente reclamar.

### 1.3 Logs estruturados

- JSON estruturado com `trace_id`, `tenant_id`, `order_id`, `provider`.
- **Nunca logar segredos** (chaves de API, payload sensível do provider/PSP).
  Mascare/redija. Centralize (Loki/ELK) com retenção e busca.
- Correlacione log ↔ trace pelo `trace_id`.

### 1.4 Auditoria (≠ logs)

Auditoria é **registro de negócio imutável** (a tabela `audit_log` do `03`),
não log de aplicação. Responde a disputas, fraude e compliance:

- Toda ação que mexe em **dinheiro, preço, provider ou estado de ordem por um
  humano** gera entrada com `actor`, `before`, `after`, `ip`, `reason`.
- Append-only, retida por anos, fora do ciclo de vida dos logs operacionais.
- O **ledger** (`04`) é, ele próprio, a auditoria financeira definitiva.

### 1.5 Alertas que importam

| Alerta | Por quê |
|---|---|
| Taxa de falha de provider > X% | failover/kill switch |
| DLQ crescendo | trabalho preso, cliente afetado |
| Idade da mensagem mais antiga > SLA | entrega atrasando |
| Divergência ledger vs cache de saldo | bug/fraude financeira |
| Webhook PSP parado (sem eventos em N min) | integração de pagamento caiu |
| Conciliação PSP vs ledger com gap | dinheiro não bate |

## 2. Pagamentos, estornos e conciliação

### 2.1 Princípio: PSP é a verdade do *dinheiro entrando*; ledger é a verdade do *saldo*

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuário
    participant PAY as Payment Svc
    participant PSP as PSP
    participant LED as Ledger
    U->>PAY: pedir recarga R$X
    PAY->>PSP: criar cobrança (idempotency)
    PSP-->>U: instrumento de pagamento (ex: QR)
    U->>PSP: paga
    PSP-->>PAY: webhook "pago" (assinado)
    PAY->>PSP: 1. CONFIRMA via API (não confia só no payload)
    PAY->>LED: 2. CREDIT (idempotente por charge_id)
    LED-->>PAY: saldo atualizado
    PAY->>U: push tempo real
```

Regras:

1. **Idempotência na criação** da cobrança (não criar 2 cobranças por
   double-click) e no **processamento** do webhook (`charge_id`).
2. **Confirme com o PSP** (server-to-server) antes de creditar — não credite
   só com base no payload do webhook (pode ser forjado/replay).
3. **Crédito = lançamento `CREDIT`** no ledger amarrado ao `payment_id` →
   rastreável e conciliável.

### 2.2 Estornos — dois tipos, não confunda

| Cenário | Mecanismo | Toca o PSP? |
|---|---|---|
| **Entrega falhou** (ordem `FAILED`/`EXPIRED`) | `RELEASE` do hold → saldo volta pro cliente *na plataforma* | **Não** — é dinheiro interno (créditos) |
| **Captura já feita, mas erro depois** | `REFUND` no ledger | Não, se vira saldo |
| **Devolver dinheiro de verdade** (chargeback, arrependimento) | estorno via API do PSP + `REFUND`/`ADJUST` no ledger | **Sim** |

O insight: a maioria dos "estornos" desse produto **nunca toca o PSP** —
são apenas `RELEASE` de hold no ledger, porque o cliente comprou com saldo
pré-pago. Só quando o cliente quer **o dinheiro de volta na conta dele** é que
você aciona o estorno PIX/PSP. Isso reduz custo, fricção e risco de fraude de
chargeback.

### 2.3 Conciliação financeira (o fechamento)

Conciliação = provar que **três livros batem**:

```mermaid
flowchart TB
    L1["1. Extrato do PSP<br/>(entradas/estornos reais)"]
    L2["2. Ledger interno<br/>(CREDITs/REFUNDs)"]
    L3["3. Custo dos providers<br/>(faturas/uso upstream)"]
    L1 <-->|"devem casar"| L2
    L2 <-->|"margem = venda - custo"| L3
    RECON["Recon Worker (diário)"]
    RECON --> REPORT["Relatório de divergências<br/>+ alertas"]
```

Loop de conciliação (job diário/horário):

1. **PSP ↔ ledger:** cada pagamento `paid` no PSP tem um `CREDIT`
   correspondente? Cada `CREDIT` tem lastro num pagamento real? Diferença →
   investigar (pagamento perdido, webhook não processado, fraude).
2. **Ledger ↔ cache de saldo:** `SUM(ledger por wallet)` == `cached_balance`?
   Divergência → recomputar cache + alarme (indica bug de concorrência).
3. **Venda ↔ custo (margem):** para ordens `COMPLETED`, `sell − cost` é a
   margem bruta; reconcilie o `cost` congelado contra a fatura real do
   provider (o upstream cobra de verdade aquele valor?).
4. **Inventário órfão** (do `05`): alocações pagas ao provider sem ordem
   correspondente = perda → alerta.

Saídas: relatório de divergências, métricas de "match rate", e fila de
exceções para o time financeiro tratar no admin. **Conciliação automática com
exceções manuais** é o padrão sustentável — não tente conciliar 100% na mão.
