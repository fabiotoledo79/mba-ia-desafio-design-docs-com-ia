# FDD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Feature** | Webhooks outbound de mudança de status de pedido |
| **Responsável técnica** | Larissa (Tech Lead) |
| **Implementação** | Bruno (Pedidos), Diego (Plataforma) |
| **Revisão de segurança** | Sofia, com pelo menos 2 dias úteis antes do deploy ([09:46] Sofia) |
| **Status** | Pronto para implementação após revisão do [RFC](RFC.md) |
| **Base** | [RFC](RFC.md) · [ADR-001 a ADR-007](adrs/) · [PRD](PRD.md) · [Tracker](TRACKER.md) |

> **Arquivos novos x existentes:** `src/worker.ts` e tudo sob `src/modules/webhooks/` são arquivos **novos, a criar** nesta feature, com nomes definidos na reunião ([09:11] Larissa, [09:27]–[09:28] Bruno). Todos os outros caminhos citados neste pacote existem hoje no repositório.

> O FDD diz **como construir**. O porquê de cada decisão está nos ADRs e a visão de arquitetura no RFC. Itens marcados com **(impl.)** são escolhas de implementação deste documento para tornar a decisão da reunião executável. Cada um aponta para a decisão de origem e aparece no [Tracker](TRACKER.md).

---

## 1. Contexto e motivação técnica

- `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) executa num `prisma.$transaction` a validação da transição (`canTransition` em `src/modules/orders/order.status.ts`), o débito ou a reposição de estoque, o `UPDATE` em `orders` e o `INSERT` em `order_status_history`. Não há nenhum ponto de extensão para eventos.
- Os clientes B2B fazem polling em `GET /api/v1/orders` para descobrir mudanças ([09:00] Marcos).
- A notificação não pode ser síncrona nessa transação ([09:04] Bruno) e precisa ser atômica com ela ([09:40] Bruno). Por isso a solução é outbox no MySQL + worker separado ([ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)).
- O projeto não tem fila, broker, cliente HTTP de saída, métricas nem tracing (`package.json`). O módulo usa só o que já existe e os recursos nativos do Node ≥ 20 (`fetch`, `AbortController`, `node:crypto`), sem dependência nova ([09:29] Bruno, [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).

## 2. Objetivos técnicos

| ID | Objetivo | Critério verificável |
|---|---|---|
| OT-1 | Atomicidade status ↔ evento | Rollback de `changeStatus` não deixa linha em `webhook_outbox`. Falha no insert da outbox impede a mudança de status |
| OT-2 | Latência < 10s entre o commit e a primeira tentativa | Polling de 2s com lote pequeno e timeout de 10s por chamada ([09:02] Marcos, [09:09] Diego) |
| OT-3 | Isolamento da API | Nenhuma chamada HTTP de saída no processo da API. Worker em `src/worker.ts` |
| OT-4 | Resiliência | 5 retentativas com backoff 1m/5m/30m/2h/12h e depois DLQ |
| OT-5 | Autenticidade e integridade | `X-Signature` HMAC-SHA256 do corpo com secret por endpoint |
| OT-6 | Deduplicação possível no cliente | `X-Event-Id` estável entre tentativas e replays |
| OT-7 | Ordem por pedido | Com um worker, eventos do mesmo `order_id` para o mesmo endpoint são entregues em ordem de criação |
| OT-8 | Consistência com a codebase | Módulo `src/modules/webhooks` no padrão existente, erros `WEBHOOK_*`, sem dependência nova |

## 3. Escopo e exclusões

**Dentro do escopo**
- Tabelas `webhook_endpoints`, `webhook_outbox`, `webhook_deliveries` e `webhook_dead_letter` (migration Prisma).
- Função `publishWebhookEvent(tx, order, fromStatus, toStatus)` chamada por `changeStatus`.
- Worker (`src/worker.ts` + `src/modules/webhooks/webhook.worker.ts`) e script `npm run worker`.
- Endpoints: CRUD de configuração, rotação de secret, histórico de entregas e replay de DLQ (admin).

**Fora do escopo (não implementar)**

| Item | Fonte |
|---|---|
| Webhooks de entrada (clientes enviando para nós) | [09:02] Marcos, [09:03] Sofia |
| E-mail ao cliente quando o webhook falha repetidamente (próxima fase) | [09:37] Larissa |
| Rate limiting de envio por cliente ("observar e decidir depois") | [09:39] Diego, [09:39] Larissa |
| Painel/dashboard visual (projeto do time de frontend) | [09:40] Larissa |
| Arquivamento/limpeza de eventos entregues (~30 dias) | [09:08] Diego |
| Múltiplos workers / particionamento por `order_id` / lock pessimista | [09:13] Diego |
| Ordem global entre pedidos diferentes | [09:13] Larissa, [09:14] Marcos |
| Exactly-once | [09:25] Diego |
| Restrição de role no CRUD de configuração (qualquer usuário autenticado por ora) | [09:37] Sofia |
| Itens do pedido no payload | [09:43] Diego |
| Evento na **criação** do pedido (`OrderService.create`). A integração acordada é só em `changeStatus` | [09:40] Bruno |

## 4. Modelo de dados

Migration aditiva em `prisma/schema.prisma`. Todas as PKs são `String @id @default(uuid()) @db.Char(36)`, como no resto do schema ([09:51] Larissa).

```prisma
enum WebhookOutboxStatus {
  PENDING     // aguardando envio (primeiro envio ou retry agendado)
  PROCESSING  // reservado pelo worker no ciclo atual
  DELIVERED   // cliente respondeu 2xx
  FAILED      // falha permanente; cópia em webhook_dead_letter
}

