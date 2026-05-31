# Margens, markup e métricas de negócio

O modelo de negócio é **arbitragem de revenda**: compra do upstream por
`cost`, vende por `sell`, lucra a diferença menos custos (PSP, infra, perdas).
Como engenheiro, seu trabalho é instrumentar isso para que cada decisão de
preço seja dirigida por dado.

## 1. Anatomia da margem por transação

```
sell_cents   = preço pago pelo cliente
cost_cents   = custo do provider (congelado na ordem)
psp_fee      = taxa do meio de pagamento (rateada por recarga)
margem_bruta = sell - cost
margem_liq   = sell - cost - psp_fee_rateada - custo_de_falhas
```

Onde a margem **vaza** (e precisa ser medida):

| Vazamento | Causa | Mitigação |
|---|---|---|
| Falhas reembolsadas | ordem `FAILED`/`EXPIRED` que custou chamada ao provider | failover (`05`), escolher providers confiáveis |
| Inventário órfão | alocação paga sem venda | worker de expiração/reconciliação (`05`) |
| Taxa de PSP | custo fixo+% por recarga | incentivar recargas maiores (pré-pago ajuda!) |
| Chargebacks | estorno PIX/fraude | antifraude no *cadastro/pagamento* (legítimo), limites |
| Câmbio | custo em moeda estrangeira | markup com buffer cambial |

**Por que o pré-pago é genial para a margem:** o cliente recarrega uma vez
(uma taxa de PSP) e faz N compras (zero taxa de PSP por compra). Isso dilui a
taxa do gateway e melhora o fluxo de caixa (você recebe antes de entregar).

## 2. Markup: como precificar

`sell = cost × (1 + markup_bps/10000)`, com piso e teto.

```typescript
function computeSellPrice(costCents: number, tenant: Tenant, product: Product): number {
  const markupBps = product.markupOverrideBps ?? tenant.defaultMarkupBps; // 3000 = 30%
  let sell = Math.ceil(costCents * (1 + markupBps / 10000));
  sell = Math.max(sell, costCents + tenant.minMarginCents);  // piso de margem absoluta
  sell = roundToPsychologicalPrice(sell);                    // ex.: termina em .90
  return sell;
}
```

Estratégias de markup:

- **Markup percentual por tenant** (white-label define a própria margem).
- **Override por produto/serviço/país** — itens escassos ou caros toleram
  margem maior; commodities, menor.
- **Margem mínima absoluta** — protege itens de custo baixo (30% de R$0,10 é
  desprezível; um piso em centavos garante que cada venda pague seu overhead).
- **Markup dinâmico** — se o custo do upstream sobe, o `sell` acompanha no
  próximo `price` versionado, sem reescrever histórico (ver `03`).
- **Preço psicológico** e arredondamento para apresentação.

## 3. Métricas de negócio (o painel do dono)

```mermaid
flowchart TB
    subgraph Aquisição
        CR["Taxa de conversão<br/>visita→recarga→compra"]
        CAC["CAC por canal"]
    end
    subgraph Receita
        GMV["GMV (volume vendido)"]
        REV["Receita = soma sell"]
        GM["Margem bruta % e R$"]
        ARPU["ARPU / ticket médio"]
    end
    subgraph Retenção
        RET["Recompra / cohort"]
        LTV["LTV"]
        BAL["Saldo pré-pago em aberto (float)"]
    end
    subgraph Operação
        SR["Taxa de sucesso de entrega"]
        SRP["Sucesso por provider"]
        TTD["Tempo até entrega (p50/p95)"]
        REFR["Taxa de reembolso"]
    end
```

Métricas que eu colocaria no topo do dashboard executivo:

| Métrica | Fórmula / fonte | Por que importa |
|---|---|---|
| **Margem bruta** | `Σ(sell−cost)` das ordens `COMPLETED` | é o negócio inteiro numa linha |
| **Margem %** | `margem / receita` | saúde da precificação vs upstream |
| **Taxa de sucesso de entrega** | `COMPLETED / (COMPLETED+FAILED+EXPIRED)` | qualidade percebida + perda de margem |
| **Sucesso por provider** | idem, agrupado por provider | alimenta o roteador (`05`) e negociação |
| **Tempo até entrega p95** | `delivered_at − created_at` | a promessa "instantâneo" da vitrine |
| **Taxa de reembolso** | `RELEASE+REFUND / vendas` | fricção e custo |
| **Float pré-pago** | `Σ cached_balance` | caixa que você segura (e responsabilidade) |
| **LTV / ticket / recompra** | cohorts no DWH | decide quanto gastar em aquisição |
| **Conversão do funil** | eventos visita→recarga→ordem | onde o usuário trava |

## 4. Pipeline analítico

```mermaid
flowchart LR
    OLTP[("Postgres OLTP")] -->|CDC / ETL| DWH[("Data Warehouse")]
    EVT["Eventos de produto<br/>(funil, cliques)"] --> DWH
    DWH --> BI["BI / Dashboards"]
    DWH --> ROUTER["Realimenta o roteador<br/>(sucesso histórico por provider)"]
```

- **Separe OLTP de analítico.** Relatórios pesados rodam no DWH (réplica/CDC),
  nunca no Postgres transacional — senão um relatório de margem trava o
  checkout.
- O ledger e as ordens *congeladas* (`cost`/`sell` no momento da compra)
  tornam os relatórios de margem **corretos historicamente**, mesmo após
  mudanças de preço.
- **Feedback loop:** as métricas de sucesso por provider voltam para o
  roteamento (`05`) → o sistema fica mais lucrativo e confiável sozinho.

## 5. Resumo do modelo de negócio (visão de engenharia)

O produto é uma **máquina de arbitragem com float**:

1. Capta caixa adiantado (recarga pré-paga → *float* + diluição de taxa PSP).
2. Compra inventário perecível de terceiros sob demanda, ao menor custo
   saudável (roteador multi-provider).
3. Entrega de forma assíncrona, com garantia de reembolso automático
   (hold/capture no ledger) — o que sustenta a confiança e reduz suporte.
4. Lucra o spread (`sell − cost`), protegido por margem mínima e markup
   dinâmico.
5. Otimiza continuamente via dados (sucesso por provider, tempo de entrega,
   conversão).

Toda a complexidade técnica dos documentos `01`–`08` existe para tornar
esses cinco passos **corretos sob concorrência, confiáveis sob falha de
terceiros, e auditáveis sob escrutínio financeiro**.
