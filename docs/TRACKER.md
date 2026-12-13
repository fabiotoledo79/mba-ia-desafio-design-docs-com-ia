# Tracker de Rastreabilidade

Cada item registrado em PRD, RFC, ADRs e FDD aparece abaixo com a sua origem: a transcrição da reunião (`TRANSCRICAO.md`, no formato `[hh:mm] Nome`) ou um arquivo real do código base. Quando um item tem mais de uma origem, a primeira é a principal. Itens marcados **(impl.)** no FDD são escolhas de implementação. A linha deles aponta para a decisão da reunião que motivou a escolha.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-CTX-01 | `docs/PRD.md` | Contexto | Clientes fazem polling em GET /orders, integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | `docs/PRD.md` | Contexto | Pedido formal de 3 clientes B2B (Atlas, MaxDistribuição, Nova Cargo) | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-03 | `docs/PRD.md` | Restrição | Risco de churn da Atlas se não entregar até o fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-04 | `docs/PRD.md` | Contexto | Máquina de estados do pedido (PENDING→…→DELIVERED / CANCELLED) | CODIGO | `src/modules/orders/order.status.ts` |
| PRD-PUB-01 | `docs/PRD.md` | Público-alvo | Usuários autenticados que representam o cliente cadastram via API com JWT | TRANSCRICAO | [09:32] Marcos |
| PRD-PUB-02 | `docs/PRD.md` | Público-alvo | Administradores (ADMIN) reprocessam DLQ | TRANSCRICAO | [09:36] Sofia |
| PRD-CEN-02 | `docs/PRD.md` | Cenário | Cliente em manutenção planejada de 2h recebe eventos depois | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-03 | `docs/PRD.md` | Cenário | Secret vazada em log do cliente → rotação | TRANSCRICAO | [09:22] Diego |
| PRD-OBJ-01 | `docs/PRD.md` | Objetivo/Métrica | Latência < 10s entre mudança de status e 1ª tentativa | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | `docs/PRD.md` | Objetivo/Métrica | 3 de 3 clientes solicitantes ativos; Atlas até fim de novembro | TRANSCRICAO | [09:45] Marcos |
| PRD-OBJ-03 | `docs/PRD.md` | Objetivo/Métrica | 100% dos eventos entregues ou na DLQ (0 perdidos) | TRANSCRICAO | [09:06] Diego |
| PRD-OBJ-04 | `docs/PRD.md` | Objetivo/Métrica | 0 mudanças de status bloqueadas por cliente lento | TRANSCRICAO | [09:04] Bruno |
| PRD-OBJ-05 | `docs/PRD.md` | Objetivo/Métrica | Entrega em 3 sprints com revisão de segurança | TRANSCRICAO | [09:46] Larissa |
| PRD-OUT-01 | `docs/PRD.md` | Fora de escopo | E-mail ao cliente em falhas repetidas (adiado) | TRANSCRICAO | [09:37] Larissa |
| PRD-OUT-02 | `docs/PRD.md` | Fora de escopo | Dashboard visual (projeto do frontend) | TRANSCRICAO | [09:40] Larissa |
| PRD-OUT-03 | `docs/PRD.md` | Fora de escopo | Rate limiting de saída (observar e decidir depois) | TRANSCRICAO | [09:39] Larissa |
| PRD-OUT-04 | `docs/PRD.md` | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| PRD-OUT-05 | `docs/PRD.md` | Fora de escopo | Arquivamento de eventos entregues (~30 dias) | TRANSCRICAO | [09:08] Diego |
| PRD-OUT-06 | `docs/PRD.md` | Fora de escopo | Ordem global / múltiplos workers | TRANSCRICAO | [09:13] Diego |
| PRD-OUT-07 | `docs/PRD.md` | Fora de escopo | Exactly-once | TRANSCRICAO | [09:25] Diego |
| PRD-OUT-08 | `docs/PRD.md` | Fora de escopo | Itens do pedido no payload | TRANSCRICAO | [09:43] Diego |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook (URL + status); customer_id explícito, não do JWT | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Editar webhook (PATCH) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Remover webhook (DELETE) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Listar webhooks de um customer (GET) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Filtro de status por webhook | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Mudança de status gera notificação aos webhooks inscritos | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Conteúdo da notificação (ids, transição, total; sem itens) | TRANSCRICAO | [09:43] Diego |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Notificação assinada com HMAC-SHA256 | TRANSCRICAO | [09:20] Sofia |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Rotação de secret com 24h de validade da anterior | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | X-Event-Id para dedup e X-Webhook-Id para identificar o cadastro | TRANSCRICAO | [09:25] Diego; [09:44] Sofia |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Retentativas automáticas 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| PRD-FR-13 | `docs/PRD.md` | Requisito Funcional | DLQ com payload, motivo e data | TRANSCRICAO | [09:18] Diego |
| PRD-FR-14 | `docs/PRD.md` | Requisito Funcional | Replay manual da DLQ por ADMIN, auditado | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-15 | `docs/PRD.md` | Requisito Funcional | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-16 | `docs/PRD.md` | Requisito Funcional | URL não HTTPS recusada com erro de validação | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | < 10s; polling a cada 2s | TRANSCRICAO | [09:09] Diego |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Timeout de 10s por chamada | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Atomicidade status ↔ evento | TRANSCRICAO | [09:40] Bruno |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | Entrega at-least-once | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | Ordem só por pedido com worker único | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-06 | `docs/PRD.md` | Requisito Não Funcional | Cliente lento não afeta mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-07 | `docs/PRD.md` | Requisito Não Funcional | Worker em processo separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-08 | `docs/PRD.md` | Requisito Não Funcional | Secret única por endpoint | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-09 | `docs/PRD.md` | Requisito Não Funcional | Somente HTTPS | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Replay só ADMIN; CRUD qualquer autenticado por ora | TRANSCRICAO | [09:37] Sofia |
| PRD-NFR-11 | `docs/PRD.md` | Requisito Não Funcional | Revisão de segurança ≥ 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-NFR-12 | `docs/PRD.md` | Requisito Não Funcional | Limite de payload 64KB; erro se ultrapassar | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-13 | `docs/PRD.md` | Requisito Não Funcional | Sem infra nova nem biblioteca nova | TRANSCRICAO | [09:07] Diego; [09:29] Bruno |
| PRD-NFR-14 | `docs/PRD.md` | Requisito Não Funcional | Logs com Pino; replays auditáveis | TRANSCRICAO | [09:29] Bruno |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Fluxo changeStatus do OrderService | CODIGO | `src/modules/orders/order.service.ts` |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | authenticate / requireRole existentes | CODIGO | `src/middlewares/auth.middleware.ts` |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Portal do desenvolvedor mantido pelo PM | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Confirmação de prazo com a Atlas | TRANSCRICAO | [09:47] Marcos |
| PRD-RSK-01 | `docs/PRD.md` | Risco | Perder a Atlas por atraso | TRANSCRICAO | [09:00] Marcos |
| PRD-RSK-02 | `docs/PRD.md` | Risco | Cliente processa duplicata | TRANSCRICAO | [09:25] Sofia |
| PRD-RSK-03 | `docs/PRD.md` | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego |
| PRD-RSK-04 | `docs/PRD.md` | Risco | Cliente fora do ar > ~15h | TRANSCRICAO | [09:17] Marcos |
| PRD-RSK-05 | `docs/PRD.md` | Risco | Rajada de eventos sobrecarrega cliente | TRANSCRICAO | [09:38] Diego |
| PRD-RSK-06 | `docs/PRD.md` | Risco | Crescimento da tabela de eventos | TRANSCRICAO | [09:07] Bruno |
| PRD-RSK-07 | `docs/PRD.md` | Risco | Necessidade futura de múltiplos workers | TRANSCRICAO | [09:13] Bruno |
| PRD-TST-01 | `docs/PRD.md` | Estratégia de teste | Testes de integração no padrão Vitest + Supertest | CODIGO | `tests/orders.test.ts` |
| PRD-TST-02 | `docs/PRD.md` | Estratégia de teste | Meio sprint para integração no order.service e testes ponta a ponta | TRANSCRICAO | [09:46] Larissa |
| RFC-META-01 | `docs/RFC.md` | Metadado | Autora Larissa; revisores = participantes; doc aberto ao fim da call | TRANSCRICAO | [09:50] Larissa |
| RFC-CTX-01 | `docs/RFC.md` | Contexto | Tempo real = < 10s para os clientes | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-02 | `docs/RFC.md` | Restrição | Fluxo apenas outbound | TRANSCRICAO | [09:03] Sofia |
| RFC-CTX-03 | `docs/RFC.md` | Contexto | Transação de changeStatus já atualiza orders, history e estoque | CODIGO | `src/modules/orders/order.service.ts` |
| RFC-PROP-01 | `docs/RFC.md` | Decisão | Gravação do evento na outbox na mesma transação | TRANSCRICAO | [09:06] Diego |
| RFC-PROP-02 | `docs/RFC.md` | Decisão | Payload enxuto, snapshot, ≤ 64KB | TRANSCRICAO | [09:52] Larissa |
| RFC-PROP-03 | `docs/RFC.md` | Decisão | Worker separado, polling 2s, ordem por pedido | TRANSCRICAO | [09:10] Larissa |
| RFC-PROP-04 | `docs/RFC.md` | Decisão | Timeout 10s, backoff, DLQ, replay ADMIN | TRANSCRICAO | [09:17] Larissa |
| RFC-PROP-05 | `docs/RFC.md` | Decisão | HTTPS + HMAC-SHA256 com secret por endpoint e rotação 24h | TRANSCRICAO | [09:22] Sofia |
| RFC-PROP-06 | `docs/RFC.md` | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| RFC-PROP-07 | `docs/RFC.md` | Requisito Funcional | Superfície de API: CRUD, rotação, histórico, replay | TRANSCRICAO | [09:33] Bruno |
| RFC-PROP-08 | `docs/RFC.md` | Decisão | Módulo src/modules/webhooks nos padrões existentes | TRANSCRICAO | [09:30] Larissa |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa descartada | Envio HTTP síncrono em changeStatus | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa descartada | Redis Streams / fila dedicada | TRANSCRICAO | [09:07] Larissa |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa descartada | Trigger MySQL para acordar o worker | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa descartada | Worker no processo da API | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa descartada | Retry indefinido / só 3 tentativas | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-06 | `docs/RFC.md` | Alternativa descartada | Secret global | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-07 | `docs/RFC.md` | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-08 | `docs/RFC.md` | Alternativa descartada | Renderizar payload no envio | TRANSCRICAO | [09:52] Larissa |
| RFC-Q-01 | `docs/RFC.md` | Questão em aberto | Rate limiting de saída | TRANSCRICAO | [09:39] Diego |
| RFC-Q-02 | `docs/RFC.md` | Questão em aberto | Escalar para múltiplos workers (partição por order_id / lock) | TRANSCRICAO | [09:13] Diego |
| RFC-Q-03 | `docs/RFC.md` | Questão em aberto | E-mail em falhas repetidas (próxima fase) | TRANSCRICAO | [09:37] Larissa |
| RFC-Q-04 | `docs/RFC.md` | Questão em aberto | Endurecer autorização do CRUD | TRANSCRICAO | [09:37] Sofia |
| RFC-Q-05 | `docs/RFC.md` | Questão em aberto | Arquivamento da outbox (~30 dias) | TRANSCRICAO | [09:08] Diego |
| RFC-IMP-01 | `docs/RFC.md` | Impacto | ~3 sprints, revisão da Sofia no fim | TRANSCRICAO | [09:47] Larissa |
| RFC-IMP-02 | `docs/RFC.md` | Impacto | Clientes precisam deduplicar; portal documenta | TRANSCRICAO | [09:26] Marcos |
| RFC-RSK-01 | `docs/RFC.md` | Risco | Prazo com cliente âncora; escopo enxuto | TRANSCRICAO | [09:48] Larissa |
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Outbox no MySQL, atômica com a mudança de status | TRANSCRICAO | [09:08] Larissa |
| ADR-001-ALT-1 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa descartada | Disparo síncrono | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT-2 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa descartada | Redis Streams/Cluster (overengineering) | TRANSCRICAO | [09:07] Diego |
| ADR-001-RES-1 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Restrição | Índices em status e created_at; leitura em lote | TRANSCRICAO | [09:08] Diego |
| ADR-001-RES-2 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Restrição | Falha no insert da outbox → rollback | TRANSCRICAO | [09:40] Bruno |
| ADR-001-RES-3 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Restrição | IDs UUID | TRANSCRICAO | [09:51] Larissa |
| ADR-001-CTX | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Stack sem fila/broker/cache | CODIGO | `package.json` |
| ADR-002 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Decisão | Worker em processo separado, polling 2s | TRANSCRICAO | [09:10] Larissa |
| ADR-002-RES-1 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Restrição | Entry-point src/worker.ts e npm run worker | TRANSCRICAO | [09:11] Larissa |
| ADR-002-RES-2 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Restrição | PrismaClient separado, mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| ADR-002-LIM | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Trade-off | Ordem só por order_id com worker único | TRANSCRICAO | [09:13] Larissa |
| ADR-002-ALT-1 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Alternativa descartada | Trigger no banco (sem LISTEN/NOTIFY) | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-3 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Alternativa adiada | Múltiplos workers | TRANSCRICAO | [09:13] Diego |
| ADR-002-CTX | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Contexto | Entry-point atual da API e shutdown | CODIGO | `src/server.ts` |
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Decisão | 5 retentativas, backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| ADR-003-INT | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Trade-off | Leitura '5 retentativas após o envio inicial' (≈15h) | TRANSCRICAO | [09:17] Diego |
| ADR-003-DLQ | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Decisão | Tabela webhook_dead_letter separada | TRANSCRICAO | [09:18] Diego |
| ADR-003-RPL | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Decisão | Replay POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| ADR-003-ALT-1 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Alternativa descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-2 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Alternativa descartada | 3 tentativas | TRANSCRICAO | [09:16] Bruno |
| ADR-003-ALT-3 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Alternativa descartada | Marcar failed na própria outbox | TRANSCRICAO | [09:17] Larissa |
| ADR-004 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | HMAC-SHA256 sobre o corpo, header X-Signature | TRANSCRICAO | [09:20] Sofia |
| ADR-004-SEC | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Secret por endpoint; config url+secret+customer_id+ativo | TRANSCRICAO | [09:21] Bruno |
| ADR-004-ROT | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Rotação com grace period de 24h | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-1 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Alternativa descartada | Secret global | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CTX | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Contexto | Único segredo atual é JWT_SECRET global | CODIGO | `src/config/env.ts` |
| ADR-005 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | At-least-once com X-Event-Id UUID | TRANSCRICAO | [09:26] Larissa |
| ADR-005-ALT-1 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-005-TO | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Trade-off | Responsabilidade de dedup transferida ao cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Decisão | Reuso máximo dos padrões existentes | TRANSCRICAO | [09:30] Larissa |
| ADR-006-MOD | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Restrição | Módulo com controller/service/repository/routes/schemas | CODIGO | `src/modules/orders/order.routes.ts` |
| ADR-006-ERR | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Restrição | Erros estendem AppError com código WEBHOOK_* | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-006-ERR2 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Decisão | Prefixo WEBHOOK_ para todo o módulo | TRANSCRICAO | [09:29] Larissa |
| ADR-006-MW | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Restrição | Error middleware já trata AppError, Zod e Prisma | CODIGO | `src/middlewares/error.middleware.ts` |
| ADR-006-LOG | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Restrição | Pino como logger único | CODIGO | `src/shared/logger/index.ts` |
| ADR-006-FN | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Decisão | publishWebhookEvent(tx, …) em vez de injetar repository | TRANSCRICAO | [09:41] Diego |
| ADR-006-ALT-2 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Alternativa descartada | Padrões/bibliotecas próprios | TRANSCRICAO | [09:29] Bruno |
| ADR-007 | `docs/adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md` | Decisão | Payload enxuto (campos definidos, sem items) | TRANSCRICAO | [09:43] Diego |
| ADR-007-SNAP | `docs/adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md` | Decisão | Snapshot renderizado na inserção | TRANSCRICAO | [09:52] Diego |
| ADR-007-LIM | `docs/adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md` | Requisito Não Funcional | Limite de 64KB, sem truncar | TRANSCRICAO | [09:23] Sofia |
| ADR-007-ALT-1 | `docs/adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md` | Alternativa descartada | Guardar só order_id e renderizar no envio | TRANSCRICAO | [09:51] Bruno |
| ADR-007-MAP | `docs/adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md` | Contexto | Campos de Order usados no payload | CODIGO | `prisma/schema.prisma` |
| FDD-CTX-01 | `docs/FDD.md` | Contexto | Projeto sem fila/HTTP client/métricas; Node ≥ 20 nativo | CODIGO | `package.json` |
| FDD-OT-02 | `docs/FDD.md` | Objetivo técnico | Latência < 10s (polling 2s, lote pequeno) | TRANSCRICAO | [09:09] Diego |
| FDD-OT-07 | `docs/FDD.md` | Objetivo técnico | Ordem por order_id com worker único | TRANSCRICAO | [09:12] Diego |
| FDD-ESC-01 | `docs/FDD.md` | Exclusão | Sem evento na criação do pedido (integração só em changeStatus) | TRANSCRICAO | [09:40] Bruno |
| FDD-DADOS-01 | `docs/FDD.md` | Modelo de dados | webhook_endpoints (url, secret, customer_id, active, events) | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-02 | `docs/FDD.md` | Modelo de dados | webhook_outbox com status PENDING/PROCESSING/DELIVERED/FAILED | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-03 | `docs/FDD.md` | Modelo de dados | webhook_deliveries para histórico (payload, resposta, tempo) | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-04 | `docs/FDD.md` | Modelo de dados | webhook_dead_letter (payload, motivo, timestamp, replayedBy) | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-05 | `docs/FDD.md` | Modelo de dados | Uma linha de outbox por evento × endpoint; eventId UUID por linha | TRANSCRICAO | [09:25] Diego |
| FDD-DADOS-06 | `docs/FDD.md` | Modelo de dados | PKs Char(36) UUID; relação com Customer | CODIGO | `prisma/schema.prisma` |
| FDD-FLUXO-01 | `docs/FDD.md` | Fluxo | publishWebhookEvent após orderStatusHistory.create, dentro da tx | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-02 | `docs/FDD.md` | Fluxo | Filtro de status na inserção; sem inscritos, nada é gravado | TRANSCRICAO | [09:34] Bruno |
| FDD-FLUXO-03 | `docs/FDD.md` | Fluxo | Worker: seleção PENDING por createdAt em lote | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-04 | `docs/FDD.md` | Fluxo | Bloqueio por (endpoint, order_id) para manter ordem (impl.) | TRANSCRICAO | [09:13] Larissa |
| FDD-FLUXO-05 | `docs/FDD.md` | Fluxo | Recuperação de PROCESSING na partida (impl., at-least-once) | TRANSCRICAO | [09:24] Diego |
| FDD-FLUXO-06 | `docs/FDD.md` | Fluxo | Shutdown SIGINT/SIGTERM como no server.ts | CODIGO | `src/server.ts` |
| FDD-FLUXO-07 | `docs/FDD.md` | Fluxo | Tabela de backoff e transição para DLQ após 5 retentativas | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-08 | `docs/FDD.md` | Fluxo | Replay: outbox volta a PENDING, mesmo eventId, replayedById | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| FDD-FLUXO-09 | `docs/FDD.md` | Fluxo | Rotação: duas assinaturas durante 24h (impl.) | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | POST /api/v1/webhooks (201, secret na resposta) | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | GET /api/v1/webhooks?customerId (paginado, sem secret) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | PATCH /api/v1/webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | `docs/FDD.md` | Contrato | DELETE /api/v1/webhooks/:id (204) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato | POST /api/v1/webhooks/:id/rotate-secret | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | GET /api/v1/webhooks/:id/deliveries (últimas 100) | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | POST /api/v1/admin/webhooks/dead-letter/:id/replay (ADMIN, 202) | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | Headers X-Event-Id, X-Signature, X-Timestamp, Content-Type | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-09 | `docs/FDD.md` | Contrato | Header X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| FDD-CONTRATO-10 | `docs/FDD.md` | Contrato | Payload order.status_changed | TRANSCRICAO | [09:43] Diego |
| FDD-CONTRATO-11 | `docs/FDD.md` | Contrato | Formato de erro { error: { code, message, details } } | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-CONTRATO-12 | `docs/FDD.md` | Contrato | Valores aceitos em events (sem PENDING) | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-CONTRATO-13 | `docs/FDD.md` | Contrato | Prefixo /api/v1 das rotas | CODIGO | `src/app.ts` |
| FDD-ERR-01 | `docs/FDD.md` | Erro | WEBHOOK_NOT_FOUND (404) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | `docs/FDD.md` | Erro | WEBHOOK_INVALID_URL (400, via Zod) | TRANSCRICAO | [09:23] Sofia; [09:28] Bruno |
| FDD-ERR-03 | `docs/FDD.md` | Erro | WEBHOOK_SECRET_REQUIRED (worker → DLQ) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-04 | `docs/FDD.md` | Erro | WEBHOOK_PAYLOAD_TOO_LARGE (> 64KB → DLQ) | TRANSCRICAO | [09:24] Larissa |
| FDD-ERR-05 | `docs/FDD.md` | Erro | WEBHOOK_DELIVERY_TIMEOUT (10s) | TRANSCRICAO | [09:42] Diego |
| FDD-ERR-06 | `docs/FDD.md` | Erro | WEBHOOK_MAX_ATTEMPTS_EXCEEDED | TRANSCRICAO | [09:15] Diego |
| FDD-ERR-07 | `docs/FDD.md` | Erro | WEBHOOK_DELIVERY_HTTP_ERROR / NETWORK_ERROR (falha → retry) | TRANSCRICAO | [09:15] Diego |
| FDD-ERR-08 | `docs/FDD.md` | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND / WEBHOOK_REPLAY_CONFLICT | TRANSCRICAO | [09:18] Diego |
| FDD-ERR-09 | `docs/FDD.md` | Erro | WEBHOOK_ENDPOINT_INACTIVE (endpoint desativado após enfileirar) | TRANSCRICAO | [09:21] Bruno |
| FDD-ERR-10 | `docs/FDD.md` | Erro | FORBIDDEN/UNAUTHORIZED existentes | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-RES-01 | `docs/FDD.md` | Resiliência | Timeout 10s | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | `docs/FDD.md` | Resiliência | Restart da API não afeta o worker | TRANSCRICAO | [09:11] Diego |
| FDD-RES-03 | `docs/FDD.md` | Resiliência | Sem rate limiting; observar | TRANSCRICAO | [09:39] Larissa |
| FDD-OBS-01 | `docs/FDD.md` | Observabilidade | Sem lib nova: métricas via logs/SQL, sem tracing distribuído | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | `docs/FDD.md` | Observabilidade | Log de auditoria do replay com adminUserId | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-03 | `docs/FDD.md` | Observabilidade | Redaction de secret no Pino | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-04 | `docs/FDD.md` | Observabilidade | Correlação via requestId do request logger | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-OBS-05 | `docs/FDD.md` | Observabilidade | Métrica de volume por cliente para decidir rate limiting | TRANSCRICAO | [09:39] Diego |
| FDD-DEP-01 | `docs/FDD.md` | Dependência | Node ≥ 20 (fetch, crypto nativos) | CODIGO | `package.json` |
| FDD-DEP-02 | `docs/FDD.md` | Dependência | MySQL 8.0 | CODIGO | `docker-compose.yml` |
| FDD-CA-01 | `docs/FDD.md` | Critério de aceite | CA-1..CA-3 atomicidade e filtro | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-04 | `docs/FDD.md` | Critério de aceite | CA-4 entrega < 10s | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-08 | `docs/FDD.md` | Critério de aceite | CA-8 agenda de retry e DLQ | TRANSCRICAO | [09:17] Larissa |
| FDD-CA-09 | `docs/FDD.md` | Critério de aceite | CA-9 replay ADMIN com mesmo eventId | TRANSCRICAO | [09:36] Larissa |
| FDD-CA-16 | `docs/FDD.md` | Critério de aceite | CA-16 testes Vitest + Supertest | CODIGO | `tests/orders.test.ts` |
| FDD-INT-01 | `docs/FDD.md` | Integração | changeStatus chama publishWebhookEvent(tx, order, from, to) | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | `docs/FDD.md` | Integração | Erros WEBHOOK_* estendem AppError/ConflictError | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração | errorMiddleware sem alteração | TRANSCRICAO | [09:29] Bruno |
| FDD-INT-04 | `docs/FDD.md` | Integração | Schemas Zod com validate() | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-05 | `docs/FDD.md` | Integração | authenticate + requireRole('ADMIN') | CODIGO | `src/modules/users/user.routes.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração | Montagem de /webhooks e /admin/webhooks | CODIGO | `src/routes/index.ts` |
| FDD-INT-07 | `docs/FDD.md` | Integração | Composição em buildControllers | CODIGO | `src/app.ts` |
| FDD-INT-08 | `docs/FDD.md` | Integração | Novo src/worker.ts (a criar) no molde de src/server.ts | TRANSCRICAO | [09:11] Larissa |
| FDD-INT-09 | `docs/FDD.md` | Integração | createPrismaClient() no worker | CODIGO | `src/config/database.ts` |
| FDD-INT-10 | `docs/FDD.md` | Integração | Reuso do logger + redactPaths | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-11 | `docs/FDD.md` | Integração | paginated() na listagem | CODIGO | `src/shared/http/response.ts` |
| FDD-INT-12 | `docs/FDD.md` | Integração | Novos models + migration | CODIGO | `prisma/schema.prisma` |
| FDD-INT-13 | `docs/FDD.md` | Integração | Script npm run worker | TRANSCRICAO | [09:11] Larissa |
| FDD-INT-14 | `docs/FDD.md` | Integração | Limpeza das tabelas novas e factory de webhook | CODIGO | `tests/setup.ts` |
| FDD-INT-15 | `docs/FDD.md` | Integração | Estrutura src/modules/webhooks + webhook.worker.ts | TRANSCRICAO | [09:28] Bruno |
| FDD-RSK-01 | `docs/FDD.md` | Risco | Transação de changeStatus mais pesada | TRANSCRICAO | [09:04] Bruno |
| FDD-RSK-02 | `docs/FDD.md` | Risco | Worker único como gargalo/ponto único de falha | TRANSCRICAO | [09:13] Diego |
| FDD-RSK-03 | `docs/FDD.md` | Risco | Vazamento de secret; revisão da Sofia | TRANSCRICAO | [09:46] Sofia |

## Resumo

| Métrica | Valor |
|---|---|
| Total de linhas | 209 |
| Fonte = TRANSCRICAO | 173 (82%) |
| Fonte = CODIGO | 36 (17%) |