model WebhookEndpoint {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  secret                  String    @db.VarChar(128)
  previousSecret          String?   @db.VarChar(128)
  previousSecretExpiresAt DateTime?
  events                  Json      // array de OrderStatus, ex.: ["SHIPPED","DELIVERED"]
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer   Customer            @relation(fields: [customerId], references: [id])
  outbox     WebhookOutbox[]
  deliveries WebhookDelivery[]

  @@index([customerId, active])
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id                String              @id @default(uuid()) @db.Char(36)
  eventId           String              @unique @db.Char(36)   // vai no X-Event-Id
  webhookEndpointId String              @db.Char(36)
  orderId           String              @db.Char(36)
  eventType         String              @db.VarChar(64)        // "order.status_changed"
  payload           Json                                       // snapshot renderizado na inserção
  status            WebhookOutboxStatus @default(PENDING)
  attempts          Int                 @default(0)            // envios que falharam
  nextAttemptAt     DateTime            @default(now())
  lastError         String?             @db.VarChar(1000)
  deliveredAt       DateTime?
  createdAt         DateTime            @default(now())
  updatedAt         DateTime            @updatedAt

  webhookEndpoint WebhookEndpoint   @relation(fields: [webhookEndpointId], references: [id], onDelete: Cascade)
  deliveries      WebhookDelivery[]

  @@index([status, createdAt])
  @@index([createdAt])
  @@index([webhookEndpointId, orderId, createdAt])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id                String   @id @default(uuid()) @db.Char(36)
  outboxId          String   @db.Char(36)
  webhookEndpointId String   @db.Char(36)
  attemptNumber     Int                      // 1 = envio inicial; 2..6 = retentativas
  success           Boolean
  responseStatus    Int?
  responseBody      String?  @db.Text        // truncado em 64KB
  durationMs        Int
  errorCode         String?  @db.VarChar(64) // WEBHOOK_DELIVERY_* quando falha
  createdAt         DateTime @default(now())

  outbox          WebhookOutbox   @relation(fields: [outboxId], references: [id], onDelete: Cascade)
  webhookEndpoint WebhookEndpoint @relation(fields: [webhookEndpointId], references: [id], onDelete: Cascade)

  @@index([webhookEndpointId, createdAt])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id                 String    @id @default(uuid()) @db.Char(36)
  outboxId           String    @db.Char(36)
  webhookEndpointId  String    @db.Char(36)
  eventId            String    @db.Char(36)
  payload            Json
  reason             String    @db.VarChar(64)   // código WEBHOOK_*
  lastError          String?   @db.VarChar(1000)
  attempts           Int
  failedAt           DateTime  @default(now())
  replayedAt         DateTime?
  replayedById       String?   @db.Char(36)      // usuário ADMIN que fez o replay

  @@index([failedAt])
  @@map("webhook_dead_letter")
}
```

Notas de modelagem:
- **Uma linha de outbox por (evento × endpoint inscrito).** Um cliente pode ter vários endpoints ([09:44] Sofia), e cada linha recebe seu próprio `eventId` UUID no momento da inserção ([09:25] Diego). O header `X-Webhook-Id` identifica o endpoint.
- `Customer` (em `prisma/schema.prisma`) ganha a relação inversa `webhookEndpoints WebhookEndpoint[]`.
- Índices `status` + `created_at` conforme [09:08] Diego. O índice `(webhookEndpointId, orderId, createdAt)` sustenta a regra de ordem por pedido (§5.2) **(impl.)**.
- `secret` fica recuperável, porque o worker precisa dela para assinar ([ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)). Ela nunca sai em respostas de leitura nem em logs (§9.2).
- `webhook_dead_letter` guarda payload, motivo e timestamp ([09:18] Diego). `replayedById` atende à auditoria do replay ([09:36] Sofia).

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox (dentro de `changeStatus`)

```mermaid
sequenceDiagram
    participant C as OrderController
    participant S as OrderService.changeStatus
    participant P as publishWebhookEvent
    participant DB as MySQL (tx)
    C->>S: PATCH /api/v1/orders/:id/status
    S->>DB: BEGIN; SELECT order (+items)
    S->>S: canTransition(from,to)
    S->>DB: debit/replenish stock (se aplicável)
    S->>DB: UPDATE orders; INSERT order_status_history
    S->>P: publishWebhookEvent(tx, order, from, to)
    P->>DB: SELECT webhook_endpoints WHERE customerId AND active
    P->>P: filtra endpoints cujo events contém `to`
    alt nenhum endpoint inscrito
        P-->>S: return (nada inserido)
    else 1..N endpoints
        P->>DB: INSERT webhook_outbox (1 linha por endpoint, payload snapshot)
    end
    S->>DB: SELECT order refreshed; COMMIT
    Note over S,DB: qualquer erro em P => exceção => ROLLBACK de tudo
```

Passo a passo:
1. Em `changeStatus`, depois de `tx.orderStatusHistory.create(...)` e antes do `findUnique` final, chamar `await publishWebhookEvent(tx, order, from, to)` ([09:41] Bruno).
2. `publishWebhookEvent` (em `src/modules/webhooks/webhook.publisher.ts`) **(impl.)**:
   1. `tx.webhookEndpoint.findMany({ where: { customerId: order.customerId, active: true } })`.
   2. Filtra em memória os endpoints cujo `events` inclui `toStatus`. Se não sobrar nenhum, **não insere nada** ([09:34] Bruno).
   3. Para cada endpoint, gera `eventId = randomUUID()` e renderiza o payload snapshot (§6.3) com os dados do `order` já carregado na transação ([09:52] Larissa).
   4. `tx.webhookOutbox.createMany(...)` com `status=PENDING`, `attempts=0`, `nextAttemptAt=now()`.
3. A função **não captura exceções**. Qualquer falha propaga, a transação faz rollback e a mudança de status não acontece ([09:40] Bruno, [09:41] Diego).
4. Depois do commit, a API registra o log `webhook_events_enqueued` (§9.2).

### 5.2 Processamento pelo worker

```mermaid
flowchart TD
    A[tick a cada 2s] --> B[seleciona lote PENDING<br/>nextAttemptAt <= now<br/>ORDER BY createdAt]
    B --> C{existe evento anterior<br/>PENDING/PROCESSING para o<br/>mesmo endpoint + order_id?}
    C -- sim --> C1[pula o evento neste ciclo]
    C -- não --> D[marca PROCESSING]
    D --> E{payload > 64KB?}
    E -- sim --> DLQ[move para DLQ<br/>WEBHOOK_PAYLOAD_TOO_LARGE]
    E -- não --> F{endpoint ativo<br/>e com secret?}
    F -- não --> DLQ2[move para DLQ<br/>WEBHOOK_ENDPOINT_INACTIVE /<br/>WEBHOOK_SECRET_REQUIRED]
    F -- sim --> G[assina e envia POST<br/>timeout 10s]
    G --> H[grava webhook_deliveries]
    H --> I{2xx?}
    I -- sim --> J[status DELIVERED, deliveredAt]
    I -- não --> R[fluxo de retry §5.3]
