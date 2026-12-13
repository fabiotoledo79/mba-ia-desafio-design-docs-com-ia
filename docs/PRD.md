# PRD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Tipo** | PRD de feature (módulo `webhooks` do OMS) |
| **Product Manager** | Marcos |
| **Tech Lead** | Larissa |
| **Stakeholders** | Bruno (Pedidos), Diego (Plataforma), Sofia (Segurança). Clientes B2B: Atlas Comercial, MaxDistribuição, Nova Cargo |
| **Status** | Aprovado em reunião técnica (`TRANSCRICAO.md`) e pronto para implementação |
| **Documentos relacionados** | [RFC](RFC.md) (proposta técnica) · [FDD](FDD.md) (implementação) · [ADRs](adrs/) (decisões) · [Tracker](TRACKER.md) (rastreabilidade) |

---

## 1. Resumo e contexto da feature

O OMS passa a **avisar os clientes B2B, por webhook, toda vez que o status de um pedido deles muda**. O cliente cadastra uma URL HTTPS, escolhe quais status quer receber e passa a receber um POST assinado a cada mudança, em poucos segundos, sem precisar consultar a API.

Hoje o OMS não tem nenhum mecanismo de notificação externa. O pedido tem uma máquina de estados (`PENDING → PAID → PROCESSING → SHIPPED → DELIVERED`, com `CANCELLED` possível até `PROCESSING`, em `src/modules/orders/order.status.ts`), e a única forma de um cliente saber que algo mudou é consultar `GET /orders`.

## 2. Problema e motivação

- **Problema:** os clientes fazem polling em `GET /orders` de tempos em tempos para descobrir mudanças. A integração fica **lenta e cara** para eles ([09:00] Marcos).
- **Gatilho de negócio:** pedido formal de três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) na semana anterior à reunião ([09:00] Marcos).
- **Risco comercial:** a Atlas sinalizou que pode **migrar para um concorrente** se a feature não for entregue até o fim do trimestre, e pediu entrega até o fim de novembro ([09:00] Marcos, [09:45] Marcos).
- **Expectativa do cliente:** "tempo real" significa **menos de 10 segundos**. O importante é não depender de atualização manual ([09:02] Marcos).

## 3. Público-alvo e cenários de uso

### 3.1 Público-alvo

| Perfil | Relação com a feature |
|---|---|
| **Clientes B2B integradores** (Atlas, MaxDistribuição, Nova Cargo e futuros) | Recebem os webhooks no sistema deles. Validam assinatura e deduplicam eventos |
| **Usuários autenticados que representam o cliente** | Cadastram e gerenciam webhooks pela API do OMS com JWT do nosso sistema ([09:32] Marcos) |
| **Administradores (role `ADMIN`)** | Reprocessam eventos que falharam de vez ([09:36] Sofia) |
| **Time de produto (Marcos)** | Documenta a integração no portal do desenvolvedor ([09:26], [09:40] Marcos) |
| **Engenharia e segurança** | Operam o worker e revisam a segurança antes do deploy ([09:46] Sofia) |

### 3.2 Cenários de uso-chave

1. **Acompanhar entregas sem polling.** A Atlas cadastra um webhook só para `SHIPPED` e `DELIVERED` e passa a ser avisada em segundos quando um pedido é enviado ou entregue ([09:33] Marcos).
2. **Cliente em manutenção.** O endpoint da MaxDistribuição fica 2 horas fora do ar em manutenção planejada. Os eventos são reenviados automaticamente quando ele volta, sem perda ([09:16] Diego).
3. **Secret vazada.** O cliente percebe que vazou a secret num log, pede uma nova pela API e tem 24h para atualizar os sistemas dele sem perder notificações ([09:21] Sofia, [09:22] Diego).
4. **Evento recebido duas vezes.** O sistema do cliente recebe o mesmo evento duas vezes e descarta a duplicata pelo `X-Event-Id` ([09:25] Diego).
5. **Investigação de falhas.** O cliente consulta as últimas 100 entregas do webhook (sucesso/falha, payload, resposta, tempo) para entender por que um evento não chegou ([09:34] Marcos).
6. **Reprocessamento após falha prolongada.** Um evento esgota as tentativas e vai para a fila de falhas. Depois que o cliente corrige o endpoint, um administrador o reprocessa ([09:18] Diego).

## 4. Objetivos e métricas de sucesso

