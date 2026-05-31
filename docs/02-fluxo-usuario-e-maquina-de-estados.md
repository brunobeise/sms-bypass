# Fluxo completo do usuário e máquina de estados

## 1. Fluxo ponta a ponta (visão de sequência)

O fluxo é a parte mais incompreendida desse tipo de produto. Ingênuos
acham que é "paga → recebe". Na prática há **três sistemas externos
assíncronos** (PSP, provider upstream, e o recurso sendo entregue) e o
trabalho de engenharia é costurar isso com garantias.

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuário
    participant API as API/BFF
    participant WAL as Wallet/Ledger
    participant PAY as Payment Svc
    participant PSP as PSP (PIX)
    participant ORD as Activation Svc
    participant Q as Fila
    participant W as Worker
    participant UP as Provider Upstream
    participant RT as Realtime

    U->>API: 1. Navega catálogo (país/serviço)
    API-->>U: Preços (cache + markup)

    alt Modelo pré-pago (recomendado)
        U->>API: 2. Adicionar saldo (R$X)
        API->>PAY: Cria cobrança
        PAY->>PSP: Gera QR Code PIX
        PSP-->>U: QR Code
        U->>PSP: Paga
        PSP-->>PAY: 3. Webhook "pago" (assíncrono)
        PAY->>WAL: Credita saldo (ledger)
        PAY->>RT: push "saldo atualizado"
    end

    U->>API: 4. Solicita ativação (produto X)
    API->>WAL: 5. Débito reservado (hold) atômico
    WAL-->>API: ok (ou saldo insuficiente)
    API->>ORD: Cria ordem (estado=PENDING)
    ORD->>Q: 6. enfileira provisionamento
    API-->>U: 202 + id da ordem (volta rápido!)

    W->>Q: 7. consome
    W->>UP: 8. solicita recurso
    UP-->>W: recurso alocado (id externo, TTL)
    W->>ORD: estado=WAITING
    W->>RT: 9. push "recurso pronto"
    RT-->>U: UI atualiza em tempo real

    loop polling/webhook até resultado ou TTL
        W->>UP: 10. consulta status
        UP-->>W: aguardando / resultado
    end

    alt Sucesso
        W->>ORD: estado=COMPLETED
        W->>WAL: 11. confirma débito (captura o hold)
        W->>RT: push "concluído + resultado"
    else Falha / expirou
        W->>ORD: estado=FAILED/EXPIRED
        W->>WAL: 12. estorna hold (saldo volta)
        W->>RT: push "falhou — reembolsado"
    end
```

### Pontos críticos do fluxo

- **Passo 5 (hold):** o débito é *reservado*, não capturado. Se a entrega
  falhar, o estorno é trivial e automático. Isso evita o pior bug desse
  domínio: cliente pagou e não recebeu, sem reembolso.
- **Passo 6→7:** a request HTTP do usuário termina no passo 6. Todo o resto
  é assíncrono. A UI passa a ser dirigida por eventos de tempo real.
- **Passo 10 (loop):** o resultado vem do upstream por **webhook** (ideal) ou
  **polling** (fallback). Você precisa dos dois: nem todo provider tem webhook
  confiável.
- **TTL:** todo recurso tem prazo. Um worker de expiração garante que ordens
  presas não fiquem segurando inventário nem saldo do cliente para sempre.

## 2. Máquina de estados da ordem/ativação

A entidade central é a **ordem de ativação**. Modele-a como uma máquina de
estados explícita — não como flags booleanas espalhadas.

```mermaid
stateDiagram-v2
    [*] --> CREATED: ordem criada, hold no saldo
    CREATED --> PROVISIONING: worker pegou da fila
    PROVISIONING --> WAITING: recurso alocado no upstream
    PROVISIONING --> FAILED: upstream recusou/sem estoque
    WAITING --> COMPLETED: resultado recebido
    WAITING --> EXPIRED: TTL estourou
    WAITING --> CANCELLED: usuário cancelou
    COMPLETED --> [*]: hold capturado (cobra de fato)
    FAILED --> [*]: hold estornado (saldo volta)
    EXPIRED --> [*]: hold estornado (parcial/total)
    CANCELLED --> [*]: hold estornado conforme política

    note right of WAITING
        Cada estado tem timeout próprio.
        Transições disparam:
        - lançamento no ledger
        - evento de tempo real
        - log de auditoria
    end note
```

### Regras de transição (invariantes)

1. **Toda transição é atômica e registrada.** Um `order_state_transitions`
   (event log) guarda `from`, `to`, `reason`, `actor`, `timestamp`. Auditoria
   e debugging vivem disso.
2. **Estados terminais são imutáveis.** Uma ordem `COMPLETED` nunca volta.
3. **Cada transição não-terminal tem um deadline.** Um job (`WEXP`) varre
   ordens cujo `next_timeout_at < now()` e força a transição apropriada.
4. **Efeitos colaterais financeiros são idempotentes.** Capturar/estornar um
   hold duas vezes não pode dobrar valores → guarda pela presença do
   lançamento no ledger, não por flag.

## 3. UX dirigida por eventos

O grande diferencial de UX desse produto é o *tempo real*. A tela de ordem
não faz F5 — ela assina um canal e reage:

```mermaid
flowchart LR
    A["Ordem criada<br/>spinner 'preparando'"] -->|evento WAITING| B["Recurso pronto<br/>mostra dados + countdown TTL"]
    B -->|evento COMPLETED| C["Resultado exibido<br/>CTA copiar"]
    B -->|evento EXPIRED| D["Expirou<br/>'saldo devolvido' + retry"]
    B -->|evento FAILED| D
```

Detalhes de UX que importam:

- **Countdown visível do TTL** — gerencia expectativa e reduz suporte.
- **Estado otimista + reconciliação** — a UI mostra "processando"
  imediatamente, mas a verdade é sempre o evento do servidor.
- **Mensagem de reembolso explícita** em qualquer falha — converte
  frustração em confiança ("seu saldo já voltou").
- **Histórico de ordens** com replay do estado final, porque o usuário fecha
  a aba e volta depois — o tempo real é um *acelerador*, não a fonte de
  verdade. A fonte de verdade é o banco, lido no reload.