```

1. **Bootstrap** (`src/worker.ts`) **(impl.)**: cria o próprio `PrismaClient` via `createPrismaClient()` de `src/config/database.ts` ([09:30] Bruno). Na partida, devolve para `PENDING` os eventos que ficaram em `PROCESSING` (deixados por um crash). Isso só é seguro porque há um único worker ([ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)) e pode gerar reenvio, o que é aceito pelo at-least-once ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).
2. **Loop**: a cada `WEBHOOK_POLL_INTERVAL_MS = 2000` ([09:09] Diego), executa um ciclo. O próximo ciclo só é agendado (`setTimeout`) quando o anterior termina, para que ciclos não se sobreponham **(impl.)**.
3. **Seleção**: `status = PENDING AND nextAttemptAt <= now()`, `ORDER BY createdAt ASC`, `LIMIT WEBHOOK_BATCH_SIZE`. O lote é pequeno ([09:08] Diego). Valor inicial de 20, ajustável **(impl.)**.
4. **Ordem por pedido**: um evento só é processado se não existir evento **mais antigo** do mesmo `(webhookEndpointId, orderId)` em `PENDING` ou `PROCESSING`. Assim um `SHIPPED` não passa à frente de um `PROCESSING` que ainda está em retry ([09:12] Diego, [09:13] Larissa) **(impl.)**. Eventos em `FAILED` (DLQ) não bloqueiam a fila.
5. **Reserva**: `UPDATE ... SET status = PROCESSING` dos ids selecionados.
6. **Processamento sequencial** dos eventos do lote, em ordem de `createdAt`, para preservar a ordem (§5.2.4).
7. **Envio**: corpo = `JSON.stringify(payload)` (bytes exatos que são assinados), headers da §6.2, `fetch(url, { method: 'POST', signal: AbortSignal.timeout(10_000) })` ([09:42] Diego).
8. **Registro**: toda tentativa gera uma linha em `webhook_deliveries`, com sucesso/falha, status HTTP, corpo da resposta e duração ([09:34] Marcos).
9. **Sucesso** (status 2xx): `status = DELIVERED`, `deliveredAt = now()`.
10. **Shutdown**: em `SIGINT`/`SIGTERM`, para de agendar ciclos, termina o evento corrente e chama `prisma.$disconnect()`, como já faz `src/server.ts`.

### 5.3 Retry com backoff

| Envio que falhou | `attempts` após a falha | Próxima tentativa em |
|---|---|---|
| Envio inicial | 1 | +1 min |
| Retentativa 1 | 2 | +5 min |
| Retentativa 2 | 3 | +30 min |
| Retentativa 3 | 4 | +2 h |
| Retentativa 4 | 5 | +12 h |
| Retentativa 5 | 6 | → **DLQ** (`WEBHOOK_MAX_ATTEMPTS_EXCEEDED`) |

- Constante `WEBHOOK_BACKOFF_SCHEDULE_MS = [60_000, 300_000, 1_800_000, 7_200_000, 43_200_000]` ([09:17] Diego, [09:17] Larissa). Janela total de ~14h36min entre a primeira falha e a última tentativa (leitura registrada em [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)).
- Contam como falha passível de retry: timeout de 10s, erro de rede/DNS/TLS e qualquer status fora de 2xx.
- Em cada falha: `attempts += 1`, `lastError = <código + mensagem curta>`, `status = PENDING`, `nextAttemptAt = now() + schedule[attempts - 1]`. Se `attempts > 5`, segue o fluxo de DLQ (§5.4).
- Não há retry para `WEBHOOK_PAYLOAD_TOO_LARGE`, `WEBHOOK_SECRET_REQUIRED` e `WEBHOOK_ENDPOINT_INACTIVE`. Esses eventos vão direto para a DLQ, porque repetir não muda o resultado **(impl.)**.

### 5.4 DLQ e replay

**Entrada na DLQ** (numa única transação):
1. `INSERT webhook_dead_letter` com `outboxId`, `webhookEndpointId`, `eventId`, `payload`, `reason` (código `WEBHOOK_*`), `lastError`, `attempts` e `failedAt` ([09:18] Diego).
2. `UPDATE webhook_outbox SET status = FAILED`. A linha fica para rastreabilidade e para o replay.
3. Log `webhook_moved_to_dead_letter` (nível `warn`).

**Replay** (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`, role `ADMIN`) ([09:18] Diego, [09:36] Sofia):
1. Carrega a entrada da DLQ, ou responde `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`.
2. Se a linha de outbox correspondente não estiver em `FAILED` (já reprocessada e pendente ou entregue), responde `409 WEBHOOK_REPLAY_CONFLICT` **(impl.)**.
3. Numa transação: outbox → `status = PENDING`, `attempts = 0`, `nextAttemptAt = now()`, `lastError = null`. Na DLQ, grava `replayedAt = now()` e `replayedById = req.user.id`.
4. O `eventId` e o payload **não mudam**: o cliente recebe o mesmo `X-Event-Id` e consegue deduplicar ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).
5. Log de auditoria `webhook_dead_letter_replayed` com `adminUserId`, `deadLetterId` e `eventId` ([09:36] Sofia).
6. Se falhar de novo e esgotar as tentativas, gera uma **nova** linha de DLQ. As entradas antigas são o histórico.

### 5.5 Rotação de secret

1. `POST /api/v1/webhooks/:id/rotate-secret` ([09:21] Sofia).
2. Numa transação: `previousSecret = secret`, `previousSecretExpiresAt = now() + 24h`, `secret = novo valor`.
3. Enquanto `previousSecretExpiresAt > now()`, o worker manda **duas assinaturas** no `X-Signature`, uma por secret, para que a secret antiga continue "válida em paralelo" ([09:21] Sofia) **(impl.)**. Depois disso, só a nova.
4. Uma nova rotação durante o grace period substitui `previousSecret` pela secret corrente. A mais antiga deixa de valer imediatamente **(impl.)**.
5. Geração: `randomBytes(32).toString('hex')` de `node:crypto`, com prefixo `whsec_` **(impl.)**. Está no escopo da revisão de segurança da Sofia ([09:46] Sofia).

## 6. Contratos públicos

Todas as rotas ficam sob o prefixo `/api/v1` (montado em `src/app.ts`), exigem `Authorization: Bearer <JWT>` (`authenticate` de `src/middlewares/auth.middleware.ts`) e retornam erros no formato padrão de `src/middlewares/error.middleware.ts`:

