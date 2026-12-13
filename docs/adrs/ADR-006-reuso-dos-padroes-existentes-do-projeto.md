# ADR-006: Reuso dos padrões existentes do projeto no módulo de webhooks

- **Status:** Aceito (*Accepted*)
- **Data:** reunião técnica de quinta-feira, 09:00 (decisão registrada às [09:30])
- **Decisores:** Larissa (Tech Lead), Bruno (Pedidos)
- **Consultados:** Diego (Plataforma), Sofia (Segurança)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [FDD — Integração com o sistema existente](../FDD.md#12-integração-com-o-sistema-existente)

## Contexto

O OMS já tem padrões consolidados ([09:27] Bruno):

| Padrão | Onde está no código |
|---|---|
| Módulo por domínio com `controller`, `service`, `repository`, `routes`, `schemas` | `src/modules/orders/`, `src/modules/customers/`, `src/modules/products/`, `src/modules/users/` |
| Hierarquia de erros com `AppError(message, statusCode, errorCode, details)` e subclasses com código em `UPPER_SNAKE_CASE` (`INSUFFICIENT_STOCK`, `INVALID_STATUS_TRANSITION`) | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts` |
| Middleware central que traduz `AppError`, `ZodError` e erros conhecidos do Prisma para JSON `{ error: { code, message, details } }` | `src/middlewares/error.middleware.ts` |
| Validação de entrada com Zod via middleware `validate` | `src/middlewares/validate.middleware.ts`, `src/modules/*/*.schemas.ts` |
| Logger Pino com redaction de campos sensíveis | `src/shared/logger/index.ts` |
| Autenticação JWT e autorização por role (`authenticate`, `requireRole`) | `src/middlewares/auth.middleware.ts` |
| Composição manual de dependências e montagem de rotas | `src/app.ts`, `src/routes/index.ts` |
| Fábrica de `PrismaClient` | `src/config/database.ts` |
| IDs UUID em todas as tabelas | `prisma/schema.prisma` |

O time é pequeno e não quer introduzir bibliotecas novas ([09:29] Bruno).

## Fatores de decisão

- Consistência da codebase ([09:27] Bruno)
- Zero dependência nova ([09:29] Bruno)
- Integração mínima com pedidos ([09:41] Diego)

## Decisão

**Reuso máximo do que já existe; o webhook é um módulo como os outros** ([09:30] Larissa):

1. Novo módulo `src/modules/webhooks/` (a criar) com `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts`, `webhook.schemas.ts` ([09:27] Bruno), mais a lógica do worker em `webhook.worker.ts` (ou `webhook.processor.ts`) ([09:28] Bruno).
2. Erros do módulo estendem as classes de `src/shared/errors/http-errors.ts` com **códigos de prefixo `WEBHOOK_`**, por exemplo `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` ([09:28] Bruno, [09:29] Larissa).
3. `src/middlewares/error.middleware.ts` **não muda**: ele já trata `AppError`, Zod e Prisma ([09:29] Bruno).
4. **Pino** (`src/shared/logger/index.ts`) é o único logger, sem biblioteca nova ([09:29] Bruno).
5. **Zod** para os schemas de entrada, incluindo a regra de URL `https` ([09:23] Sofia).
6. **`requireRole('ADMIN')`** existente protege o replay da DLQ ([09:36] Larissa).
7. **IDs UUID** nas novas tabelas ([09:51] Larissa).
8. O worker usa **outra instância** de `PrismaClient` (mesma `DATABASE_URL`), criada pela mesma fábrica `createPrismaClient` de `src/config/database.ts` ([09:30] Bruno).
9. Integração com pedidos por uma **função pura** `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o client da transação corrente, e não por injeção do repository inteiro no `OrderService` ([09:41] Bruno, [09:41] Diego).

## Alternativas consideradas

### A1. Injetar um `WebhookRepository` no construtor do `OrderService`
- **Prós:** segue a injeção via construtor já usada em `OrderService(orders, prisma)`.
- **Contras:** acopla `OrderService` ao módulo de webhooks inteiro e muda a composição em `src/app.ts`.
- **Por que foi descartada:** "função pura recebendo o tx. Não precisa injetar repository inteiro" ([09:41] Diego).

### A2. Padrões próprios para o módulo (outro logger, formato de erro próprio, estrutura de pastas diferente)
- **Prós:** liberdade para otimizar o módulo isoladamente.
- **Contras:** inconsistência na codebase, curva de aprendizado e mais dependências para um time pequeno.
- **Por que foi descartada:** "Não vamos botar nada novo" ([09:29] Bruno).

## Consequências

### Positivas
- Curva de aprendizado mínima. Quem conhece `orders` sabe navegar em `webhooks`.
- Erros do módulo saem no mesmo formato JSON sem tocar no middleware.
- Revisão de código mais fácil, inclusive a de segurança.

### Negativas
- O módulo herda as limitações dos padrões atuais. Exemplo: não há biblioteca de métricas nem tracing distribuído no projeto, então a observabilidade fica limitada a logs Pino estruturados e consultas ao banco (ver FDD).
- `OrderService.changeStatus` passa a depender de uma função do módulo de webhooks, acoplamento pequeno mas real entre os domínios.

### Trade-off explícito
Abrimos mão de ferramentas especializadas (métricas, tracing, filas) em troca de consistência e de zero dependência nova.

## Referências

- `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`
- `src/middlewares/error.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/middlewares/auth.middleware.ts`
- `src/app.ts`, `src/routes/index.ts`, `src/config/database.ts`, `src/shared/logger/index.ts`
- `TRANSCRICAO.md` [09:27]–[09:30], [09:41]
