# ADR-003: Retry com backoff exponencial (5 tentativas) e DLQ em tabela separada

## Status

Aceito

## Metadados

- **Data:** reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
- **Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior, Plataforma), Bruno (Engenheiro Pleno, Pedidos), Marcos (PM, validou a janela de 15 h), Sofia (Segurança, exigências do replay)
- **Relacionados:** [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md), [FDD](../FDD.md)

## Contexto

O endpoint do cliente pode estar fora do ar, lento ou respondendo erro ([09:14] Larissa). Precisamos de uma política que tolere indisponibilidades reais, inclusive manutenções planejadas de cerca de duas horas, que já aconteceram com clientes ([09:16] Diego), sem deixar eventos pendurados para sempre.

Também é preciso decidir onde ficam os eventos que falharam definitivamente e como eles podem ser reprocessados ([09:17] Larissa).

## Fatores de decisão

- Cobrir indisponibilidades de horas, não de minutos ([09:16] Diego).
- Ter um ponto final: evento não pode ficar retentando indefinidamente ([09:15] Diego).
- Manter a leitura da outbox principal limpa e ter evidência para debug ([09:18] Diego).
- Reprocessamento controlado e auditável ([09:36] Sofia).

## Decisão

1. **Backoff exponencial com 5 tentativas** ([09:15] Diego, [09:16] Larissa), nos intervalos **1 min, 5 min, 30 min, 2 h e 12 h**, totalizando quase 15 horas entre a primeira falha e a última tentativa ([09:17] Diego, [09:17] Larissa). A interpretação operacional (5 reenvios agendados após o envio inicial, porque são 5 intervalos somando 14 h 36 min) está documentada no [FDD](../FDD.md).
2. Uma chamada que não responde em **10 segundos** conta como falha e entra no retry ([09:42] Diego).
3. **DLQ em tabela separada**, `webhook_dead_letter`, com o payload, o motivo da falha e o timestamp ([09:18] Diego). A outbox não acumula falhas definitivas.
4. **Replay manual** por endpoint administrativo `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente ([09:18] Diego, [09:35] Diego).
5. O replay exige **role ADMIN**, reaproveitando o `requireRole` existente em `src/middlewares/auth.middleware.ts`, e **registra quem executou** para auditoria ([09:36] Sofia, [09:36] Larissa).

## Alternativas Consideradas

### Retry indefinido com backoff

- **Descrição:** continuar tentando para sempre, com intervalos crescentes.
- **Por que foi descartada:** "evento fica pendurado pra sempre se o cliente sumiu" ([09:15] Diego).

### 3 tentativas

- **Descrição:** política mais agressiva, proposta por Bruno ([09:16] Bruno).
- **Por que foi descartada:** três tentativas se esgotam em cerca de 30 minutos, insuficiente para uma indisponibilidade de duas horas, que já ocorreu com cliente em manutenção planejada ([09:16] Diego).

### Marcar como "failed" na própria outbox, sem tabela de DLQ

- **Descrição:** manter o evento esgotado na outbox com status de falha ([09:17] Larissa).
- **Por que foi descartada:** a tabela separada deixa "mais limpa a leitura da outbox principal" e serve de evidência para debug e reprocessamento ([09:18] Diego).

## Consequências

**Positivas**
- Indisponibilidades de até cerca de 15 horas são absorvidas sem intervenção humana.
- A outbox só contém trabalho ativo; a DLQ concentra os casos que precisam de atenção.
- Reprocessamento seguro, restrito a ADMIN e auditado.

**Negativas**
- Um evento pode chegar ao cliente com até cerca de 15 horas de atraso.
- Com single-worker e ordenação por pedido ([ADR-002](ADR-002-worker-separado-em-polling.md)), um evento em retry pode atrasar os eventos seguintes do mesmo pedido para o mesmo endpoint (detalhe e proposta no [FDD](../FDD.md)).
- O replay pode gerar entrega duplicada se o cliente tiver recebido o evento e respondido com erro; isso é coberto pela deduplicação por `X-Event-Id` ([ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)).
- Não há aviso automático ao cliente quando os webhooks dele falham: notificação por e-mail ficou para uma próxima fase ([09:37] Larissa).
- A reunião não definiu endpoint para **listar** a DLQ; o ADMIN precisa obter o id do item por outro meio (ponto registrado nas questões em aberto do [RFC](../RFC.md)).

**Trade-off aceito:** aceita-se atraso de até cerca de 15 horas e operação manual na DLQ em troca de tolerância a indisponibilidades longas sem retentar para sempre.

## Referências

- Transcrição: [09:14] Larissa, [09:15] Diego, [09:16] Bruno, [09:16] Diego, [09:16] Larissa, [09:17] Diego, [09:17] Marcos, [09:17] Larissa, [09:18] Diego, [09:35] Diego, [09:36] Sofia, [09:36] Larissa, [09:37] Larissa, [09:42] Diego
- Código: `src/middlewares/auth.middleware.ts` (`requireRole`), `src/modules/users/user.routes.ts` (exemplo de uso de `requireRole('ADMIN')`)