```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

O `customerId` é **informado explicitamente** pelo chamador (body na criação, query na listagem) e nunca vem do JWT, que pertence ao usuário operador ([09:32] Bruno, [09:32] Larissa). Valores aceitos em `events`: `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`. `PENDING` fica de fora porque nenhuma transição em `src/modules/orders/order.status.ts` leva a esse status **(impl.)**.

### 6.1 API de configuração

#### EP-1 · `POST /api/v1/webhooks` — cadastrar webhook

Qualquer role autenticada ([09:37] Sofia). A secret é gerada pela plataforma e **devolvida apenas nesta resposta e na rotação** ([09:31] Marcos).

Request:
```http
POST /api/v1/webhooks
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{
  "customerId": "6f1c2b9e-3d7a-4f7e-9a51-0c2d8e4b7a10",
  "url": "https://hooks.atlascomercial.com.br/oms/orders",
  "events": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created`:
```json
{
  "id": "b3e0c7d2-5a41-4c8e-8f0b-2d9a6e1f4c33",
  "customerId": "6f1c2b9e-3d7a-4f7e-9a51-0c2d8e4b7a10",
  "url": "https://hooks.atlascomercial.com.br/oms/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_4f9d0a1c7e2b8f6a3d5c9e0b1a7f2c4d8e6b3a9f0c1d2e7b5a8c4f6d9e0a1b3c",
  "createdAt": "2026-11-05T12:00:00.000Z",
  "updatedAt": "2026-11-05T12:00:00.000Z"
}
```

| Status | Quando |
|---|---|
| 201 | Criado |
| 400 `VALIDATION_ERROR` | Body inválido. `details[].message` traz `WEBHOOK_INVALID_URL` (URL inválida ou não `https`, [09:23] Sofia) ou `WEBHOOK_INVALID_EVENTS` |
| 401 `UNAUTHORIZED` | JWT ausente ou inválido |
| 404 `WEBHOOK_CUSTOMER_NOT_FOUND` | `customerId` inexistente |

Exemplo de `400` para URL `http`:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [{ "path": "url", "message": "WEBHOOK_INVALID_URL: url must use https" }]
  }
}
```

#### EP-2 · `GET /api/v1/webhooks?customerId={uuid}&page=1&pageSize=20` — listar webhooks de um customer

Response `200 OK` (formato `paginated` de `src/shared/http/response.ts`; **sem** `secret`):
```json
{
  "data": [
    {
      "id": "b3e0c7d2-5a41-4c8e-8f0b-2d9a6e1f4c33",
      "customerId": "6f1c2b9e-3d7a-4f7e-9a51-0c2d8e4b7a10",
      "url": "https://hooks.atlascomercial.com.br/oms/orders",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "secretRotationInProgress": false,
      "createdAt": "2026-11-05T12:00:00.000Z",
      "updatedAt": "2026-11-05T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

| Status | Quando |
|---|---|
| 200 | Lista (pode ser vazia) |
| 400 `VALIDATION_ERROR` | `customerId` ausente ou não-UUID |
| 401 `UNAUTHORIZED` | JWT ausente ou inválido |

#### EP-3 · `PATCH /api/v1/webhooks/:id` — editar webhook

Campos opcionais: `url`, `events`, `active`. O `customerId` não pode ser alterado.

Request:
```json
{ "events": ["PROCESSING", "SHIPPED", "DELIVERED"], "active": true }
```

Response `200 OK`: mesmo formato de um item da EP-2.

| Status | Quando |
|---|---|
| 200 | Atualizado |
| 400 `VALIDATION_ERROR` | `WEBHOOK_INVALID_URL` / `WEBHOOK_INVALID_EVENTS` em `details` ou body vazio |
| 401 `UNAUTHORIZED` | JWT ausente ou inválido |
| 404 `WEBHOOK_NOT_FOUND` | `id` inexistente |

Semântica: a mudança em `events` ou `active` vale só para eventos **futuros**. O filtro é aplicado na inserção da outbox ([09:34] Bruno). Eventos já enfileirados para um endpoint que foi desativado vão para a DLQ com `WEBHOOK_ENDPOINT_INACTIVE` (§5.2) e podem ser reprocessados se ele for reativado **(impl.)**.

#### EP-4 · `DELETE /api/v1/webhooks/:id` — remover webhook

Response `204 No Content` (sem corpo).

| Status | Quando |
|---|---|
| 204 | Removido |
| 401 `UNAUTHORIZED` | JWT ausente ou inválido |
| 404 `WEBHOOK_NOT_FOUND` | `id` inexistente |

Semântica: remove a configuração e, por `onDelete: Cascade`, os eventos de outbox ainda não entregues e o histórico de entregas daquele endpoint. Entradas de DLQ ficam como evidência **(impl.)**.

#### EP-5 · `POST /api/v1/webhooks/:id/rotate-secret` — rotacionar secret

Request: sem corpo.

Response `200 OK`:
```json
{
  "id": "b3e0c7d2-5a41-4c8e-8f0b-2d9a6e1f4c33",
  "secret": "whsec_9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4b3c2d1e0f9a8b",
  "previousSecretExpiresAt": "2026-11-06T15:30:00.000Z"
}
```

| Status | Quando |
|---|---|
| 200 | Nova secret gerada. A anterior vale até `previousSecretExpiresAt` (+24h) ([09:21] Sofia) |
| 401 `UNAUTHORIZED` | JWT ausente ou inválido |
| 404 `WEBHOOK_NOT_FOUND` | `id` inexistente |

#### EP-6 · `GET /api/v1/webhooks/:id/deliveries` — histórico de entregas

Retorna as **últimas 100** tentativas, da mais recente para a mais antiga ([09:34] Marcos).

Response `200 OK`:
```json
{
  "data": [
    {
      "id": "0d4f1e2a-7b3c-4a9d-8e6f-5c2b1a0d9e8f",
      "eventId": "9e2d7c4a-1b6f-4e3d-a8c5-7f0b2e9d4c61",
      "eventType": "order.status_changed",
      "attemptNumber": 2,
      "success": true,
      "responseStatus": 200,
      "responseBody": "{\"received\":true}",
      "durationMs": 184,
      "errorCode": null,
      "payload": { "event_id": "9e2d7c4a-1b6f-4e3d-a8c5-7f0b2e9d4c61", "event_type": "order.status_changed", "to_status": "SHIPPED", "...": "..." },
      "createdAt": "2026-11-05T14:02:11.412Z"
    },
    {
      "id": "7a1c3e5b-2d4f-4b6a-9c8e-1f3a5b7d9c2e",
      "eventId": "9e2d7c4a-1b6f-4e3d-a8c5-7f0b2e9d4c61",
      "eventType": "order.status_changed",
      "attemptNumber": 1,
      "success": false,
      "responseStatus": null,
      "responseBody": null,
      "durationMs": 10000,
      "errorCode": "WEBHOOK_DELIVERY_TIMEOUT",
      "payload": { "...": "..." },
      "createdAt": "2026-11-05T14:01:09.877Z"
    }
  ]
}
```

| Status | Quando |
|---|---|
| 200 | Histórico (pode ser vazio) |
| 401 `UNAUTHORIZED` | JWT ausente ou inválido |
| 404 `WEBHOOK_NOT_FOUND` | `id` inexistente |

#### EP-7 · `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — reprocessar evento da DLQ

Exige `requireRole('ADMIN')` ([09:36] Sofia, [09:36] Larissa).

Request: sem corpo.

Response `202 Accepted`:
```json
{
  "deadLetterId": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "eventId": "9e2d7c4a-1b6f-4e3d-a8c5-7f0b2e9d4c61",
  "outboxStatus": "PENDING",
  "replayedAt": "2026-11-06T09:15:00.000Z",
  "replayedById": "a7b8c9d0-e1f2-4a3b-8c4d-5e6f7a8b9c0d"
}
```

| Status | Quando |
|---|---|
| 202 | Evento recolocado na outbox como pendente ([09:18] Diego) |
| 401 `UNAUTHORIZED` | JWT ausente ou inválido |
| 403 `FORBIDDEN` | Usuário sem role `ADMIN` (mensagem `Insufficient permissions`) |
| 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND` | `id` inexistente |
| 409 `WEBHOOK_REPLAY_CONFLICT` | O evento já foi recolocado e ainda está pendente ou foi entregue |

### 6.2 Contrato do webhook enviado ao cliente

```http
POST https://hooks.atlascomercial.com.br/oms/orders
Content-Type: application/json
X-Event-Id: 9e2d7c4a-1b6f-4e3d-a8c5-7f0b2e9d4c61
X-Webhook-Id: b3e0c7d2-5a41-4c8e-8f0b-2d9a6e1f4c33
X-Timestamp: 2026-11-05T14:01:59.512Z
X-Signature: sha256=5d41402abc4b2a76b9719d911017c592ae2f1c0e8b4a6d3f7c9e2b1a0d8f6e4c
```

| Header | Conteúdo | Fonte |
|---|---|---|
| `Content-Type` | `application/json` | [09:44] Diego |
| `X-Event-Id` | UUID do evento, estável entre tentativas e replays | [09:25] Diego |
| `X-Webhook-Id` | `id` do endpoint cadastrado | [09:44] Sofia |
| `X-Timestamp` | Momento do envio (ISO 8601), para o cliente detectar replay se quiser | [09:44] Diego |
| `X-Signature` | `sha256=<hex(HMAC-SHA256(secret, corpo bruto))>`. Durante a rotação: `sha256=<nova>,sha256=<antiga>` **(impl.)** | [09:20] Sofia, [09:21] Sofia |

**Semântica da resposta do cliente:** qualquer `2xx` em até 10s conta como entregue. Todo o resto (timeout, erro de conexão, 3xx, 4xx, 5xx) é falha e vai para retry (§5.3). Redirects não são seguidos **(impl.)**.

**Verificação pelo cliente** (para o portal do desenvolvedor, [09:40] Marcos): recalcular `HMAC-SHA256(secret, rawBody)` sobre os bytes recebidos, comparar com uma das assinaturas do header usando comparação de tempo constante e descartar `X-Event-Id` já processado ([09:25] Diego).

### 6.3 Payload do evento `order.status_changed`

```json
{
  "event_id": "9e2d7c4a-1b6f-4e3d-a8c5-7f0b2e9d4c61",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-05T14:01:57.004Z",
  "order_id": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f1c2b9e-3d7a-4f7e-9a51-0c2d8e4b7a10",
  "total_cents": 15900
}
```

- Campos conforme [09:43] Diego. `timestamp` é o instante da mudança de status (renderizado na inserção), enquanto `X-Timestamp` é o instante do envio.
- Mapeamento a partir do modelo `Order` (`prisma/schema.prisma`): `order_id ← id`, `order_number ← orderNumber`, `customer_id ← customerId`, `total_cents ← totalCents`.
- **Sem `items`.** Detalhes via `GET /api/v1/orders/:id` ([09:43] Diego).
- Tamanho máximo de 64KB (65.536 bytes do corpo serializado). Acima disso, não envia ([09:24] Larissa).

## 7. Matriz de erros

Classes novas em `src/modules/webhooks/webhook.errors.ts`, estendendo `AppError` (`src/shared/errors/app-error.ts`) ou as classes de `src/shared/errors/http-errors.ts`. Os erros da API passam pelo `errorMiddleware` sem nenhuma alteração nele. Os erros do worker não chegam a um cliente HTTP: viram `errorCode` em `webhook_deliveries`, `reason` em `webhook_dead_letter` e campo `code` nos logs.

| Código | Origem | HTTP | Classe / mecanismo | Quando | Retry? | Ação |
|---|---|---|---|---|---|---|
| `WEBHOOK_NOT_FOUND` | API | 404 | `WebhookNotFoundError extends AppError` | `:id` de webhook inexistente (EP-3..EP-6) | — | Corrigir o id |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | API | 404 | `WebhookCustomerNotFoundError extends AppError` | `customerId` inexistente (EP-1) | — | Corrigir o customer |
| `WEBHOOK_INVALID_URL` | API | 400 | Mensagem de issue Zod → `ValidationError` (`VALIDATION_ERROR` + `details`) | URL malformada ou não `https` ([09:23] Sofia) | — | Usar `https://` |
| `WEBHOOK_INVALID_EVENTS` | API | 400 | Mensagem de issue Zod → `ValidationError` | `events` vazio, com duplicata ou com valor fora da lista permitida | — | Corrigir a lista |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | API | 404 | `WebhookDeadLetterNotFoundError extends AppError` | `:id` de DLQ inexistente (EP-7) | — | Corrigir o id |
| `WEBHOOK_REPLAY_CONFLICT` | API | 409 | `extends ConflictError` | Replay de evento já recolocado na outbox | — | Aguardar o resultado do replay anterior |
| `WEBHOOK_SECRET_REQUIRED` | Worker | — | Validação antes de assinar | Endpoint sem `secret` (inconsistência de dados) ([09:28] Bruno) | Não → DLQ | Investigar e rotacionar a secret |
| `WEBHOOK_ENDPOINT_INACTIVE` | Worker | — | Validação antes de enviar | Endpoint desativado depois do enfileiramento | Não → DLQ | Reativar e fazer replay, se desejado |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | Worker | — | `Buffer.byteLength(body) > 65536` | Payload acima de 64KB ([09:24] Larissa) | Não → DLQ | Investigar a origem do payload |
| `WEBHOOK_DELIVERY_TIMEOUT` | Worker | — | `AbortSignal.timeout(10000)` | Cliente não respondeu em 10s ([09:42] Diego) | Sim | Automático (§5.3) |
| `WEBHOOK_DELIVERY_HTTP_ERROR` | Worker | — | `response.status` fora de 2xx | Cliente respondeu 3xx/4xx/5xx | Sim | Automático |
| `WEBHOOK_DELIVERY_NETWORK_ERROR` | Worker | — | Exceção do `fetch` (DNS, conexão recusada, TLS) | Endpoint inalcançável | Sim | Automático |
| `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` | Worker | — | `attempts > 5` | Esgotadas as 5 retentativas ([09:15] Diego) | Não → DLQ | Replay manual (EP-7) |

Erros já existentes que continuam valendo sem mudança: `UNAUTHORIZED` (401) e `FORBIDDEN` (403) de `src/middlewares/auth.middleware.ts`, e `INTERNAL_SERVER_ERROR` (500) do `errorMiddleware`. Este último também cobre a falha ao inserir na outbox durante `changeStatus`: o erro propaga, a transação faz rollback e o `PATCH /orders/:id/status` responde 500 ([09:40] Bruno).

## 8. Estratégias de resiliência

| Aspecto | Estratégia | Fonte |
|---|---|---|
| Desacoplamento | Envio fora da transação e fora do processo da API | [ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) |
| Timeout | 10s por chamada HTTP (`AbortSignal.timeout`) | [09:42] Diego |
| Retries | 5 retentativas depois do envio inicial | [09:15] Diego, [09:17] Larissa |
| Backoff | Exponencial fixo: 1m, 5m, 30m, 2h, 12h | [09:17] Diego |
| Fallback | DLQ persistida + replay manual por ADMIN. Sem e-mail nesta fase | [09:18] Diego, [09:37] Larissa |
| Crash do worker | Eventos `PROCESSING` voltam a `PENDING` na partida, com reenvio coberto pelo at-least-once | [09:24] Diego (impl.) |
| Restart da API | Não afeta entregas (processo separado) | [09:11] Diego |
| Falha do banco | O ciclo falha, loga `webhook_poll_failed` e tenta de novo no próximo tick (2s). Nada se perde, porque o estado está na outbox | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) (impl.) |
| Cliente lento | Timeout de 10s limita o tempo de um lote. Processamento sequencial preserva a ordem | [09:42] Diego, [09:12] Diego |
| Payload anômalo | Limite de 64KB → DLQ sem tentativa | [09:23] Sofia, [09:24] Larissa |
| Sobrecarga do cliente | **Sem** rate limiting nesta fase. Observar via métricas (§9.1) | [09:39] Larissa |

