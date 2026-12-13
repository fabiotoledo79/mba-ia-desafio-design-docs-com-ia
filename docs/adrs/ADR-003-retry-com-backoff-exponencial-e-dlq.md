# ADR-003: Retry com backoff exponencial (5 tentativas) e DLQ em tabela separada

- **Status:** Aceito (*Accepted*)
- **Data:** reunião técnica de quinta-feira, 09:00 (decisões registradas às [09:17] e [09:19])
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma)
- **Consultados:** Bruno (Pedidos), Marcos (PM), Sofia (Segurança)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)

## Contexto

O endpoint do cliente pode estar fora do ar, lento ou respondendo com erro. Já houve cliente com duas horas de indisponibilidade em manutenção planejada ([09:16] Diego). Precisamos de uma política que:

- cubra janelas de indisponibilidade de horas;
- não deixe eventos pendurados para sempre quando o cliente some ([09:15] Diego);
- preserve os eventos que falharam de vez, para depuração e reprocessamento.

Para o worker, considera-se falha: timeout de 10 segundos ([09:42] Diego), erro de rede ou resposta fora da faixa 2xx.

## Fatores de decisão

- Cobrir indisponibilidades de horas ([09:16] Diego)
- Não deixar evento pendurado para sempre ([09:15] Diego)
- Evidência para debug e reprocessamento ([09:18] Diego)

## Decisão

1. **Backoff exponencial com teto de 5 tentativas.** Intervalos: **1 min → 5 min → 30 min → 2 h → 12 h** ([09:17] Diego, [09:17] Larissa).
   - *Interpretação registrada:* a reunião fala em "5 tentativas" e em "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego). Somados, os cinco intervalos dão 14h36min, o que só fecha se forem **5 retentativas após o envio inicial que falhou**. O FDD adota essa leitura.
2. **Esgotadas as tentativas, o evento vai para a DLQ**, uma tabela separada `webhook_dead_letter` com o payload, o motivo da falha e o timestamp ([09:15] Diego, [09:18] Diego).
3. **Reprocessamento manual** por endpoint administrativo `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente ([09:18] Diego, [09:35] Diego).
4. **Replay exige role `ADMIN`** (reuso de `requireRole` de `src/middlewares/auth.middleware.ts`), e quem fez o replay fica registrado para auditoria ([09:36] Sofia, [09:36] Larissa).

## Alternativas consideradas

### A1. Retry indefinido com backoff
- **Prós:** nunca desiste de entregar.
- **Contras:** evento fica pendurado para sempre se o cliente sumiu ([09:15] Diego).
- **Por que foi descartada:** sem teto, a outbox acumula lixo e nunca fica clara a "falha permanente".

### A2. Apenas 3 tentativas (mais agressivo)
- **Prós:** falha permanente detectada mais cedo.
- **Contras:** "três vezes em 30 minutos e mataria". Não cobre a indisponibilidade de 2h já vista em cliente real ([09:16] Diego).
- **Por que foi descartada:** janela curta demais. Larissa fechou em cinco ([09:16]).

### A3. Marcar como `failed` na própria outbox, sem tabela de DLQ
- **Prós:** uma tabela a menos.
- **Contras:** mistura na outbox os eventos vivos com o histórico de falhas permanentes e piora a leitura da tabela principal.
- **Por que foi descartada:** a tabela separada deixa a leitura da outbox mais limpa e serve de evidência para debug e reprocessamento ([09:18] Diego).

## Consequências

### Positivas
- Cobre indisponibilidades de até ~15h, aceitas pelo produto ([09:17] Marcos).
- Falha permanente fica explícita, consultável e reprocessável.
- Replay auditável e restrito a administradores.

### Negativas
- Um evento pode chegar ao cliente até ~15h depois da mudança de status. Para manter a ordem por `order_id` ([09:13] Larissa), os eventos seguintes do **mesmo pedido para o mesmo endpoint** esperam atrás do que está em retry (detalhe no FDD). Quando um evento vai para a DLQ e é reprocessado depois, chega fora de ordem.
- Não existe reprocessamento automático da DLQ. Alguém precisa agir manualmente.
- Retentativas aumentam a chance de entrega duplicada (tratada em [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)).
- Nesta fase não há aviso proativo ao cliente sobre falhas. Notificação por e-mail foi adiada ([09:37] Larissa).

### Trade-off explícito
Preferimos uma janela longa e finita (~15h) a um retry infinito ou curto demais, e pagamos com operação manual da DLQ.

## Referências

- `src/middlewares/auth.middleware.ts` (`requireRole`)
- `TRANSCRICAO.md` [09:14]–[09:19], [09:35]–[09:36], [09:42]
