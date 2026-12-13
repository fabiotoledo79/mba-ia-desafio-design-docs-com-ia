# ADR-002: Worker em processo separado, com polling de 2 segundos

- **Status:** Aceito (*Accepted*)
- **Data:** reunião técnica de quinta-feira, 09:00 (decisão registrada às [09:10])
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma)
- **Consultados:** Bruno (Pedidos), Marcos (PM)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md)

## Contexto

Com a outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), alguém precisa ler os eventos pendentes e fazer as chamadas HTTP. Requisito de produto: para os clientes, menos de 10 segundos já conta como "tempo real" ([09:02] Marcos).

O MySQL não tem um mecanismo nativo de notificação para processos externos equivalente ao `LISTEN/NOTIFY` do Postgres. Triggers existem, mas só executam SQL ([09:09] Diego).

Hoje a aplicação tem um único entry-point, `src/server.ts`, que sobe a API Express e encerra o `PrismaClient` em `SIGINT`/`SIGTERM`.

## Fatores de decisão

- Latência < 10s ([09:02] Marcos)
- MySQL sem LISTEN/NOTIFY ([09:09] Diego)
- Worker sobreviver a restarts da API ([09:11] Diego)
- Ordem por pedido ([09:12] Diego)

## Decisão

1. **Polling em loop a cada 2 segundos.** A cada ciclo, buscar os eventos pendentes mais antigos (por `created_at`), em lote pequeno, processar e marcar o resultado ([09:09] Diego, [09:10] Larissa).
2. **Processo separado da API.** Se a API reinicia, o worker não pode cair junto ([09:11] Diego). Novo entry-point `src/worker.ts` (arquivo a criar) e script `npm run worker` ([09:11] Larissa). A lógica de processamento fica dentro do módulo, no novo arquivo `src/modules/webhooks/webhook.worker.ts` (ou `webhook.processor.ts`) ([09:28] Bruno).
3. **Mesmo banco e mesma stack, outra instância de `PrismaClient`.** `PrismaClient` é por processo: mesma `DATABASE_URL`, instância nova ([09:11] Bruno, [09:30] Bruno).
4. **Uma única instância do worker.** A ordem de entrega é garantida **apenas por `order_id`** e **apenas enquanto houver um único worker**. É uma limitação conhecida e documentada ([09:12] Diego, [09:13] Larissa).

## Alternativas consideradas

### A1. Trigger no banco para ser mais reativo
- **Prós:** menor latência teórica.
- **Contras:** trigger MySQL não notifica processo externo. Seria preciso improvisar, por exemplo escrevendo em arquivo ou chamando um endpoint ([09:09] Diego).
- **Por que foi descartada:** solução improvisada, e o polling de 2s já atende ao requisito de menos de 10s.

### A2. Worker rodando dentro do processo da API
- **Prós:** um deploy a menos.
- **Contras:** reinício ou deploy da API derruba o worker. Também disputa event loop e recursos com as requisições HTTP.
- **Por que foi descartada:** "o worker tem que rodar como processo separado, não dentro da mesma instância da API" ([09:11] Diego).

### A3. Múltiplos workers em paralelo
- **Prós:** mais vazão.
- **Contras:** perde a ordem por pedido. Para recuperá-la seria preciso particionar por `order_id` ou usar lock pessimista ([09:13] Diego).
- **Por que foi adiada:** "problema do futuro, não agora" ([09:13] Diego). Os clientes não pediram ordem global ([09:14] Marcos).

## Consequências

### Positivas
- Implementação simples, sem dependência nova, testável com o mesmo banco.
- O isolamento de processo protege a API de clientes lentos e o worker de deploys da API.
- A ordem por pedido sai de graça com um único worker.

### Negativas
- Latência adicional de até 2 segundos no pior caso, aceita explicitamente ([09:10] Larissa).
- Consultas periódicas ao banco mesmo sem eventos.
- Um único worker é ponto único de falha e teto de vazão. Escalar exige revisitar esta decisão.
- Novo processo para operar (deploy, monitoração, shutdown).

### Trade-off explícito
Trocamos reatividade e escala horizontal por simplicidade e ordem por pedido. Dois segundos cabem com folga no orçamento de 10s.

## Referências

- `src/server.ts`
- `src/config/database.ts`
- `TRANSCRICAO.md` [09:08]–[09:14], [09:28], [09:29]–[09:30]