## 9. Observabilidade

O projeto não tem biblioteca de métricas nem de tracing, e a decisão é não adicionar dependência ([09:29] Bruno). A observabilidade se apoia em **logs estruturados Pino**, em **consultas SQL** às tabelas do módulo e em **IDs de correlação**.

### 9.1 Métricas

Derivadas de logs ou de SQL. Os nomes padronizados permitem exportar depois sem retrabalho **(impl.)**.

| Métrica | Tipo | Como obter | Uso / alerta sugerido |
|---|---|---|---|
| `webhook_delivery_latency_ms` | Histograma | `webhook_deliveries.createdAt` (1ª tentativa) − `webhook_outbox.createdAt` | Meta: < 10s ([09:02] Marcos) |
| `webhook_outbox_pending_count` | Gauge | `COUNT(*) WHERE status='PENDING'` | Crescimento contínuo indica worker parado ou lento |
| `webhook_outbox_oldest_pending_age_s` | Gauge | `now() − MIN(createdAt) WHERE status='PENDING' AND attempts=0` | > 10s viola o objetivo de latência |
| `webhook_deliveries_total{result}` | Contador | Logs `webhook_delivery_succeeded` / `webhook_delivery_failed` | Taxa de sucesso por endpoint |
| `webhook_delivery_duration_ms` | Histograma | `webhook_deliveries.durationMs` | Clientes lentos perto do timeout |
| `webhook_retries_scheduled_total` | Contador | Log `webhook_retry_scheduled` | Instabilidade de clientes |
| `webhook_dead_letter_total` | Contador / gauge | Log `webhook_moved_to_dead_letter` / `COUNT(*)` na DLQ sem `replayedAt` | Qualquer entrada nova pede ação manual |
| `webhook_events_per_customer_per_minute` | Gauge | `webhook_outbox` agrupado por endpoint/minuto | Insumo para a questão em aberto de rate limiting ([09:39] Diego) |

