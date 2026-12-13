# Da Reunião ao Documento: Design Docs do Sistema de Webhooks

Entrega do desafio do módulo **Design Docs com IA** do MBA em Engenharia de Software com IA. O enunciado original está no histórico do repositório base ([fabiotoledo79/mba-ia-desafio-design-docs-com-ia](https://github.com/fabiotoledo79/mba-ia-desafio-design-docs-com-ia), commit `e7f6311`).

## Sobre o desafio

Uma empresa que opera um Order Management System (Node.js + TypeScript + Express + Prisma/MySQL) decidiu, numa reunião de ~55 minutos, construir um **Sistema de Webhooks de Notificação de Pedidos**: avisar clientes B2B quando o status dos pedidos deles muda. Da reunião só sobrou a transcrição (`TRANSCRICAO.md`). A tarefa era transformar essa conversa, junto com o código existente, num pacote de design docs (PRD, RFC, FDD, ADRs e um tracker de rastreabilidade) que permitisse ao time começar a implementar.

O desafio tem duas partes. A primeira é **filtrar** a reunião: separar o que foi decidido do que foi descartado, adiado ou só mencionado. A segunda é **amarrar cada afirmação a uma origem**, seja um timestamp da transcrição ou um arquivo real do código, sem deixar a IA inventar requisitos. O código da aplicação (`src/`, `prisma/`, `tests/`) não foi alterado. A entrega é só documentação.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| **Claude Code (Claude Opus)** no terminal, dentro do repositório | Ferramenta principal: leu o código e a transcrição, extraiu decisões e requisitos, gerou e revisou todos os documentos e rodou os scripts de validação |
| **Scripts Python gerados pela IA** | Geraram a tabela do tracker a partir de uma lista única de itens e validaram que todo `[hh:mm] Nome` citado existe na transcrição e que todo caminho de arquivo citado existe no repositório |

## Workflow adotado

1. **Contextualização.** A IA leu a transcrição inteira e os arquivos centrais do código: `prisma/schema.prisma`, `order.service.ts`, `order.status.ts`, `shared/errors/*`, `middlewares/*`, `app.ts`, `server.ts`, `routes/index.ts`, `config/*`, `logger` e `tests/*`.
2. **Filtragem dirigida da reunião.** Um prompt específico classificou cada fala em *decisão fechada / requisito / restrição / descartado / adiado / ponto em aberto*, sempre com timestamp e falante (prompt 1 abaixo).
3. **ADRs primeiro** (ADR-001 a ADR-007). As seis decisões principais da reunião e mais uma secundária (payload snapshot), já que esta foi explicitamente "decidida" no fim da call.
4. **RFC.** Proposta consolidada em nível de arquitetura, com 8 alternativas descartadas e 5 questões em aberto, linkando os ADRs.
5. **FDD.** Modelo de dados, fluxos (outbox → worker → retry → DLQ → replay), 7 endpoints com exemplos, matriz de erros `WEBHOOK_*`, observabilidade e a seção de integração com 15 arquivos reais do código.
6. **PRD** por último entre os grandes documentos, como consolidação de produto.
7. **Tracker** gerado por script a partir de uma lista de itens, seguido de **validação automática** de timestamps e caminhos (prompt 3).
8. **Revisão final** contra o checklist de critérios de aceite do enunciado.

A interação com a IA foi em ciclos: gerar → revisar criticamente contra a transcrição e o código → corrigir pontualmente → validar com script.

## Prompts customizados

**Prompt 1: filtragem da transcrição** (com estrutura fixa de saída, em vez de pedir "gere um PRD"):

```text
Você é um analista técnico. Leia TRANSCRICAO.md inteira e classifique CADA afirmação
relevante em exatamente uma categoria:
  DECISAO_FECHADA | REQUISITO_FUNCIONAL | REQUISITO_NAO_FUNCIONAL | RESTRICAO |
  DESCARTADO | ADIADO | PONTO_EM_ABERTO | DETALHE_SECUNDARIO
Para cada item retorne: categoria, resumo em 1 linha, timestamp e falante no formato
"[hh:mm] Nome" e, se houver, a alternativa rejeitada e o motivo do descarte.
Regras:
- Só registre o que foi dito. Se uma ideia foi levantada e depois rejeitada, ela é
  DESCARTADO, nunca requisito.
- Diferencie "descartado" (não vamos fazer) de "adiado" (próxima fase/observar).
- Aponte ambiguidades numéricas (ex.: contagem de tentativas vs. soma dos intervalos).
- Para cada decisão, cite o(s) arquivo(s) de src/ que ela afeta, só se o arquivo existir.
```

**Prompt 2: seção "Integração com o sistema existente" do FDD:**

```text
Com base no código real do repositório (não invente arquivos), escreva a seção
"Integração com o sistema existente" do FDD. Para cada arquivo:
- caminho exato (verifique que existe);
- o que existe hoje nele (função/classe/padrão concreto);
- o que muda ou é reutilizado pelo módulo de webhooks, e o que NÃO muda;
- a fala da transcrição que justifica a integração ([hh:mm] Nome).
Obrigatório cobrir: OrderService.changeStatus (ponto exato da chamada dentro do
$transaction), AppError/http-errors (por que NotFoundError não serve para
WEBHOOK_NOT_FOUND), error.middleware, validate + Zod, auth.middleware/requireRole,
routes/index.ts, app.ts, server.ts como molde do worker, config/database.ts e logger.
Arquivos novos (src/worker.ts, src/modules/webhooks/*) devem ser marcados como "a criar".
```

**Prompt 3: auditoria anti-alucinação:**

```text
Escreva um script Python que:
1) extraia de TRANSCRICAO.md todos os pares (hh:mm, falante) válidos;
2) varra docs/**/*.md e README.md e liste toda citação [hh:mm] Nome que não exista
   na transcrição;
3) liste todo caminho src/|prisma/|tests/ citado que não exista no repositório.
Depois, para cada linha do TRACKER, confira se a fala citada realmente sustenta o
conteúdo resumido. Reporte divergências; não corrija sem me mostrar.
```

## Iterações e ajustes

Foram **5 ajustes principais**, distribuídos em 4 ciclos de geração, revisão e validação:

1. **Ambiguidade no número de tentativas.** A primeira versão tratou "5 tentativas" como 5 envios no total. Conferindo a conta, isso dá só 4 intervalos (1m+5m+30m+2h ≈ 2h36), o que contradiz a fala "total de quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego). Corrigi para **envio inicial + 5 retentativas** (soma de 14h36) e registrei a interpretação explicitamente no ADR-003 e na tabela do FDD §5.3.
2. **Ordem por pedido x retry.** O primeiro rascunho do ADR-003 dizia que eventos em retry poderiam ser ultrapassados por eventos posteriores do mesmo pedido. Isso contradizia a decisão "ordering por `order_id` enquanto for single-worker" ([09:13] Larissa). Ajustei o FDD com um bloqueio por `(endpoint, order_id)` e corrigi a consequência no ADR-003.
3. **Conteúdo sem origem.** A IA incluiu no FDD um risco de SSRF que não aparece na reunião nem no código. Como o tracker não tinha uma `Localização` para ele, removi. Pelo mesmo motivo, a alternativa "at-most-once" do ADR-005 foi marcada como *plausível, não discutida*, e toda escolha de implementação do FDD ganhou a marca **(impl.)** com a decisão de origem.
4. **Arquivos inexistentes.** O script de validação apontou `src/worker.ts` e `src/modules/webhooks/*` como caminhos inexistentes. São arquivos propostos na própria reunião, então passaram a ser sinalizados como **"a criar"** nos documentos, para que nenhuma referência sugira um arquivo que hoje exista.
5. **Detalhe técnico que só aparece no código.** O esboço da matriz de erros previa `WEBHOOK_INVALID_URL` como código de topo da resposta. Lendo `validate.middleware.ts`, todo erro Zod vira `VALIDATION_ERROR`, e a reunião decidiu não mexer no middleware ([09:29] Bruno). O FDD passou a documentar o código dentro de `details[].message`. Também ficou explicado por que `NotFoundError` não serve para `WEBHOOK_NOT_FOUND`: o código `NOT_FOUND` é fixo.

## Como navegar a entrega

Ordem sugerida de leitura:

| # | Arquivo | O que responde |
|---|---|---|
| 1 | [`docs/PRD.md`](docs/PRD.md) | Por que e o quê: problema, público, métricas, escopo e fora de escopo |
| 2 | [`docs/RFC.md`](docs/RFC.md) | Como pretendemos resolver e o que ficou em aberto |
| 3 | [`docs/adrs/`](docs/adrs/) | Por que cada decisão foi tomada exatamente assim |
| | [ADR-001](docs/adrs/ADR-001-outbox-no-mysql.md) | Outbox no MySQL |
| | [ADR-002](docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md) | Worker separado com polling de 2s |
| | [ADR-003](docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) | Retry com backoff e DLQ |
| | [ADR-004](docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint |
| | [ADR-005](docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | At-least-once com `X-Event-Id` |
| | [ADR-006](docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) | Reuso dos padrões do projeto |
| | [ADR-007](docs/adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md) | Payload enxuto como snapshot |
| 4 | [`docs/FDD.md`](docs/FDD.md) | Como construir: dados, fluxos, contratos, erros, observabilidade e integração |
| 5 | [`docs/TRACKER.md`](docs/TRACKER.md) | De onde veio cada item (transcrição ou código) |
| — | [`TRANSCRICAO.md`](TRANSCRICAO.md) | Fonte primária, inalterada |