| # | Objetivo | Métrica | Meta | Fonte |
|---|---|---|---|---|
| OBJ-1 | Notificar mudanças em "tempo real" | Tempo entre a mudança de status e a primeira tentativa de entrega (p95) | **< 10 segundos** | [09:02] Marcos, [09:10] Larissa |
| OBJ-2 | Eliminar o polling dos clientes solicitantes | Clientes solicitantes com webhook ativo em produção | **3 de 3** (Atlas, MaxDistribuição, Nova Cargo). A Atlas até o fim de novembro | [09:00] Marcos, [09:45] Marcos |
| OBJ-3 | Não perder notificações | Eventos gerados que terminam como entregues ou na fila de falhas (DLQ) | **100%**, com 0 eventos perdidos | [09:06] Diego, [09:18] Diego |
| OBJ-4 | Não degradar a operação de pedidos | Mudanças de status bloqueadas ou atrasadas por cliente lento ou fora do ar | **0** | [09:04] Bruno |
| OBJ-5 | Cumprir o prazo comercial | Sprints até o deploy, incluindo a revisão de segurança | **3 sprints** | [09:46] Larissa, [09:47] Larissa |

## 5. Escopo

### 5.1 Incluso
- Cadastro, edição, remoção e listagem de webhooks por cliente, com escolha dos status de interesse.
- Envio automático de notificação a cada mudança de status de pedido, para os webhooks inscritos naquele status.
- Assinatura de cada notificação e rotação de secret pelo próprio cliente.
- Retentativas automáticas por até ~15h, fila de falhas (DLQ) e reprocessamento manual por administrador.
- Histórico das últimas 100 entregas por webhook.
- Documentação de integração no portal do desenvolvedor (responsabilidade de produto).

### 5.2 Fora de escopo

| Item | Situação | Fonte |
|---|---|---|
| **Notificação por e-mail** ao cliente quando o webhook falha repetidamente | **Adiado** para a próxima fase, depois de medir o impacto | [09:37] Marcos, [09:37] Larissa |
| **Dashboard/painel visual** para o cliente ver os webhooks | **Descartado** nesta feature. É projeto separado do time de frontend | [09:39] Marcos, [09:40] Larissa |
| **Rate limiting de envio** por cliente | **Adiado.** "Observar e decidir depois" | [09:38] Diego, [09:39] Larissa |
| **Webhooks de entrada** (clientes enviando eventos para o OMS) | **Descartado.** Só saída | [09:02] Marcos |
| **Arquivamento** de eventos já entregues (~30 dias) | **Fora do escopo** desta feature | [09:08] Diego |
| **Garantia de ordem global** e múltiplos workers em paralelo | **Adiado.** Ordem só por pedido | [09:13] Diego, [09:14] Marcos |
| **Entrega exactly-once** | **Descartado** em favor de at-least-once | [09:25] Diego |
| Itens do pedido no conteúdo da notificação | **Descartado.** Detalhes via `GET /orders/:id` | [09:43] Diego |

## 6. Requisitos funcionais

| ID | Requisito | Prioridade | Fonte |
|---|---|---|---|
| PRD-FR-01 | O cliente **cadastra um webhook** informando a URL e a lista de status que quer receber. O `customer_id` é informado explicitamente (body ou path), não vem do JWT | Must | [09:31] Marcos, [09:32] Larissa |
| PRD-FR-02 | A **secret do webhook é gerada pela plataforma** e devolvida ao cliente na criação | Must | [09:31] Marcos |
| PRD-FR-03 | O cliente **edita** um webhook (URL, status de interesse, ativo/inativo) | Must | [09:33] Bruno |
| PRD-FR-04 | O cliente **remove** um webhook | Must | [09:33] Bruno |
| PRD-FR-05 | O cliente **lista os webhooks** de um customer | Must | [09:33] Bruno |
| PRD-FR-06 | Cada webhook define **quais status** quer ouvir (ex.: só `SHIPPED` e `DELIVERED`). Mudanças para outros status não geram notificação para ele | Must | [09:33] Marcos, [09:34] Bruno |
| PRD-FR-07 | Toda **mudança de status de pedido gera notificação** para cada webhook ativo do cliente do pedido inscrito no novo status | Must | [09:00] Marcos, [09:40] Bruno |
| PRD-FR-08 | A notificação traz **identificação do evento e do pedido**: id do evento, tipo `order.status_changed`, data/hora, id e número do pedido, status anterior e novo, cliente e valor total. **Sem itens** | Must | [09:43] Diego |
| PRD-FR-09 | Toda notificação é **assinada** (HMAC-SHA256) para o cliente verificar origem e integridade | Must | [09:19] Sofia, [09:20] Sofia |
| PRD-FR-10 | O cliente **rotaciona a secret** pela API. A secret anterior continua válida por **24 horas** | Must | [09:21] Sofia |
| PRD-FR-11 | Cada notificação leva um **identificador único de evento** (`X-Event-Id`) para o cliente deduplicar, e o **identificador do webhook** (`X-Webhook-Id`) para quem tem vários cadastros | Must | [09:25] Diego, [09:44] Sofia |
| PRD-FR-12 | Notificações que falham são **reenviadas automaticamente**: até 5 retentativas em 1min, 5min, 30min, 2h e 12h | Must | [09:17] Diego, [09:17] Larissa |
| PRD-FR-13 | Esgotadas as tentativas, o evento vai para uma **fila de falhas (DLQ)** com payload, motivo e data | Must | [09:18] Diego |
| PRD-FR-14 | Um **administrador reprocessa** manualmente um evento da DLQ. Apenas role `ADMIN`, com registro de quem fez | Must | [09:18] Diego, [09:36] Sofia |
| PRD-FR-15 | O cliente consulta o **histórico das últimas 100 entregas** de um webhook: sucesso/falha, payload, resposta e tempo de resposta | Must | [09:34] Marcos |
| PRD-FR-16 | Cadastro com URL **não HTTPS é recusado** com erro de validação | Must | [09:23] Sofia |