### 9.2 Logs

Logger único: `logger` de `src/shared/logger/index.ts`. No worker, `logger.child({ component: 'webhook-worker' })`. Os nomes de evento seguem o padrão `snake_case` já usado (`server_started`, `http_request`).

| Evento | Nível | Campos |
|---|---|---|
| `webhook_events_enqueued` | info | `orderId`, `fromStatus`, `toStatus`, `eventIds[]`, `webhookIds[]` |
| `webhook_worker_started` / `webhook_worker_stopped` | info | `pollIntervalMs`, `batchSize`, `recoveredProcessing` |
| `webhook_poll_cycle` | debug | `selected`, `skippedForOrdering`, `durationMs` |
| `webhook_delivery_succeeded` | info | `eventId`, `webhookId`, `orderId`, `attemptNumber`, `responseStatus`, `durationMs` |
| `webhook_delivery_failed` | warn | os mesmos + `code` (`WEBHOOK_DELIVERY_*`) |
| `webhook_retry_scheduled` | info | `eventId`, `attempts`, `nextAttemptAt` |
| `webhook_moved_to_dead_letter` | warn | `eventId`, `webhookId`, `reason`, `attempts` |
| `webhook_dead_letter_replayed` | info (auditoria) | `deadLetterId`, `eventId`, `adminUserId` ([09:36] Sofia) |
| `webhook_secret_rotated` | info | `webhookId`, `previousSecretExpiresAt` (nunca o valor da secret) |
| `webhook_poll_failed` | error | `err` |

