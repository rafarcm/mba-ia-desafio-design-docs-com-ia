# ADR-001: Padrão Outbox no MySQL, na mesma transação do `changeStatus`

## Status

Aceito

## Metadados

- **Data:** reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
- **Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior, Plataforma), Bruno (Engenheiro Pleno, Pedidos)
- **Relacionados:** [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-007](ADR-007-payload-enxuto-com-snapshot-na-insercao.md), [RFC](../RFC.md), [FDD](../FDD.md)

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram para ser notificados quando o status dos seus pedidos muda, em vez de ficar consultando `GET /orders` periodicamente ([09:00] Marcos). A notificação é só de saída, da plataforma para o cliente ([09:02] Marcos, [09:03] Sofia).

A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de um `this.prisma.$transaction` que hoje: valida a transição pela máquina de estados (`canTransition` em `src/modules/orders/order.status.ts`), debita ou repõe estoque (`debitStock` / `replenishStock`), atualiza `orders.status` e insere em `order_status_history`. Bruno descreveu essa transação como "já pesada" ([09:04] Bruno), o que confere com o código.

A primeira pergunta da reunião foi se o disparo seria síncrono dentro do service ou via fila/outbox ([09:03] Larissa). Dois problemas do disparo síncrono foram levantados:

- Um cliente lento travaria a mudança de status de outros pedidos ([09:04] Bruno).
- Se o cliente estiver fora do ar, não faz sentido dar rollback na mudança de status ([09:04] Bruno).

## Fatores de decisão

- Atomicidade: o evento precisa existir se, e somente se, a mudança de status foi commitada ([09:06] Diego, [09:40] Bruno).
- Desacoplamento: a latência e a disponibilidade do cliente não podem afetar a API de pedidos.
- Time pequeno, sem apetite para operar infraestrutura nova ([09:07] Diego).
- Requisito de latência de "menos de 10 segundos" ([09:02] Marcos), que não exige streaming de baixa latência.

## Decisão

Adotar o **padrão Transactional Outbox** usando o **MySQL já existente** ([09:08] Larissa):

1. Dentro da mesma transação de `changeStatus`, além de atualizar `orders` e inserir em `order_status_history`, inserir o evento em uma nova tabela `webhook_outbox` ([09:06] Diego).
2. A inserção é feita por uma função que recebe o client da transação corrente, `publishWebhookEvent(tx, order, fromStatus, toStatus)` ([09:41] Bruno, [09:41] Diego). O detalhe desse acoplamento está no [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md).
3. Se a inserção na outbox falhar, a transação inteira faz rollback: "não pode ter caso de status mudar e evento não sair" ([09:40] Bruno, [09:41] Diego).
4. O filtro de eventos por webhook é aplicado **na inserção**: se nenhum webhook ativo do cliente quer aquele status, nenhuma linha é inserida ([09:34] Bruno, [09:34] Diego).
5. A tabela é indexada por status (pendente, processando, falhou, entregue) e por `created_at` ([09:08] Diego). Os identificadores seguem o padrão UUID do projeto ([09:51] Larissa), como já acontece em todos os models de `prisma/schema.prisma`.
6. Um worker separado lê a outbox e faz as chamadas HTTP (ver [ADR-002](ADR-002-worker-separado-em-polling.md)).

## Alternativas Consideradas

### Disparo HTTP síncrono dentro de `changeStatus`

- **Descrição:** chamar o endpoint do cliente dentro do fluxo de mudança de status.
- **Por que foi descartada:** acopla a latência do cliente à transação de pedidos e não tem resposta coerente para cliente fora do ar (rollback da mudança de status não é aceitável). "Síncrono está fora de questão" ([09:04] Bruno, [09:06] Diego).

### Redis Streams (ou fila dedicada equivalente)

- **Descrição:** publicar o evento em um broker externo e consumir em um worker.
- **Por que foi descartada:** exige subir e operar infraestrutura nova; para um time pequeno, "subir Redis Cluster pra isso é overengineering" ([09:07] Larissa, [09:07] Diego). Além disso, publicar em um broker fora da transação do MySQL reintroduz o problema de dual-write que o outbox resolve.

> A sugestão de usar trigger do MySQL ([09:09] Bruno) foi sobre tornar o worker reativo, não sobre como gravar o evento; por isso está registrada no [ADR-002](ADR-002-worker-separado-em-polling.md).

## Consequências

**Positivas**
- Consistência forte entre mudança de status e evento: ou os dois existem, ou nenhum existe ([09:06] Diego).
- Nenhuma infraestrutura nova: mesmo MySQL, mesmo Prisma, mesma `DATABASE_URL`.
- A API de pedidos não depende da disponibilidade do cliente.
- O filtro na inserção evita linhas inúteis na outbox ([09:34] Bruno).

**Negativas**
- A transação de `changeStatus` fica um pouco maior (leitura dos webhooks do cliente e insert na outbox).
- A tabela cresce continuamente; o arquivamento de linhas entregues ("30 dias ou assim") ficou **fora do escopo desta feature** ([09:08] Diego) e precisa ser tratado depois.
- Um erro na inserção da outbox passa a impedir a mudança de status. É o comportamento desejado, mas muda o perfil de falha do endpoint `PATCH /orders/:id/status`.
- A latência depende do intervalo de polling do worker (ver [ADR-002](ADR-002-worker-separado-em-polling.md)).

**Trade-off aceito:** troca-se a latência quase zero e a escalabilidade de um broker dedicado por consistência transacional e zero infraestrutura nova, o que cabe no requisito de "abaixo de 10 segundos" e no tamanho do time.

## Referências

- Transcrição: [09:00] Marcos, [09:03] Larissa, [09:04] Bruno, [09:06] Diego, [09:07] Larissa, [09:07] Diego, [09:08] Diego, [09:08] Larissa, [09:34] Bruno, [09:40] Bruno, [09:41] Diego, [09:51] Larissa
- Código: `src/modules/orders/order.service.ts` (método `changeStatus`), `src/modules/orders/order.status.ts`, `prisma/schema.prisma`
