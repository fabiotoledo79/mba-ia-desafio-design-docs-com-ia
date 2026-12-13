# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h

- **Status:** Aceito (*Accepted*)
- **Data:** reunião técnica de quinta-feira, 09:00 (decisão registrada às [09:22])
- **Decisores:** Sofia (Segurança), Larissa (Tech Lead)
- **Consultados:** Bruno (Pedidos), Diego (Plataforma), Marcos (PM)
- **Relacionados:** [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md), [FDD](../FDD.md)

## Contexto

Os webhooks levam dados de pedidos para endpoints fora da nossa infraestrutura. O cliente precisa conseguir verificar que a requisição veio de nós e que ninguém adulterou o payload no caminho ([09:19] Sofia). O fluxo é só de saída (outbound): clientes recebem, não enviam ([09:02] Marcos, [09:03] Sofia).

Já aconteceu de um cliente vazar a secret em log da própria aplicação ([09:22] Diego). Então a secret precisa ser trocável sem derrubar a integração.

Hoje o único segredo da aplicação é `JWT_SECRET`, global, validado em `src/config/env.ts`.

## Fatores de decisão

- Autenticidade e integridade verificáveis pelo cliente ([09:19] Sofia)
- Limitar o raio de vazamento ([09:21] Sofia)
- Rotação sem downtime ([09:21] Sofia)

## Decisão

1. **HMAC-SHA256 sobre o corpo do request**, enviado no header `X-Signature`. O cliente recalcula e compara do lado dele ([09:20] Sofia, [09:22] Sofia).
2. **Secret única por endpoint de webhook**, nunca global da plataforma ([09:21] Sofia). A configuração armazena `url + secret + customer_id + estado ativo` ([09:21] Bruno).
3. **A secret é gerada pela plataforma** e devolvida ao cliente na criação do webhook ([09:31] Marcos).
4. **Rotação via API.** O cliente pede uma nova secret, e a anterior continua **válida em paralelo por 24 horas**. Depois disso, deixa de valer ([09:21] Sofia).
5. **TLS obrigatório.** A URL precisa ser `https`. `http` é recusado com erro de validação no schema Zod ([09:23] Sofia).
6. A implementação de HMAC e de geração de secret passa por revisão de segurança da Sofia, com pelo menos 2 dias úteis reservados, antes do deploy ([09:46] Sofia).

## Alternativas consideradas

### A1. Secret global da plataforma (uma para todos os clientes)
- **Prós:** gestão trivial, uma variável de ambiente.
- **Contras:** "se vaza uma, vaza tudo" ([09:21] Sofia). Um vazamento num cliente compromete todos.
- **Por que foi descartada:** o raio de impacto de um vazamento é inaceitável.

### A2. Rotação imediata, sem período de convivência
- **Prós:** a secret antiga é invalidada na hora.
- **Contras:** o cliente teria que trocar a secret em todos os sistemas dele no mesmo instante, ou passaria a rejeitar webhooks legítimos.
- **Por que foi descartada:** a janela de 24h existe "pra ele ter tempo de migrar os sistemas dele" ([09:21] Sofia).

## Consequências

### Positivas
- Autenticidade e integridade verificáveis pelo cliente com bibliotecas padrão de mercado ([09:20] Sofia).
- Vazamento limitado a um endpoint.
- Rotação sem downtime para o cliente.

### Negativas
- A secret precisa ficar recuperável (não pode ser hash), porque o worker assina com ela. Isso aumenta a sensibilidade da tabela de configuração e exige que a secret nunca apareça em logs ou respostas de leitura.
- Durante as 24h de convivência há duas secrets válidas, o que complica a assinatura (o FDD define o envio de duas assinaturas).
- O HMAC é sobre o corpo, e o `X-Timestamp` não entra na assinatura. Detectar replay fica a cargo do cliente, "se quiser" ([09:44] Diego).
- O cliente precisa implementar a verificação. Marcos documenta a integração no portal do desenvolvedor ([09:40] Marcos).

### Trade-off explícito
Aceitamos guardar secrets recuperáveis e gerenciar duas secrets durante a rotação para ter isolamento por cliente e rotação sem interrupção.

## Referências

- `src/config/env.ts`
- `src/shared/logger/index.ts` (redaction)
- `TRANSCRICAO.md` [09:19]–[09:24], [09:31], [09:44], [09:46]