**Proteção de dados:** adicionar `'*.secret'` e `'*.previousSecret'` aos `redactPaths` de `src/shared/logger/index.ts`. Nenhum log inclui o payload completo nem o header `X-Signature`.

### 9.3 Tracing

Sem tracing distribuído nesta fase (sem dependência nova, [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)). O rastreamento ponta a ponta usa IDs de correlação presentes em todos os logs do módulo:
- `orderId` liga o `PATCH /orders/:id/status` (log `http_request` com `requestId`, de `src/middlewares/request-logger.middleware.ts`) ao `webhook_events_enqueued`.
- `eventId` liga o enfileiramento, cada tentativa (`webhook_deliveries`), a DLQ, o replay e o que o cliente recebeu (`X-Event-Id`). É o identificador que o suporte pede ao cliente.
- `webhookId` (`X-Webhook-Id`) separa os endpoints de um mesmo cliente ([09:44] Sofia).

## 10. Dependências e compatibilidade

| Item | Detalhe |
|---|---|
| Runtime | Node ≥ 20 (`package.json` › `engines`): `fetch`, `AbortSignal.timeout` e `node:crypto` nativos. Nenhuma dependência npm nova |
| Banco | MySQL 8.0 (`docker-compose.yml`). Migration Prisma **aditiva** (4 tabelas + 1 enum + relação em `Customer`) |
| Prisma | `@prisma/client` 5.22.0, uma instância por processo ([09:30] Bruno) |
| Configuração | Mesma `DATABASE_URL` e validação de `src/config/env.ts`. Intervalo, lote, timeout e backoff ficam como constantes em `src/modules/webhooks/webhook.constants.ts` **(impl.)** |
| Operação | Novo processo: `npm run worker` (dev: `tsx --env-file=.env src/worker.ts`; prod: `node --env-file=.env dist/worker.js`), em instância **única** ([ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)) |
| Compatibilidade de API | Nenhum endpoint existente muda de contrato. `PATCH /orders/:id/status` mantém a mesma resposta e só passa a falhar (500) se a gravação na outbox falhar |
| Compatibilidade de dados | Pedidos e histórico existentes não são tocados. Não há backfill de eventos passados |
| Cliente (consumidor) | Endpoint HTTPS, verificação HMAC, deduplicação por `X-Event-Id`, resposta 2xx em < 10s |
| Pessoas e prazo | ~3 sprints, com revisão de segurança da Sofia (≥ 2 dias úteis) antes do deploy ([09:46] Larissa, [09:46] Sofia) |

## 11. Critérios de aceite técnicos