Contratos, payloads e códigos de erro: [FDD §6–7](FDD.md#6-contratos-públicos).

## 7. Requisitos não funcionais

| ID | Categoria | Requisito | Fonte |
|---|---|---|---|
| PRD-NFR-01 | Performance | Notificação disparada em menos de 10s após a mudança de status. O worker verifica novos eventos a cada 2s | [09:02] Marcos, [09:09] Diego |
| PRD-NFR-02 | Performance | Timeout de 10s por chamada ao cliente. Sem resposta nesse tempo, conta como falha | [09:42] Diego |
| PRD-NFR-03 | Confiabilidade | Mudança de status e registro do evento são atômicos: não existe status alterado sem evento, nem evento sem status alterado | [09:06] Diego, [09:40] Bruno |
| PRD-NFR-04 | Confiabilidade | Entrega **at-least-once**. O cliente pode receber duplicatas | [09:24] Diego |
| PRD-NFR-05 | Confiabilidade | Ordem garantida **por pedido**, enquanto houver um único worker. Sem ordem global | [09:12] Diego, [09:13] Larissa |
| PRD-NFR-06 | Disponibilidade | Lentidão ou indisponibilidade de um cliente não afeta a mudança de status de nenhum pedido | [09:04] Bruno |
| PRD-NFR-07 | Disponibilidade | O envio roda em processo separado da API. Restart da API não interrompe entregas | [09:11] Diego |
| PRD-NFR-08 | Segurança | Secret **única por endpoint**, nunca global | [09:21] Sofia |
| PRD-NFR-09 | Segurança | Só URLs **HTTPS** | [09:23] Sofia |
| PRD-NFR-10 | Segurança | Replay de DLQ restrito a `ADMIN`, com auditoria. CRUD de configuração aberto a qualquer usuário autenticado por ora | [09:36] Sofia, [09:37] Sofia |
| PRD-NFR-11 | Segurança | Revisão de segurança (HMAC e geração de secret) de **pelo menos 2 dias úteis** antes do deploy | [09:46] Sofia |
| PRD-NFR-12 | Limites | Payload de até **64KB**. Acima disso, o evento não é enviado e é tratado como erro | [09:23] Sofia, [09:24] Larissa |
| PRD-NFR-13 | Compatibilidade / custo | **Nenhuma infraestrutura nova** (mesmo MySQL) e nenhuma biblioteca nova. Segue os padrões do projeto | [09:07] Diego, [09:29] Bruno, [09:30] Larissa |
| PRD-NFR-14 | Observabilidade | Logs estruturados com o logger existente (Pino). Replays auditáveis | [09:29] Bruno, [09:36] Sofia |

## 8. Decisões e trade-offs principais

| Decisão | Trade-off aceito | ADR |
|---|---|---|
| Outbox no MySQL em vez de envio síncrono ou Redis | Tabela a mais e latência de polling, em troca de consistência sem infra nova | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Worker separado com polling de 2s | Até 2s a mais de latência e worker único, em troca de simplicidade e ordem por pedido | [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) |
| 5 retentativas (~15h) e DLQ manual | Reprocessamento manual em vez de retry infinito | [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| HMAC-SHA256 com secret por endpoint e rotação de 24h | Gestão de várias secrets em troca de isolamento por cliente | [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) |
| At-least-once com `X-Event-Id` | O cliente precisa deduplicar | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Reuso dos padrões do projeto | Sem ferramentas especializadas (métricas e tracing dedicados) | [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) |
| Payload enxuto como snapshot | O cliente faz uma chamada extra se precisar dos itens | [ADR-007](adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md) |

## 9. Dependências

| Tipo | Dependência | Fonte |
|---|---|---|
| Técnica | Banco MySQL e Prisma já existentes (mesma `DATABASE_URL`) | [09:11] Diego, [09:30] Bruno |
| Técnica | Fluxo de mudança de status em `src/modules/orders/order.service.ts` (`changeStatus`) | [09:40] Bruno |
| Técnica | Autenticação JWT e `requireRole` existentes (`src/middlewares/auth.middleware.ts`) | [09:36] Larissa |
| Operacional | Novo processo de worker (`npm run worker`) em produção | [09:11] Larissa |
| Organizacional | Revisão de segurança da Sofia, com 2 dias úteis reservados antes do deploy | [09:46] Sofia |
| Organizacional | Portal do desenvolvedor atualizado por Marcos (verificação HMAC, deduplicação, integração) | [09:26] Marcos, [09:40] Marcos |
| Externa | Clientes expõem endpoint HTTPS, validam a assinatura e deduplicam por `X-Event-Id` | [09:23] Sofia, [09:25] Diego |
| Externa | Confirmação de prazo com a Atlas | [09:47] Marcos |

## 10. Riscos e mitigação

| # | Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|---|
| R-1 | **Perder a Atlas** por atraso na entrega | Média | Alto | Escopo enxuto (sem e-mail, painel nem rate limiting), estimativa de 3 sprints validada e prazo confirmado com o cliente ([09:46]–[09:47]) |
| R-2 | **Cliente processa evento duplicado** e gera efeito colateral no sistema dele | Alta | Médio | `X-Event-Id` estável e documentação destacada no portal ([09:25] Diego, [09:26] Marcos) |
| R-3 | **Vazamento de secret** de um cliente | Média | Alto | Secret por endpoint e rotação com 24h de convivência. Já houve caso real ([09:21] Sofia, [09:22] Diego) |
| R-4 | **Cliente fora do ar por mais de ~15h** e eventos indo para a DLQ | Baixa | Médio | DLQ persistida e replay manual por ADMIN ([09:18] Diego). Aviso por e-mail fica para a próxima fase |
| R-5 | **Rajada de eventos** sobrecarrega o endpoint de um cliente | Média | Médio | Monitorar volume por cliente e decidir rate limiting com dados ([09:39] Diego) |
| R-6 | **Crescimento da tabela de eventos** degrada o envio | Média | Médio | Índices e leitura em lotes pequenos. Arquivamento fica para depois ([09:08] Diego) |
| R-7 | **Volume futuro exige mais workers** e perde a ordem por pedido | Baixa | Médio | Limitação documentada. Particionamento por pedido ou lock quando for preciso ([09:13] Diego) |

## 11. Critérios de aceitação

- [ ] Um cliente cadastra um webhook HTTPS para `SHIPPED` e `DELIVERED` e recebe a secret na resposta.
- [ ] Cadastro com URL `http://` é recusado com erro de validação.
- [ ] Mudar um pedido desse cliente para `SHIPPED` gera uma notificação recebida em menos de 10s. Mudar para `PAID` não gera.
- [ ] A notificação traz o payload do PRD-FR-08, sem itens, e os headers `X-Event-Id`, `X-Webhook-Id`, `X-Timestamp` e `X-Signature`, e a assinatura confere com a secret.
- [ ] Depois da rotação, a secret antiga continua validando as notificações por 24h e deixa de validar em seguida.
- [ ] Com o endpoint do cliente fora do ar, o evento é reenviado em 1min, 5min, 30min, 2h e 12h e, depois disso, aparece na DLQ.
- [ ] Um `ADMIN` reprocessa um evento da DLQ e o cliente o recebe com o mesmo `X-Event-Id`. Um `OPERATOR` é impedido.
- [ ] O histórico de entregas mostra no máximo as 100 últimas tentativas, com resultado, payload, resposta e tempo.
- [ ] A mudança de status de um pedido não é afetada por um cliente lento ou fora do ar.
- [ ] Revisão de segurança da Sofia concluída antes do deploy.

## 12. Estratégia de testes e validação

| Camada | O que validar | Como |
|---|---|---|
| Integração da API | CRUD, rotação, histórico, replay (incluindo 403 para não-admin), validação HTTPS | Vitest + Supertest, no padrão de `tests/orders.test.ts` |
| Atomicidade | Rollback da mudança de status leva o evento junto. Falha ao gravar o evento impede a mudança | Teste de integração contra o MySQL de teste |
| Worker | Entrega, timeout de 10s, agenda de retry, DLQ, ordem por pedido, recuperação após crash | Testes com endpoint HTTP local simulando 200, 500, lentidão e indisponibilidade |
| Segurança | Assinatura HMAC confere. Secret não aparece em listagens nem em logs | Testes automatizados + **revisão manual da Sofia** (≥ 2 dias úteis) |
| Ponta a ponta | Fluxo completo da mudança de status até o recebimento pelo cliente | Meio sprint reservado para integração no `order.service` e testes ponta a ponta ([09:46] Larissa) |
| Validação com clientes | Atlas, MaxDistribuição e Nova Cargo recebendo eventos reais | Acompanhamento de OBJ-1 a OBJ-3 após o go-live |
