# ADR-005: Garantia de entrega at-least-once com deduplicação via `X-Event-Id`

- **Status:** Aceito (*Accepted*)
- **Data:** reunião técnica de quinta-feira, 09:00 (decisão registrada às [09:26])
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma)
- **Consultados:** Bruno (Pedidos), Sofia (Segurança), Marcos (PM)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)

## Contexto

Com outbox, worker e retry ([ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)), há cenários em que o mesmo evento é enviado mais de uma vez. Exemplos: o cliente processa o webhook mas responde depois do timeout de 10s, o worker cai depois do POST e antes de marcar o evento como entregue, ou um administrador faz replay de um evento da DLQ.

Precisamos definir que garantia de entrega oferecemos e como o cliente lida com duplicatas.

## Fatores de decisão

- Retry e replay inevitavelmente geram duplicatas ([09:24] Diego)
- Simplicidade versus coordenação bilateral ([09:25] Diego)
- Padrão de mercado ([09:25] Diego)

## Decisão

1. **A plataforma garante entrega at-least-once.** O cliente pode receber o mesmo evento mais de uma vez e precisa estar preparado ([09:24] Diego).
2. **Cada evento tem um `event_id` UUID gerado quando entra na outbox**, enviado no header `X-Event-Id` e único por evento ([09:25] Diego). O mesmo `event_id` vale para todas as tentativas e para o replay da DLQ.
3. **A deduplicação é responsabilidade do cliente**, pelo `event_id` ([09:25] Diego, [09:26] Larissa).
4. O comportamento é documentado em destaque no portal do desenvolvedor ([09:26] Marcos).

## Alternativas consideradas

### A1. Exactly-once
- **Prós:** o cliente não precisa deduplicar.
- **Contras:** exigiria coordenação entre os dois lados (confirmações, estado compartilhado) e fica muito mais complexo ([09:25] Diego).
- **Por que foi descartada:** custo desproporcional. "At-least-once com event_id resolve 99% dos casos" ([09:25] Diego).

### A2. At-most-once (enviar uma vez, sem retry)
- **Prós:** sem duplicatas, implementação mínima.
- **Contras:** qualquer instabilidade do cliente perde o evento, o que contradiz a política de retry de [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md) e o objetivo de os clientes deixarem de fazer polling.
- **Por que foi descartada:** alternativa plausível, não discutida diretamente. Fica implicitamente descartada pela decisão de retry ([09:15] Diego).

## Consequências

### Positivas
- Alinhado ao padrão de mercado (Stripe, GitHub) ([09:25] Diego). Clientes sérios já sabem lidar com isso.
- Permite retry agressivo e replay manual sem risco de "perder" eventos.
- Implementação simples do nosso lado.

### Negativas
- Transfere responsabilidade para o cliente, como apontou Sofia ([09:25] Sofia).
- Clientes que não deduplicam podem processar o mesmo evento duas vezes.

### Trade-off explícito
Ficamos com simplicidade e confiabilidade do nosso lado em troca de exigir idempotência do cliente.

## Referências

- `TRANSCRICAO.md` [09:24]–[09:26]