| ID | Critério |
|---|---|
| CA-1 | Mudar o status de um pedido cujo customer tem webhook ativo inscrito no `toStatus` cria exatamente 1 linha `PENDING` na outbox por endpoint inscrito, na mesma transação |
| CA-2 | Sem endpoint inscrito no `toStatus` (ou com o endpoint inativo), nenhuma linha é criada |
| CA-3 | Se o insert na outbox falhar (simulado), o status do pedido, o histórico e o estoque ficam inalterados |
| CA-4 | Com o worker rodando e o cliente respondendo 200, o evento fica `DELIVERED` em < 10s após o commit |
| CA-5 | O corpo recebido bate com §6.3, sem `items`, e os headers `X-Event-Id`, `X-Webhook-Id`, `X-Timestamp`, `X-Signature` e `Content-Type` estão presentes |
| CA-6 | `X-Signature` confere com `HMAC-SHA256(secret, rawBody)`. Durante as 24h após a rotação, as assinaturas com a secret nova **e** com a antiga conferem. Depois, só a nova |
| CA-7 | Cliente que não responde em 10s gera `WEBHOOK_DELIVERY_TIMEOUT` e retry agendado em +1min |
| CA-8 | Depois do envio inicial + 5 retentativas com falha, a próxima tentativa segue 1m/5m/30m/2h/12h, o evento vai para `webhook_dead_letter` e a outbox fica `FAILED` |
| CA-9 | O replay por ADMIN volta o evento a `PENDING` com o **mesmo** `eventId`. OPERATOR recebe 403. Fica registrado `replayedById` e o log de auditoria |
| CA-10 | Cadastro com URL `http://` retorna 400 com `WEBHOOK_INVALID_URL` em `details` |
| CA-11 | O `secret` aparece só nas respostas de EP-1 e EP-5. Nunca em EP-2/EP-3 nem em logs |
| CA-12 | Payload > 64KB vai para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE` sem nenhuma chamada HTTP |
| CA-13 | Dois eventos do mesmo pedido para o mesmo endpoint (ex.: `PROCESSING` em retry e `SHIPPED`) chegam na ordem de criação |
| CA-14 | `GET /webhooks/:id/deliveries` retorna no máximo 100 registros, do mais recente para o mais antigo |
| CA-15 | Reiniciar a API não interrompe o worker. Matar o worker no meio de um ciclo e reiniciar leva os eventos `PROCESSING` de volta ao envio |
| CA-16 | Testes de integração em Vitest + Supertest (padrão de `tests/orders.test.ts`) cobrindo CA-1 a CA-14, com `tests/setup.ts` limpando as tabelas novas |

## 12. Integração com o sistema existente

| # | Arquivo real | Como o módulo de webhooks se integra | Fonte |
|---|---|---|---|
| I-1 | `src/modules/orders/order.service.ts` | **Única alteração em código de pedidos.** Em `changeStatus`, dentro do `this.prisma.$transaction(async (tx) => {...})`, logo depois de `tx.orderStatusHistory.create(...)`, adicionar `await publishWebhookEvent(tx, order, from, to);`. O `order` já carregado no início da transação tem `customerId`, `orderNumber` e `totalCents`. `tx` é o `Prisma.TransactionClient` (alias `TxClient` já declarado no arquivo). O construtor de `OrderService` **não muda**: nada de repository injetado. `create()` não é alterado | [09:40] Bruno, [09:41] Bruno, [09:41] Diego |
| I-2 | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts` | Os erros do módulo estendem `AppError` quando o código precisa ser `WEBHOOK_*` (porque `NotFoundError` fixa o código `NOT_FOUND`) e `ConflictError` para `WEBHOOK_REPLAY_CONFLICT`, no mesmo molde de `InvalidStatusTransitionError` e `InsufficientStockError`. Ficam em `src/modules/webhooks/webhook.errors.ts` e podem ser reexportados por `src/shared/errors/index.ts` | [09:28] Bruno, [09:29] Larissa |
| I-3 | `src/middlewares/error.middleware.ts` | **Sem alteração.** O ramo `err instanceof AppError` já serializa `{ error: { code, message, details } }` para os novos erros. Os ramos de Zod e Prisma (`P2002`, `P2025`) também valem para o módulo | [09:29] Bruno |
| I-4 | `src/middlewares/validate.middleware.ts` + `src/modules/webhooks/webhook.schemas.ts` | Schemas Zod no padrão de `order.schemas.ts`: `createWebhookSchema` (`customerId: z.string().uuid()`, `url: z.string().url().refine(u => u.startsWith('https://'), 'WEBHOOK_INVALID_URL: url must use https')`, `events: z.array(z.enum([...])).min(1)`), `updateWebhookSchema`, `webhookIdParamSchema`, `listWebhooksQuerySchema`. Aplicados com `validate({ body, params, query })` | [09:23] Sofia, [09:30] Larissa |
| I-5 | `src/middlewares/auth.middleware.ts` | `router.use(authenticate)` em todas as rotas de webhook, como em `order.routes.ts`. `requireRole('ADMIN')` no replay, como em `user.routes.ts`. O `req.user.id` alimenta `replayedById` | [09:36] Larissa, [09:37] Sofia |
| I-6 | `src/routes/index.ts` | Adicionar `webhooks: WebhookController` ao tipo `Controllers` e montar `router.use('/webhooks', buildWebhookRouter(...))` e `router.use('/admin/webhooks', buildWebhookAdminRouter(...))` | [09:27] Bruno |
| I-7 | `src/app.ts` | Em `buildControllers`, instanciar `WebhookRepository(prisma)` → `WebhookService(repository, prisma)` → `WebhookController(service)` e incluir no objeto retornado. Mesmo padrão de composição manual dos outros módulos | [09:30] Larissa |
| I-8 | `src/server.ts` → novo `src/worker.ts` | `src/worker.ts` replica a estrutura de `bootstrap()` de `server.ts`, com os handlers `SIGINT`/`SIGTERM`, `prisma.$disconnect()` e `logger.fatal` em falha de bootstrap. Em vez de `app.listen`, inicia `startWebhookWorker(prisma)` de `src/modules/webhooks/webhook.worker.ts` | [09:11] Larissa, [09:28] Bruno |
| I-9 | `src/config/database.ts` | O worker chama `createPrismaClient()` para ter a **própria** instância. Mesma `DATABASE_URL`, outro processo | [09:30] Bruno |
| I-10 | `src/shared/logger/index.ts` | Reuso do `logger` Pino. Incluir `'*.secret'` e `'*.previousSecret'` em `redactPaths` | [09:29] Bruno |
| I-11 | `src/shared/http/response.ts` | `paginated()` na listagem de webhooks (EP-2), mesmo formato de `GET /orders` | [09:30] Larissa |
| I-12 | `src/modules/orders/order.status.ts` | Fonte dos valores aceitos em `events`. Como nenhuma transição leva a `PENDING`, ele fica fora da lista | Código |
| I-13 | `prisma/schema.prisma` + `prisma/migrations/` | Novos models (§4), relação `webhookEndpoints` em `Customer` e nova migration gerada por `npm run db:migrate` | [09:06] Diego, [09:18] Diego, [09:21] Bruno |
| I-14 | `package.json` | Novo script `"worker": "tsx --env-file=.env src/worker.ts"` (dev) e, por consistência com `start`, `"start:worker": "node --env-file=.env dist/worker.js"` | [09:11] Larissa |
| I-15 | `tests/setup.ts`, `tests/helpers/factories.ts` | Incluir `webhookDeadLetter`, `webhookDelivery`, `webhookOutbox` e `webhookEndpoint` no `deleteMany` do `beforeEach`, antes de `customer`. Adicionar a factory `createTestWebhook()` | Código |

Estrutura final do módulo ([09:27] Bruno, [09:28] Bruno):

```
src/
├── worker.ts                         # novo entry-point (npm run worker)
└── modules/webhooks/
    ├── webhook.controller.ts
    ├── webhook.service.ts            # CRUD, rotação, deliveries, replay
    ├── webhook.repository.ts
    ├── webhook.routes.ts             # /webhooks e /admin/webhooks
    ├── webhook.schemas.ts
    ├── webhook.errors.ts             # erros WEBHOOK_*
    ├── webhook.constants.ts          # 2s, lote, 10s, backoff, 64KB, 24h
    ├── webhook.publisher.ts          # publishWebhookEvent(tx, order, from, to)
    ├── webhook.signer.ts             # HMAC-SHA256
    └── webhook.worker.ts             # loop de polling + entrega + retry + DLQ
```

## 13. Riscos e mitigação

| Risco | Prob. | Impacto | Mitigação técnica |
|---|---|---|---|
| Transação de `changeStatus` mais lenta pelas consultas e inserts extras | Média | Médio | Uma consulta indexada (`customerId, active`) e um `createMany`. Payload enxuto ([09:44] Bruno) |
| Crescimento da `webhook_outbox` degrada o polling | Média | Médio | Índices `status/createdAt` e lote pequeno ([09:08] Diego). Arquivamento é questão em aberto |
| Worker parado sem ninguém perceber | Média | Alto | Gauges `pending_count` e `oldest_pending_age` (§9.1). Logs de start/stop |
| Duplicatas por crash ou timeout | Alta | Baixo | At-least-once documentado e `X-Event-Id` estável ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) |
| Vazamento de secret (log, resposta) | Baixa | Alto | Secret só em EP-1/EP-5, redaction no Pino, rotação de 24h e revisão da Sofia |
| Evento em retry segura eventos seguintes do mesmo pedido por até ~15h | Baixa | Médio | Bloqueio só por `(endpoint, order_id)`, sem afetar outros pedidos. A DLQ libera a fila |
| Segundo worker iniciado por engano quebra a ordem e a recuperação de `PROCESSING` | Baixa | Médio | Instância única documentada como restrição de deploy ([ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)) |
| Rajada de eventos sobrecarrega um cliente | Média | Médio | Sem rate limiting por decisão. Métrica `events_per_customer_per_minute` sustenta a decisão futura ([09:39] Larissa) |
