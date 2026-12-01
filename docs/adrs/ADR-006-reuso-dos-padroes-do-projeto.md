# ADR-006: Reuso máximo dos padrões existentes do projeto no módulo de webhooks

## Status

Aceito

## Metadados

- **Data:** reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
- **Decisores:** Larissa (Tech Lead), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Segurança, no ponto de autorização)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md), [FDD, seção "Integração com o sistema existente"](../FDD.md#10-integração-com-o-sistema-existente)

## Contexto

A codebase já tem padrões claros ([09:27] Bruno), que conferem com o código:

| Padrão | Onde está |
| --- | --- |
| Um módulo por domínio, com `controller`, `service`, `repository`, `routes` e `schemas` | `src/modules/orders/`, `src/modules/customers/`, `src/modules/products/` |
| Classe base de erro com `statusCode`, `errorCode` e `details` | `src/shared/errors/app-error.ts` (`AppError`) |
| Erros específicos com código em SCREAMING_SNAKE_CASE | `src/shared/errors/http-errors.ts` (`InvalidStatusTransitionError` com `INVALID_STATUS_TRANSITION`, `InsufficientStockError` com `INSUFFICIENT_STOCK`) |
| Error middleware centralizado que trata `AppError`, `ZodError` e erros conhecidos do Prisma | `src/middlewares/error.middleware.ts` |
| Validação de entrada por schema Zod | `src/middlewares/validate.middleware.ts` |
| Autenticação JWT e autorização por papel | `src/middlewares/auth.middleware.ts` (`authenticate`, `requireRole`) |
| Logger Pino estruturado com redaction | `src/shared/logger/index.ts` |
| Registro de rotas sob `/api/v1` | `src/routes/index.ts`, `src/app.ts` |

A feature de webhooks é a primeira com um processo fora da API (o worker) e a primeira que precisa escrever em outro domínio dentro da transação de pedidos.

## Fatores de decisão

- Consistência da codebase e curva de aprendizado zero para o time.
- Prazo de três sprints ([09:46] Larissa).
- Nenhuma biblioteca nova sem necessidade ([09:29] Bruno).
- Acoplamento mínimo entre `orders` e `webhooks` ([09:41] Diego).

## Decisão

"Reuso máximo do que já existe" ([09:30] Larissa):

1. **Módulo padrão**: `src/modules/webhooks/` (novo) com `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts` e `webhook.schemas.ts` ([09:27] Bruno). A lógica do worker fica em `src/modules/webhooks/webhook.worker.ts` (novo) e o entry point em `src/worker.ts` (novo) ([09:28] Bruno).
2. **Erros**: novas classes estendem `AppError` (ou suas subclasses), no mesmo formato de `InvalidStatusTransitionError`, com **prefixo `WEBHOOK_`** em todos os códigos do módulo, por exemplo `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` ([09:28] Bruno, [09:29] Larissa).
3. **Error middleware sem alteração**: como os erros novos são `AppError`, o `errorMiddleware` já os serializa no formato `{ error: { code, message, details } }` ([09:29] Bruno).
4. **Logger**: Pino, o mesmo de `src/shared/logger/index.ts`; nada novo ([09:29] Bruno).
5. **Validação**: schemas Zod, incluindo a regra de URL `https` ([09:23] Sofia).
6. **Autorização**: CRUD de configuração com qualquer usuário autenticado (`authenticate`) por enquanto ([09:37] Sofia); replay da DLQ com `requireRole('ADMIN')` ([09:36] Larissa).
7. **Acoplamento orders → webhooks por função pura**: `OrderService.changeStatus` chama `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o client da transação corrente, em vez de receber um repository de webhooks injetado ([09:41] Bruno, [09:41] Diego).
8. **Prisma**: mesmo schema e mesmo banco; o worker cria a sua própria instância de `PrismaClient` ([09:30] Bruno).
9. **Identificadores UUID**, como no resto do projeto ([09:51] Larissa).

## Alternativas Consideradas

### Injetar um `WebhookRepository` no construtor de `OrderService`

- **Descrição:** passar o repository de webhooks para o service de pedidos, como já é feito com `OrderRepository` em `src/app.ts`.
- **Por que foi descartada:** aumenta o acoplamento entre módulos; uma função pura que recebe o `tx` resolve com menos superfície ([09:41] Bruno, [09:41] Diego).

### Infraestrutura própria do módulo (logger, formato de erro ou tratamento de erro dedicado)

- **Descrição:** criar mecanismos próprios para o módulo de webhooks. (alternativa plausível; foi rejeitada de forma explícita com "não vamos botar nada novo")
- **Por que foi descartada:** duplicaria o que já funciona e quebraria a uniformidade das respostas de erro ([09:29] Bruno).

### Compartilhar a instância de `PrismaClient` entre API e worker

- **Descrição:** usar o mesmo client nos dois.
- **Por que foi descartada:** não é possível, porque são processos Node diferentes; o client é por processo ([09:30] Bruno).

## Consequências

**Positivas**
- O módulo de webhooks é lido e mantido como qualquer outro módulo.
- Erros novos aparecem automaticamente no formato padrão de resposta.
- `OrderService` ganha uma única dependência de função, testável isoladamente.

**Negativas**
- O `validate` middleware converte qualquer `ZodError` em `VALIDATION_ERROR` (`src/middlewares/validate.middleware.ts`). Para responder com `WEBHOOK_INVALID_URL`, a regra de URL precisa ser aplicada também no service (detalhe no [FDD](../FDD.md)).
- O projeto não tem biblioteca de métricas nem de tracing; ao reutilizar só o que existe, a observabilidade inicial fica baseada em logs estruturados (ver [FDD](../FDD.md)).
- Endurecer a autorização do CRUD fica para depois ([09:37] Sofia).

**Trade-off aceito:** aceita-se herdar as limitações dos padrões atuais (sem métricas nativas, códigos de validação genéricos) em troca de consistência, velocidade de entrega e zero dependências novas.

## Referências

- Transcrição: [09:23] Sofia, [09:27] Bruno, [09:28] Bruno, [09:29] Larissa, [09:29] Bruno, [09:30] Bruno, [09:30] Larissa, [09:36] Larissa, [09:37] Sofia, [09:41] Bruno, [09:41] Diego, [09:46] Larissa, [09:51] Larissa
- Código: `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/middlewares/auth.middleware.ts`, `src/shared/logger/index.ts`, `src/routes/index.ts`, `src/app.ts`, `src/modules/orders/order.service.ts`
