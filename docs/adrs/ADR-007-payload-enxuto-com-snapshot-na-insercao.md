# ADR-007: Payload enxuto renderizado como snapshot na inserção da outbox

- **Status:** Aceito (*Accepted*)
- **Data:** reunião técnica de quinta-feira, 09:00 (decisões às [09:44] e [09:52])
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Consultados:** Marcos (PM), Sofia (Segurança)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)

## Contexto

Dois pontos sobre o conteúdo do evento ficaram em aberto até o fim da reunião:

1. **O que vai no payload.** O pedido (`Order` em `prisma/schema.prisma`) tem itens, cliente, histórico e valores. Mandar tudo infla o payload.
2. **Quando o payload é montado.** A outbox pode guardar só o `order_id` e montar o JSON na hora do envio, ou guardar o JSON pronto no momento da inserção ([09:51] Bruno). Como o retry pode levar até ~15h ([ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)), o pedido pode mudar várias vezes entre a inserção e o envio.

## Fatores de decisão

- Fidelidade do evento à transição ([09:52] Larissa)
- Payload enxuto ([09:44] Bruno)
- Teto de tamanho ([09:24] Diego)

## Decisão

1. **Payload JSON enxuto** com `event_id`, `event_type` (`"order.status_changed"`), `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido, como `total_cents`. **Os itens não vão** no payload. Quem quiser detalhes consulta `GET /orders/:id` ([09:43] Diego, [09:44] Bruno).
2. **Snapshot na inserção.** O payload é renderizado dentro da transação de `changeStatus` e gravado pronto na outbox. Ele reflete o estado do pedido no momento da mudança, mesmo que o pedido mude depois ([09:52] Larissa, [09:52] Diego, [09:52] Bruno).
3. **Limite de 64KB** por payload. Acima disso o evento **não é enviado e gera erro**, sem truncar ([09:23] Sofia, [09:24] Diego, [09:24] Larissa). Pelo próprio registro da reunião, isso é requisito não funcional e não decisão arquitetural. Fica aqui só porque restringe o payload.

## Alternativas consideradas

### A1. Guardar só `order_id` e renderizar no envio
- **Prós:** linha da outbox menor, dados "mais frescos".
- **Contras:** um evento `PAID → PROCESSING` reenviado horas depois sairia com dados do estado atual (por exemplo, já `SHIPPED`). O conteúdo deixaria de corresponder à transição que ele anuncia. "Senão tem caso esquisito" ([09:52] Larissa).
- **Por que foi descartada:** quebra a semântica do evento.

### A2. Payload completo, com itens
- **Prós:** o cliente não precisa de uma segunda chamada.
- **Contras:** payload inflado, mais perto do teto de 64KB, e mais dados expostos fora da nossa infra.
- **Por que foi descartada:** "mantém payload enxuto" ([09:44] Bruno).

### A3. Truncar payloads acima do limite
- **Prós:** o evento sempre sai.
- **Contras:** o cliente recebe JSON incompleto ou inválido, e a assinatura cobre um conteúdo diferente do original.
- **Por que foi descartada:** "Eu sou a favor de erra. Se chegou nesse tamanho, tem algo errado" ([09:23] Sofia).

## Consequências

### Positivas
- O evento é imutável e fiel à transição. Retries e replays enviam exatamente o mesmo corpo, o que combina com a deduplicação por `event_id` ([ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)).
- O worker não consulta `orders` para montar payload, então lê e escreve menos.
- Payload pequeno, longe do teto de 64KB.

### Negativas
- Algum dado do evento pode estar desatualizado quando chega, por design.
- Clientes que precisam dos itens fazem uma chamada extra a `GET /orders/:id`.
- Renderizar o JSON acontece dentro da transação de `changeStatus`, que fica um pouco mais longa.

### Trade-off explícito
Preferimos fidelidade histórica do evento e payload pequeno, mesmo que isso custe uma chamada extra a quem precisa do pedido completo.

## Referências

- `prisma/schema.prisma` (model `Order`)
- `TRANSCRICAO.md` [09:23]–[09:24], [09:43]–[09:44], [09:51]–[09:52]
