# RFC-001: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Autora** | Larissa (Tech Lead) |
| **Status** | Em revisão |
| **Data** | Reunião técnica de quinta-feira, 09:00. Documento aberto ao fim da call ([09:50] Larissa) |
| **Revisores** | Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. Segurança), Marcos (PM) |
| **Documentos relacionados** | [PRD](PRD.md) · [FDD](FDD.md) · [ADRs](adrs/) · [Tracker](TRACKER.md) |

> Este RFC registra a proposta fechada na reunião técnica (`TRANSCRICAO.md`) e a abre para revisão antes do início da implementação ([09:50] Larissa). Ele fica no nível da arquitetura. Contratos, esquema de tabelas, códigos de erro e fluxos passo a passo estão no [FDD](FDD.md).

---

## 1. Resumo executivo (TL;DR)

Propomos notificar clientes B2B via **webhooks HTTP de saída** sempre que o status de um pedido mudar. A mudança de status passa a gravar, **na mesma transação**, um evento numa tabela **outbox no MySQL**. Um **worker em processo separado** lê essa tabela por **polling a cada 2s**, entrega o evento assinado com **HMAC-SHA256** (secret por endpoint), faz **retry com backoff exponencial** (1m/5m/30m/2h/12h) e manda o que esgotar as tentativas para uma **DLQ** reprocessável por administradores. A garantia é **at-least-once**, e o cliente deduplica pelo `X-Event-Id`. Não entra infraestrutura nova: o módulo segue os padrões já existentes do OMS.

## 2. Contexto e problema

- Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser notificados quando o status dos seus pedidos muda. Hoje eles fazem polling em `GET /orders`, o que deixa a integração lenta e cara. A Atlas sinalizou que pode migrar para um concorrente se não houver entrega até o fim do trimestre ([09:00] Marcos).
- Para esses clientes, qualquer coisa abaixo de **10 segundos** já é "tempo real" ([09:02] Marcos).
- O fluxo é apenas **de saída**: a plataforma notifica, os clientes não enviam webhooks para nós ([09:02] Marcos, [09:03] Sofia).
- O OMS (Node.js + TypeScript + Express + Prisma/MySQL) não tem hoje nenhum mecanismo de eventos, fila ou notificação externa. A mudança de status vive em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de uma transação que já atualiza `orders`, grava `order_status_history` e ajusta estoque ([09:04] Bruno).

**Problema técnico central:** como emitir notificações confiáveis para sistemas externos, que podem estar lentos ou fora do ar, sem degradar nem tornar inconsistente a transação de mudança de status.

## 3. Proposta técnica

### 3.1 Visão geral

```mermaid
flowchart LR
    API["API (src/server.ts)<br/>PATCH /orders/:id/status"] -->|"mesma transação:<br/>orders + history + estoque + outbox"| DB[("MySQL<br/>webhook_outbox")]
    W["Worker (novo src/worker.ts)<br/>polling 2s, single instance"] -->|lê pendentes| DB
    W -->|"POST JSON assinado<br/>HMAC-SHA256, timeout 10s"| C["Endpoint HTTPS<br/>do cliente"]
    W -->|"5 retentativas esgotadas"| DLQ[("webhook_dead_letter")]
    ADM["Admin (role ADMIN)"] -->|replay| DLQ
    DLQ -->|recoloca como pendente| DB
```

### 3.2 Componentes da proposta

