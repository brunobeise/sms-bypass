# Estudo de arquitetura: marketplace intermediário de recursos digitais

Análise técnica de engenharia de software, arquitetura de sistemas e modelo
de negócio de plataformas que atuam como **intermediárias/revendedoras**
entre usuários finais e **provedores externos via API** — usando uma
plataforma de números virtuais como estudo de caso de produto digital.

> **Escopo:** apenas engenharia, infraestrutura, UX, operações e modelo de
> negócio. Nada sobre contornar verificações, antifraude ou termos de serviço
> de terceiros. O domínio "números virtuais" é tratado de forma abstrata como
> "recurso perecível de inventário externo entregue de forma assíncrona" — o
> mesmo padrão de gift cards, recargas, revenda de APIs etc.

## Índice

| # | Documento | Cobre |
|---|---|---|
| 01 | [Visão geral e arquitetura](docs/01-visao-geral-e-arquitetura.md) | classe do problema, diagrama C4, stack, princípios |
| 02 | [Fluxo do usuário e máquina de estados](docs/02-fluxo-usuario-e-maquina-de-estados.md) | sequência ponta a ponta, estados da ordem, UX por eventos |
| 03 | [Modelagem de dados](docs/03-modelagem-de-dados.md) | ER, DDL comentado, decisões de modelagem |
| 04 | [Créditos e ledger](docs/04-creditos-e-ledger.md) | saldo pré-pago, hold/capture, débito atômico, concorrência |
| 05 | [Inventário e providers](docs/05-inventario-e-providers.md) | anti-corruption layer, sync, roteamento, circuit breaker |
| 06 | [Filas, webhooks e tempo real](docs/06-filas-webhooks-tempo-real.md) | topologia de filas, inbox de webhooks, SSE/WebSocket, idempotência |
| 07 | [Admin, multi-tenancy e escala](docs/07-admin-multitenancy-escala.md) | back office, RLS, isolamento de tenant, escala horizontal |
| 08 | [Observabilidade e financeiro](docs/08-observabilidade-pagamentos-financeiro.md) | traces/métricas/logs/auditoria, pagamentos, estornos, conciliação |
| 09 | [Métricas de negócio e margem](docs/09-metricas-de-negocio-e-margem.md) | markup, margem, KPIs, pipeline analítico |

## TL;DR da arquitetura

O produto, despido do domínio, é **revenda transacional de um recurso
perecível, de inventário de terceiros, com entrega assíncrona e cobrança
pré-paga**. O núcleo técnico é uma **máquina de estados transacional**
acoplada a um **ledger contábil append-only**, ambos dirigidos por **eventos
de sistemas externos** (PSP e providers) que você não controla.

Pilares:

1. **Núcleo stateless** + estado em Postgres/Redis → escala horizontal.
2. **Caminho síncrono curto** (compra retorna `202`), **entrega assíncrona**
   em workers via filas.
3. **Ledger append-only** com **hold/capture** → "paguei e não recebi" vira
   estorno automático; saldo é projeção do ledger, nunca um `UPDATE`.
4. **Anti-corruption layer por provider** + roteador multi-provider com
   circuit breaker → "maior taxa de sucesso" e otimização de margem.
5. **Idempotência ponta a ponta** sob entrega *at-least-once* em todas as
   fronteiras (checkout, ledger, webhooks, alocação).
6. **Tempo real (SSE/WebSocket)** como acelerador de UX, com o Postgres sempre
   como fonte de verdade no reload.
7. **Multi-tenant** (shared schema + `tenant_id` + RLS) com markup por tenant.
8. **Observabilidade em 4 sinais** (traces, métricas, logs, auditoria) +
   **conciliação** PSP ↔ ledger ↔ custo de providers.
