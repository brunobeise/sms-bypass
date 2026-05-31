# Sistema de créditos e saldo pré-pago (ledger)

Este é o subsistema mais importante e onde mais gente erra. A regra de
ouro:

> **Nunca represente saldo como uma coluna que você dá `UPDATE`.
> Represente como a soma de um livro-razão (ledger) append-only.**

`saldo = SUM(créditos) − SUM(débitos capturados) − SUM(holds ativos)`

A coluna `cached_balance_cents` existe só para leitura rápida e é
*reconstruível* a qualquer momento a partir do ledger.

## 1. Tipos de lançamento

| `entry_type` | Efeito no saldo disponível | Quando |
|---|---|---|
| `CREDIT` | +valor | pagamento PIX confirmado, bônus, ajuste manual |
| `HOLD` | −valor (move p/ "reservado") | início de uma ordem |
| `CAPTURE` | (efetiva o hold) | entrega bem-sucedida |
| `RELEASE` | +valor (devolve o hold) | falha/expiração/cancelamento |
| `REFUND` | +valor | estorno de uma captura já feita |
| `ADJUST` | ± | correção manual auditada (suporte) |

O conceito de **hold/capture** (autorização e captura, como em cartão) é o
que torna o sistema à prova de "paguei e não recebi": o dinheiro só sai de
verdade (`CAPTURE`) quando o recurso é entregue. Antes disso é só uma
reserva, sempre reversível por `RELEASE`.

## 2. Débito atômico com reserva (o coração)

O risco clássico: dois requests concorrentes do mesmo usuário gastando o
mesmo saldo (race condition → saldo negativo). Solução: **transação +
lock**.

```sql
-- Reservar saldo (HOLD) de forma atômica e idempotente
BEGIN;

-- 1) Trava a carteira (serializa concorrência do mesmo usuário)
SELECT cached_balance_cents
  FROM wallet
 WHERE user_id = :user_id
 FOR UPDATE;                        -- pessimistic lock na linha

-- 2) Verifica saldo suficiente (na aplicação)
--    if cached_balance_cents < :amount -> ROLLBACK, erro 402

-- 3) Lança o HOLD (idempotente: a UNIQUE evita lançamento duplo)
INSERT INTO ledger_entry
  (wallet_id, entry_type, amount_cents, order_id,
   idempotency_key, balance_after_cents)
VALUES
  (:wallet_id, 'HOLD', :amount, :order_id,
   :order_id || ':hold', :cached_balance - :amount)
ON CONFLICT (wallet_id, idempotency_key) DO NOTHING;

-- 4) Atualiza o cache de saldo
UPDATE wallet
   SET cached_balance_cents = cached_balance_cents - :amount,
       cached_held_cents    = cached_held_cents + :amount,
       version              = version + 1
 WHERE id = :wallet_id;

COMMIT;
```

Pontos:

- `FOR UPDATE` serializa os débitos da mesma carteira → impossível gastar
  duas vezes o mesmo saldo.
- `idempotency_key = order_id || ':hold'` → reprocessar a mesma ordem (retry
  de worker, double-click) **não** duplica o débito (`ON CONFLICT DO NOTHING`).
- A verdade contábil está no `INSERT` do ledger; o `UPDATE` em `wallet` é só
  manutenção de cache na mesma transação (consistente).

### Captura e liberação

```sql
-- Sucesso: captura o hold (efetiva a cobrança)
INSERT INTO ledger_entry (wallet_id, entry_type, amount_cents, order_id,
                          idempotency_key, balance_after_cents)
VALUES (:wallet_id, 'CAPTURE', :amount, :order_id,
        :order_id || ':capture', :balance_after)
ON CONFLICT DO NOTHING;
-- cached_held_cents -= amount  (sai do reservado, não volta ao disponível)

-- Falha/expiração: libera o hold (saldo disponível volta)
INSERT INTO ledger_entry (wallet_id, entry_type, amount_cents, order_id,
                          idempotency_key, balance_after_cents)
VALUES (:wallet_id, 'RELEASE', :amount, :order_id,
        :order_id || ':release', :balance_after)
ON CONFLICT DO NOTHING;
-- cached_balance_cents += amount; cached_held_cents -= amount
```

Como cada efeito tem `idempotency_key` derivada do `order_id` + tipo, a
máquina de estados pode reexecutar transições sem nunca duplicar dinheiro.

## 3. Por que double-entry / append-only

```mermaid
flowchart LR
    subgraph "Ledger append-only"
        E1["CREDIT +5000<br/>(PIX pago)"]
        E2["HOLD -300<br/>(ordem A)"]
        E3["CAPTURE 300<br/>(ordem A ok)"]
        E4["HOLD -300<br/>(ordem B)"]
        E5["RELEASE +300<br/>(ordem B falhou)"]
    end
    E1-->E2-->E3-->E4-->E5
    E5 --> BAL["Saldo disponível = 5000-300-300+300 = 4700<br/>Reservado = 0<br/>Capturado total = 300"]
```

Benefícios:

- **Auditabilidade total:** todo centavo tem origem rastreável. Numa disputa,
  você reconstrói o extrato exato.
- **Reconciliação trivial:** `cached_balance` deve sempre bater com a soma do
  ledger. Divergência = bug ou fraude → alarme.
- **Imutabilidade:** correções são *novos* lançamentos (`ADJUST`/`REFUND`),
  nunca edição de histórico. Compatível com requisitos contábeis/fiscais.

## 4. Concorrência: pessimista vs otimista

| Estratégia | Quando usar | Trade-off |
|---|---|---|
| **`SELECT … FOR UPDATE`** (pessimista) | débito de saldo, item escasso | simples e correto; serializa por linha (gargalo só por usuário, ok) |
| **`version` + CAS** (otimista) | updates de baixa contenção | sem lock, mas exige retry no conflito |
| **Lock distribuído (Redis)** | coordenar entre serviços/instâncias | use `SET NX PX` com token + watchdog; cuidado com expiração |

Para débito de carteira, **pessimista no Postgres é o certo**: a contenção é
naturalmente baixa (um usuário não dispara mil compras simultâneas), e a
correção vale mais que o micro-ganho de throughput.

## 5. Modelos comerciais de crédito

- **Crédito 1:1 com moeda** (R$ vira "saldo R$"): simples, transparente,
  fácil de conciliar e estornar. Recomendado.
- **Crédito como token abstrato** ("1 crédito = 1 ativação"): bom para
  pacotes/assinatura, mas complica reembolso e relatórios de margem (o custo
  real varia por produto). Se usar, mantenha o ledger em *moeda* por baixo e
  os "créditos" só como camada de apresentação/precificação.
- **Bônus e promoções:** modele como `CREDIT` com `metadata.bonus=true` e,
  se precisar, saldo não-sacável separado (subconta no ledger) para não
  permitir saque de bônus.