1. **Gravação do evento (produtor).** `changeStatus` chama uma função de publicação que recebe o client da transação corrente e grava o evento na outbox. Só são gravados eventos para webhooks ativos do cliente do pedido que se inscreveram naquele status. Se ninguém se inscreveu, nada é gravado. Falha ao gravar faz rollback da mudança de status → [ADR-001](adrs/ADR-001-outbox-no-mysql.md).
2. **Conteúdo do evento.** JSON enxuto (identificadores, transição de status, total), sem itens, renderizado como snapshot no momento da transação e limitado a 64KB → [ADR-007](adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md).
3. **Entrega (consumidor).** Processo Node separado (`npm run worker`), mesmo banco e stack, que faz polling de 2s e processa em ordem de criação. Com instância única, a ordem é garantida por pedido → [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md).
4. **Falhas.** Timeout de 10s por chamada, backoff exponencial de 5 retentativas e, depois, DLQ em tabela própria. O replay manual é restrito a `ADMIN` e auditado → [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md).
5. **Segurança.** Somente URLs `https`. Assinatura HMAC-SHA256 do corpo com secret gerada pela plataforma, única por endpoint e rotacionável com 24h de convivência → [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md).
6. **Semântica de entrega.** At-least-once, com `X-Event-Id` estável entre tentativas e replays para o cliente deduplicar → [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md).
7. **Superfície de API.** CRUD de configuração de webhooks, rotação de secret e histórico de entregas, acessíveis a qualquer usuário autenticado (o `customer_id` vem no body ou no path, nunca do JWT), e o replay de DLQ para administradores ([09:31]–[09:37]). Os contratos estão no [FDD §6](FDD.md#6-contratos-públicos).
8. **Padrões de código.** Novo módulo `src/modules/webhooks` no mesmo molde dos demais: `AppError` com códigos `WEBHOOK_*`, Pino, middleware de erro central, Zod e `requireRole` → [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md).

### 3.3 Garantias e limites da proposta

| Propriedade | Garantia proposta |
|---|---|
| Consistência status ↔ evento | Atômica (mesma transação SQL) |
| Latência | Até ~2s de espera de polling + tempo de envio, dentro da meta de 10s |
| Entrega | At-least-once. Duplicatas são possíveis |
| Ordem | Por `order_id`, enquanto houver um único worker. Sem ordem global |
| Janela de retry | ~15h (1m+5m+30m+2h+12h) e depois DLQ |

## 4. Alternativas consideradas

| # | Alternativa | Trade-off que motivou o descarte | Fonte |
|---|---|---|---|
| ALT-1 | **Disparo HTTP síncrono dentro de `changeStatus`** | Prende a transação de pedidos à latência e à disponibilidade do cliente. Um cliente lento trava mudanças de status de outros pedidos, e um cliente fora do ar obrigaria a reverter o status ou perder o evento. | [09:04] Bruno, [09:06] Diego |
| ALT-2 | **Redis Streams / fila dedicada** | Mais reativo, mas exige subir e operar infraestrutura nova (Redis Cluster) para um time pequeno. Overengineering quando o MySQL existente resolve. | [09:07] Larissa, [09:07] Diego |
| ALT-3 | **Trigger no MySQL para acordar o worker** | O MySQL não tem `LISTEN/NOTIFY`. A trigger só executa SQL e não notifica processo externo, então seria preciso improvisar (arquivo, endpoint). O polling de 2s já atende à meta de menos de 10s. | [09:09] Bruno, [09:09] Diego |
| ALT-4 | **Worker dentro do processo da API** | Um processo a menos, mas o restart da API derruba o worker. | [09:11] Diego |
| ALT-5 | **Retry indefinido / apenas 3 tentativas** | Indefinido deixa evento pendurado para sempre. Com 3 tentativas, tudo acaba em ~30 min e não cobre indisponibilidades de horas já observadas. | [09:15] Diego, [09:16] Bruno, [09:16] Diego |
| ALT-6 | **Secret global da plataforma** | Gestão mais simples, mas "se vaza uma, vaza tudo". | [09:21] Sofia |
| ALT-7 | **Garantia exactly-once** | Exigiria coordenação dos dois lados e é muito mais complexa. At-least-once com `event_id` resolve a grande maioria dos casos. | [09:25] Diego |
| ALT-8 | **Renderizar o payload no envio (guardar só `order_id`)** | Evento reenviado horas depois refletiria o estado atual do pedido, e não a transição que ele anuncia. | [09:52] Larissa |

## 5. Questões em aberto

| # | Questão | Situação na reunião | Fonte |
|---|---|---|---|
| Q-1 | **Rate limiting de saída por cliente.** Se 50 pedidos de um cliente mudam de status em um minuto, enviamos 50 chamadas? | Fora do escopo. "Observar e decidir depois", com implementação apenas se virar problema. | [09:38]–[09:39] Diego, [09:39] Larissa |
| Q-2 | **Escalar para múltiplos workers.** Como manter a ordem por pedido? | Adiado. Opções levantadas: particionar por `order_id` ou lock pessimista. "Problema do futuro". | [09:13] Diego |
| Q-3 | **Notificar o cliente (e-mail) quando o webhook dele falha repetidamente** | Adiado para uma próxima fase, depois de medir o impacto. | [09:37] Marcos, [09:37] Larissa |
| Q-4 | **Endurecer a autorização do CRUD de webhooks** (hoje qualquer role autenticada) | "Por enquanto sim. Mais pra frente a gente pode endurecer." | [09:36] Marcos, [09:37] Sofia |
| Q-5 | **Arquivamento de eventos entregues da outbox** (~30 dias) | Citado como necessário, mas fora do escopo desta feature. Prazo exato não fechado ("30 dias ou assim"). | [09:08] Diego |

## 6. Impacto e riscos

**Impacto no sistema existente**
- **Pedidos:** `changeStatus` ganha uma escrita a mais dentro da transação. Uma falha nessa escrita passa a impedir a mudança de status, o que é intencional ([09:40] Bruno).
- **Banco:** novas tabelas (configuração, outbox, histórico de entregas, DLQ) no MySQL existente. A outbox cresce até existir arquivamento (Q-5).
- **Operação:** um segundo processo (`npm run worker`) para fazer deploy e monitorar.
- **Clientes:** precisam expor endpoint HTTPS, validar HMAC e deduplicar por `X-Event-Id`. Marcos documenta isso no portal do desenvolvedor ([09:26], [09:40] Marcos).
- **Cronograma:** ~3 sprints, incluindo pelo menos 2 dias úteis de revisão de segurança da Sofia antes do deploy. A Atlas espera a entrega até o fim de novembro ([09:45]–[09:47]).

**Principais riscos**

| Risco | Mitigação proposta |
|---|---|
| Cliente lento ou fora do ar degradar a API | Envio fora da transação, em processo separado, com timeout de 10s ([ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)) |
| Entregas duplicadas confundirem o cliente | `X-Event-Id` estável e documentação no portal ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) |
| Vazamento de secret de um cliente | Secret por endpoint e rotação com grace period de 24h ([ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)) |
| Worker único virar gargalo ou ponto único de falha | Limitação aceita e documentada. Escala tratada em Q-2 |
| Crescimento contínuo da outbox degradar o polling | Índices em `status` e `created_at` e leitura em lotes pequenos ([09:08] Diego). Arquivamento em Q-5 |
| Prazo apertado com o cliente âncora (Atlas) | Escopo enxuto, sem e-mail, painel nem rate limiting ([09:48] Larissa) |

## 7. Decisões relacionadas

| ADR | Decisão |
|---|---|
| [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL, atômico com a mudança de status |
| [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) | Worker em processo separado, polling de 2s, instância única |
| [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial (5 retentativas) e DLQ em tabela separada |
| [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256, secret por endpoint, rotação com grace period de 24h |
| [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | Garantia at-least-once com `X-Event-Id` |
| [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) | Reuso dos padrões existentes do projeto |
| [ADR-007](adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md) | Payload enxuto renderizado como snapshot na inserção |
