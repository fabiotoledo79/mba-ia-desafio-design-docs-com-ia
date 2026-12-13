# ADR-001: Padrão Outbox no MySQL para eventos de webhook

- **Status:** Aceito (*Accepted*)
- **Data:** reunião técnica de quinta-feira, 09:00 (decisão registrada às [09:08])
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Consultados:** Marcos (PM), Sofia (Segurança)
- **Relacionados:** [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md), [RFC](../RFC.md), [FDD](../FDD.md)

## Contexto

Clientes B2B querem ser notificados quando o status dos seus pedidos muda ([09:00] Marcos). A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de um `prisma.$transaction` que já faz três coisas: atualiza `orders`, insere em `order_status_history` e debita ou repõe `stock_quantity` dos produtos ([09:04] Bruno).

Precisamos registrar "houve uma mudança de status que precisa virar webhook" sem:

1. colocar uma chamada HTTP para um sistema externo dentro dessa transação. Um cliente lento travaria mudanças de status de outros pedidos ([09:04] Bruno);
2. depender de o cliente estar no ar para a mudança de status ser aceita. Não dá para fazer rollback do status porque o cliente está fora ([09:04] Bruno);
3. criar inconsistência entre "status mudou" e "evento registrado".

O time é pequeno e a stack atual é Node.js + Prisma + MySQL, sem fila, broker ou cache ([09:07] Diego; `package.json`, `docker-compose.yml`).

## Fatores de decisão

- Consistência: status alterado ⇔ evento registrado ([09:40] Bruno)
- Não acoplar a transação de pedidos à disponibilidade do cliente ([09:04] Bruno)
- Time pequeno, sem infraestrutura nova ([09:07] Diego)

## Decisão

Adotar o **padrão Transactional Outbox no MySQL existente**:

- Dentro da **mesma transação** que atualiza `orders` e `order_status_history`, inserir uma linha na tabela `webhook_outbox` com o evento ([09:06] Diego).
- Se a transação principal faz commit, o evento está registrado. Se faz rollback, o evento some junto ([09:06] Diego).
- Se a inserção na outbox falhar, a transação inteira faz rollback. Não pode existir status alterado sem evento ([09:40] Bruno, [09:41] Diego).
- A tabela tem índice em `status` (pendente, processando, falhou, entregue) e em `created_at`. O worker lê só os pendentes, em lotes pequenos ([09:08] Diego).
- Chaves primárias em UUID, seguindo o restante do projeto ([09:51] Larissa; `prisma/schema.prisma`).
- O consumo da outbox é responsabilidade de um worker separado ([ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)).

## Alternativas consideradas

### A1. Disparo HTTP síncrono dentro de `changeStatus`
- **Prós:** nenhuma tabela nova, latência mínima.
- **Contras:** acopla a disponibilidade e a latência do cliente à transação de pedidos. Um cliente lento trava mudanças de status de outros pedidos, e um cliente fora do ar obrigaria a escolher entre perder o evento ou reverter o status.
- **Por que foi descartada:** "Síncrono não rola" ([09:04] Bruno), "Síncrono está fora de questão" ([09:06] Diego).

### A2. Redis Streams (ou fila/broker equivalente)
- **Prós:** feito para filas, mais reativo que polling.
- **Contras:** exige subir e operar infraestrutura nova (Redis Cluster). Também não resolve sozinho a atomicidade entre o commit no MySQL e a publicação na fila.
- **Por que foi descartada:** "a gente acabaria precisando subir mais infra" ([09:07] Larissa). "Subir Redis Cluster pra isso é overengineering" ([09:07] Diego).

## Consequências

### Positivas
- Atomicidade entre a mudança de status e o registro do evento, sem coordenação distribuída.
- Nenhuma infraestrutura nova: mesmo MySQL, mesmo Prisma.
- A outbox também serve de trilha do que foi emitido, útil para depuração.

### Negativas
- A tabela cresce continuamente. Arquivar linhas entregues (algo como 30 dias) foi explicitamente deixado **fora do escopo** desta feature ([09:08] Diego).
- A transação de `changeStatus`, que já é pesada, ganha mais um INSERT (ou um por endpoint inscrito).
- Latência mínima limitada pelo intervalo de leitura da outbox (ver ADR-002).

### Trade-off explícito
Aceitamos uma tabela a mais e alguma latência de leitura em troca de consistência garantida sem nova infraestrutura. Com o tamanho do time, operar um broker sairia mais caro do que essa latência.

## Referências

- `src/modules/orders/order.service.ts` (`changeStatus`)
- `prisma/schema.prisma`
- `TRANSCRICAO.md` [09:03]–[09:08], [09:40]–[09:41]
