# FDD: Sistema de Webhooks de Notificação de Pedidos

Versão: 1.0 (para a sessão de revisão com Bruno e Diego, [09:50] Larissa)
Data: reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
Responsável: Rafael Moraes, a partir das decisões de Larissa (Tech Lead), Diego, Bruno e Sofia
Documentos relacionados: [PRD](PRD.md), [RFC](RFC.md), [ADRs](adrs/README.md), [Tracker](TRACKER.md)

> **Como ler este documento.** Valores decididos na reunião aparecem com a origem `[hh:mm] Nome`. Detalhes que a reunião não definiu, mas que são necessários para o documento ser acionável, aparecem marcados como **Proposta do FDD**, sempre com a decisão de origem da qual derivam. O "por que" de cada decisão está nos ADRs e não é repetido aqui. Arquivos que ainda não existem estão marcados como `(novo)`.

---

## 1. Contexto e motivação técnica

O OMS não tem nenhum mecanismo de notificação externa. Clientes B2B fazem polling em `GET /api/v1/orders` para descobrir mudanças de status ([09:00] Marcos). Esta feature adiciona **webhooks de saída** disparados a cada mudança de status de pedido ([09:02] Marcos).

A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`, linhas 126 a 179), dentro de `this.prisma.$transaction`. A arquitetura escolhida (ver [RFC](RFC.md)) é:

- gravar o evento em `webhook_outbox` **dentro dessa transação** ([ADR-001](adrs/ADR-001-outbox-no-mysql.md));
- entregar por um **worker em processo separado**, em polling de 2 s ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md));
- retentar com backoff e mover para DLQ ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md));
- assinar com HMAC-SHA256 ([ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md));
- entregar at-least-once com `X-Event-Id` ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md));
- seguir os padrões do projeto ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md));
- usar payload enxuto renderizado como snapshot ([ADR-007](adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md)).

**Atores**

| Ator | Papel técnico |
| --- | --- |
| Usuário autenticado (role `ADMIN` ou `OPERATOR`) | Cadastra e mantém webhooks em nome de um cliente, pela API, com o JWT do sistema ([09:32] Marcos, [09:37] Sofia) |
| Usuário `ADMIN` | Faz replay de itens da DLQ ([09:36] Sofia) |
| API (`src/server.ts`) | Expõe o CRUD e grava eventos na outbox durante `changeStatus` |
| Worker (`src/worker.ts`, novo) | Lê a outbox, assina, envia, retenta e move para DLQ |
| Endpoint do cliente | Recebe `POST` HTTPS, valida a assinatura, deduplica por `X-Event-Id` |

---

## 2. Objetivos técnicos

| ID | Objetivo | Medida / invariante |
| --- | --- | --- |
| FDD-OBJ-01 | Atomicidade entre mudança de status e evento | Para todo `changeStatus` commitado com webhook interessado existe linha na outbox; para todo rollback não existe ([09:40] Bruno) |
| FDD-OBJ-02 | Latência de entrega | Envio iniciado em até 2 s após o commit, em condições normais de backlog ([09:10] Larissa); entrega com sucesso na primeira tentativa abaixo de 10 s de ponta a ponta ([09:02] Marcos) |
| FDD-OBJ-03 | Política de retry determinística | Reenvios em +1 min, +5 min, +30 min, +2 h, +12 h após cada falha; depois DLQ ([09:17] Larissa) |
| FDD-OBJ-04 | Timeout por chamada | Nenhuma chamada HTTP dura mais que 10 s ([09:42] Diego) |
| FDD-OBJ-05 | Autenticidade | 100% dos envios com `X-Signature` HMAC-SHA256 válido para a secret vigente ([09:22] Sofia) |
| FDD-OBJ-06 | Idempotência no cliente | `X-Event-Id` idêntico em todas as tentativas e replays do mesmo evento ([09:25] Diego) |
| FDD-OBJ-07 | Tamanho máximo | Nenhum corpo maior que 64 KB é enviado ([09:24] Larissa) |

---

## 3. Escopo e exclusões

**Incluído**

- Tabelas de configuração de webhook, outbox, DLQ e histórico de entregas.
- Função `publishWebhookEvent` chamada dentro de `changeStatus`.
- CRUD de configuração, rotação de secret, consulta de entregas e replay administrativo.
- Worker com polling, assinatura, envio, retry, DLQ, recuperação no restart e shutdown gracioso.
- Validação de URL `https`, limite de 64 KB, redaction de secrets nos logs.

**Excluído** (não implementar)

| Item | Origem |
| --- | --- |
| Notificação por e-mail quando o webhook falha | [09:37] Larissa (próxima fase) |
| Dashboard visual para o cliente | [09:40] Larissa (projeto do time de frontend) |
| Rate limiting de saída | [09:39] Larissa (observar e decidir depois) |
| Arquivamento de linhas entregues após cerca de 30 dias | [09:08] Diego (fora do escopo da feature) |
| Múltiplos workers em paralelo e ordenação global | [09:13] Diego; [09:13] Larissa |
| Webhooks de entrada (cliente para a plataforma) | [09:02] Marcos |
| Entrega exactly-once | [09:25] Diego |
| Endurecimento da autorização do CRUD | [09:37] Sofia (mais para frente) |

**Suposições e interpretações**

| ID | Suposição | Base |
| --- | --- | --- |
| FDD-SUP-01 | "5 tentativas" significa **5 reenvios após o envio inicial** (até 6 chamadas HTTP). São 5 intervalos (1m, 5m, 30m, 2h, 12h) que somam 14 h 36 min, o que bate com "quase 15 horas entre primeira falha e última tentativa" | [09:17] Diego |
| FDD-SUP-02 | `customerId` é informado no body (criação) ou na query (listagem), nunca derivado do JWT | [09:32] Larissa |
| FDD-SUP-03 | Um mesmo `event_id` por mudança de status, compartilhado pelos webhooks do cliente; uma linha de outbox por par (evento, webhook), para que retry e DLQ sejam independentes por endpoint. O `X-Webhook-Id` distingue os envios | [09:25] Diego; [09:44] Sofia |
| FDD-SUP-04 | Apenas `changeStatus` gera eventos. A criação do pedido (status inicial `PENDING`) não gera (ver RFC-QE-07) | [09:40] Bruno |
| FDD-SUP-05 | Qualquer resposta fora da faixa 2xx é falha retentável (ver RFC-QE-06) | [09:42] Diego |
| FDD-SUP-06 | O `timestamp` do payload é o instante da mudança de status (momento da inserção); o `X-Timestamp` é o instante de cada envio | [09:43] Diego; [09:44] Diego; [09:52] Larissa |

---

## 4. Modelo de dados

Novos models em `prisma/schema.prisma`, seguindo as convenções do arquivo: ids `String @id @default(uuid()) @db.Char(36)` ([09:51] Larissa), `@@map` em snake_case e índices declarados no model.

```prisma
enum WebhookOutboxStatus {
  PENDING     // aguardando primeiro envio ou replay
  PROCESSING  // reservado pelo worker
  FAILED      // última tentativa falhou, aguardando nextAttemptAt
  DELIVERED   // entregue com 2xx
}

model Webhook {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  secret                  String    @db.VarChar(128)
  previousSecret          String?   @db.VarChar(128)
  previousSecretExpiresAt DateTime?
  events                  Json      // array de OrderStatus assinados, ex: ["SHIPPED","DELIVERED"]
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer   Customer          @relation(fields: [customerId], references: [id], onDelete: Cascade)
  outbox     WebhookOutbox[]
  deliveries WebhookDelivery[]

  @@index([customerId, active])
  @@map("webhooks")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36)
  eventId       String              @db.Char(36)
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)   // sem FK de propósito, ver FDD-DADOS-04
  eventType     String              @db.VarChar(64)
  payload       Json                                // snapshot renderizado na inserção
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  lastError     String?             @db.VarChar(500)
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt
  deliveredAt   DateTime?

  webhook Webhook @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@unique([eventId, webhookId])
  @@index([status])
  @@index([createdAt])
  @@index([status, nextAttemptAt])
  @@index([webhookId, orderId])
  @@map("webhook_outbox")
}

model WebhookDeadLetter {
  id             String    @id @default(uuid()) @db.Char(36)
  eventId        String    @db.Char(36)
  webhookId      String    @db.Char(36)   // sem FK: a evidência sobrevive à remoção do webhook
  orderId        String    @db.Char(36)
  eventType      String    @db.VarChar(64)
  payload        Json
  failureReason  String    @db.VarChar(500)
  attempts       Int
  lastStatusCode Int?
  failedAt       DateTime  @default(now())
  replayedAt     DateTime?
  replayedById   String?   @db.Char(36)

  @@index([webhookId])
  @@index([failedAt])
  @@map("webhook_dead_letter")
}

model WebhookDelivery {
  id             String   @id @default(uuid()) @db.Char(36)
  webhookId      String   @db.Char(36)
  eventId        String   @db.Char(36)
  attempt        Int
  success        Boolean
  requestPayload Json
  responseStatus Int?
  responseBody   String?  @db.Text
  durationMs     Int
  errorCode      String?  @db.VarChar(64)
  createdAt      DateTime @default(now())

  webhook Webhook @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([webhookId, createdAt])
  @@map("webhook_deliveries")
}
```

No model `Customer` existente entra apenas a relação inversa `webhooks Webhook[]`.

| ID | Regra de modelagem | Origem |
| --- | --- | --- |
| FDD-DADOS-01 | Configuração guarda url, secret, `customer_id` e estado ativo | [09:21] Bruno; [09:21] Sofia |
| FDD-DADOS-02 | Outbox indexada por status e `created_at`; os índices `(status, nextAttemptAt)` e `(webhookId, orderId)` são **Proposta do FDD** para a consulta do worker e para a regra de ordenação | [09:08] Diego |
| FDD-DADOS-03 | DLQ em tabela própria com payload, motivo e timestamp; colunas `replayedAt` e `replayedById` registram a auditoria do replay | [09:18] Diego; [09:36] Sofia |
| FDD-DADOS-04 | `orderId` na outbox e na DLQ **sem FK**: `OrderService.delete` permite apagar pedidos `CANCELLED` (`src/modules/orders/order.service.ts`, linhas 181 a 192); uma FK com cascade apagaria o evento de cancelamento antes da entrega. O snapshot é autossuficiente | [09:52] Larissa; código |
| FDD-DADOS-05 | Histórico de entregas com sucesso ou falha, payload, resposta e tempo de resposta | [09:34] Marcos |
| FDD-DADOS-06 | `responseBody` truncado em 4 KB antes de gravar. **Proposta do FDD**, derivada do histórico de entregas, para que respostas grandes do cliente não inflem a tabela | [09:34] Marcos |
| FDD-DADOS-07 | Ids UUID em todas as tabelas novas | [09:51] Larissa |

---

## 5. Fluxos detalhados

### 5.1 FDD-FLUXO-01 Criação do evento na outbox

Gatilho: `PATCH /api/v1/orders/:id/status` → `OrderController.changeStatus` → `OrderService.changeStatus`.

1. A transação existente abre em `this.prisma.$transaction(async (tx) => ...)` (linha 131), busca o pedido (linhas 132 a 136), valida a transição com `canTransition` (linha 147), ajusta estoque, atualiza `orders` (linha 158) e insere em `order_status_history` (linhas 159 a 167). Nada disso muda.
2. **Novo**, logo após o insert no histórico e antes do `findUnique` final: `await publishWebhookEvent(tx, order, from, to)` ([09:41] Bruno).
3. `publishWebhookEvent`:
   1. Busca `tx.webhook.findMany({ where: { customerId: order.customerId, active: true } })`.
   2. Filtra em memória os webhooks cujo `events` contém `to` ([09:33] Marcos). Filtrar em memória evita depender de operadores JSON do MySQL; um cliente tem poucos webhooks.
   3. Se a lista ficar vazia, retorna sem inserir nada ([09:34] Bruno).
   4. Gera `eventId = uuidv4()` (biblioteca `uuid`, já usada em `src/middlewares/request-logger.middleware.ts`) e `occurredAt = new Date()` ([09:25] Diego).
   5. Monta o payload (seção 6.2) com os dados do pedido e `to_status = to`. Atenção: o objeto `order` lido na linha 132 ainda tem o status antigo; o status novo vem do parâmetro `toStatus` ([09:52] Larissa).
   6. `tx.webhookOutbox.createMany` com uma linha por webhook: `status = PENDING`, `attempts = 0`, `nextAttemptAt = now`.
4. Qualquer erro em `publishWebhookEvent` propaga, a transação faz rollback e o status **não** muda ([09:40] Bruno, [09:41] Diego).

### 5.2 FDD-FLUXO-02 Processamento pelo worker

**Inicialização** (`src/worker.ts`, novo, no molde de `src/server.ts`):

1. Cria o seu próprio `PrismaClient` via `createPrismaClient()` de `src/config/database.ts` ([09:30] Bruno).
2. Cria `logger.child({ component: 'webhook-worker' })`.
3. **Recuperação:** move todas as linhas `PROCESSING` para `PENDING`. Com um único worker ([09:12] Diego), qualquer linha em `PROCESSING` na subida foi abandonada por uma queda anterior. Ela pode já ter sido entregue, o que é coberto pela garantia at-least-once ([09:24] Diego).
4. Registra handlers de `SIGINT` e `SIGTERM` (seção 8).

**Ciclo** (a cada `WEBHOOK_POLL_INTERVAL_MS`, default 2000 ms, [09:09] Diego). O próximo ciclo só é agendado quando o atual termina, então ciclos não se sobrepõem.

1. **Seleção:** linhas com `status IN (PENDING, FAILED)` e `nextAttemptAt <= now()`, ordenadas por `createdAt ASC, id ASC`, limitadas a `WEBHOOK_BATCH_SIZE` (default 10, **Proposta do FDD** para o "batch pequeno" de [09:08] Diego).
2. **Regra de ordenação (FDD-RES-11):** descarta do batch a linha que tiver, para o mesmo `(webhookId, orderId)`, outra linha mais antiga ainda não `DELIVERED`. Assim um evento em retry não é ultrapassado por um evento posterior do mesmo pedido (RFC-QE-01).
3. **Reserva:** `updateMany` das linhas selecionadas para `PROCESSING`.
4. **Envio**, sequencial, na ordem de `createdAt`, para cada linha:
   1. Carrega o webhook. Se `active = false`, move para a DLQ com motivo `WEBHOOK_INACTIVE`, sem envio (FDD-FLUXO-04).
   2. Serializa `body = JSON.stringify(payload)`. Se `Buffer.byteLength(body) > 65536`, move para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`, sem envio e sem retry ([09:23] Sofia, [09:24] Larissa).
   3. Se o webhook não tiver secret, move para a DLQ com `WEBHOOK_SECRET_REQUIRED` (invariante violada, log de erro).
   4. Calcula `X-Signature` (seção 6.2) com a secret atual e, se `previousSecretExpiresAt > now`, também com a anterior ([09:21] Sofia).
   5. Faz `fetch(url, { method: 'POST', headers, body, redirect: 'manual', signal: AbortSignal.timeout(WEBHOOK_HTTP_TIMEOUT_MS) })` com timeout default de 10000 ms ([09:42] Diego). `redirect: 'manual'` é **Proposta do FDD**, derivada da exigência de HTTPS ([09:23] Sofia): seguir redirect poderia levar o envio para uma URL `http`.
   6. Mede `durationMs`, lê até 4 KB da resposta e grava uma linha em `webhook_deliveries` com `attempt = attempts + 1`.
   7. Resposta 2xx: `status = DELIVERED`, `deliveredAt = now`, `attempts = attempts + 1`.
   8. Qualquer outro resultado: FDD-FLUXO-03.

### 5.3 FDD-FLUXO-03 Retry com backoff

Constante `WEBHOOK_RETRY_SCHEDULE = [1 min, 5 min, 30 min, 2 h, 12 h]` ([09:17] Diego, [09:17] Larissa). Depois de uma falha, com `n = attempts` já incrementado:

| Chamada HTTP | Resultado | Ação |
| --- | --- | --- |
| 1 (envio inicial) | falha | `FAILED`, `nextAttemptAt = agora + 1 min` |
| 2 (reenvio 1) | falha | `FAILED`, `nextAttemptAt = agora + 5 min` |
| 3 (reenvio 2) | falha | `FAILED`, `nextAttemptAt = agora + 30 min` |
| 4 (reenvio 3) | falha | `FAILED`, `nextAttemptAt = agora + 2 h` |
| 5 (reenvio 4) | falha | `FAILED`, `nextAttemptAt = agora + 12 h` |
| 6 (reenvio 5) | falha | DLQ com `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` (FDD-FLUXO-04) |

- `lastError` recebe o código e uma mensagem curta (até 500 caracteres).
- O intervalo conta a partir do momento da falha. A janela real fica um pouco acima de 14 h 36 min por causa do polling e dos timeouts.
- Falhas que levam à DLQ sem retry: `WEBHOOK_PAYLOAD_TOO_LARGE`, `WEBHOOK_INACTIVE`, `WEBHOOK_SECRET_REQUIRED`.

### 5.4 FDD-FLUXO-04 DLQ e replay manual

**Movimentação para a DLQ** (uma transação):

1. `tx.webhookDeadLetter.create` copiando `eventId`, `webhookId`, `orderId`, `eventType`, `payload`, `attempts`, `lastStatusCode` e `failureReason` ([09:18] Diego).
2. `tx.webhookOutbox.delete` da linha original, para a outbox conter só trabalho ativo ([09:18] Diego).
3. Log `webhook_event_dead_lettered` em nível `warn`.

**Replay** (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`, contrato FDD-CONTRATO-07):

1. `authenticate` e `requireRole('ADMIN')` ([09:36] Larissa).
2. Busca o item da DLQ. Não existe: `WEBHOOK_DEAD_LETTER_NOT_FOUND`. `replayedAt` preenchido: `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.
3. Busca o webhook. Não existe: `WEBHOOK_NOT_FOUND`. Inativo: `WEBHOOK_INACTIVE`.
4. Em uma transação: cria linha na outbox com o **mesmo** `eventId` e o **mesmo** `payload`, `status = PENDING`, `attempts = 0`, `nextAttemptAt = now` ([09:18] Diego, [09:25] Diego); marca `replayedAt = now` e `replayedById = req.user.id`.
5. Log `webhook_dead_letter_replayed` com `adminUserId`, `deadLetterId` e `eventId` ([09:36] Sofia).

Se o evento falhar de novo, ele volta para a DLQ como um novo item; o item antigo continua registrado como reprocessado.

### 5.5 FDD-FLUXO-05 Cadastro de webhook

1. `validate({ body: createWebhookSchema })` valida o formato.
2. O service aplica `webhookUrlSchema` (URL válida e `https`) e lança `WebhookInvalidUrlError` se falhar ([09:23] Sofia). O motivo de aplicar no service está em FDD-INT-07.
3. Verifica se o cliente existe; senão, `WEBHOOK_CUSTOMER_NOT_FOUND`.
4. Gera a secret com `crypto.randomBytes(32).toString('hex')` (**Proposta do FDD**; o algoritmo de geração será revisado pela Sofia, [09:46] Sofia).
5. Persiste e devolve o webhook **com a secret**. Essa é a única resposta, além da rotação, que contém a secret ([09:31] Marcos).

### 5.6 FDD-FLUXO-06 Rotação de secret

1. Gera nova secret.
2. Atualiza `previousSecret = secret`, `previousSecretExpiresAt = now + 24 h`, `secret = nova` ([09:21] Sofia, [09:22] Sofia).
3. Se já havia uma secret anterior dentro do grace period, ela é descartada: no máximo duas secrets valem ao mesmo tempo (**Proposta do FDD**).
4. Devolve a nova secret e a data em que a anterior expira. Log `webhook_secret_rotated`, sem o valor da secret.

### 5.7 Diagramas

**Sequência do fluxo principal (FDD-FLUXO-01 e FDD-FLUXO-02)**

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuário
    participant API as OrderService
    participant DB as MySQL
    participant W as Worker
    participant C as Endpoint do cliente

    U->>API: PATCH /orders/:id/status
    API->>DB: BEGIN
    API->>DB: UPDATE orders, INSERT order_status_history
    API->>DB: SELECT webhooks ativos do cliente
    API->>DB: INSERT webhook_outbox (PENDING, snapshot)
    API->>DB: COMMIT
    API-->>U: 200 OK
    loop a cada 2 s
        W->>DB: SELECT pendentes (batch)
        W->>DB: UPDATE status = PROCESSING
        W->>C: POST assinado (timeout 10 s)
        alt resposta 2xx
            C-->>W: 2xx
            W->>DB: DELIVERED + webhook_deliveries
        else falha ou timeout
            W->>DB: FAILED + nextAttemptAt ou DLQ
        end
    end
```

**Estados do evento na outbox**

```mermaid
stateDiagram-v2
    [*] --> PENDING: changeStatus ou replay
    PENDING --> PROCESSING: worker reserva
    FAILED --> PROCESSING: nextAttemptAt atingido
    PROCESSING --> DELIVERED: resposta 2xx
    PROCESSING --> FAILED: falha com reenvios restantes
    PROCESSING --> DLQ: 6a falha, payload grande ou webhook inativo
    PROCESSING --> PENDING: recuperação no restart
    DELIVERED --> [*]
    DLQ --> [*]
```

**Modelo de dados**

```mermaid
erDiagram
    customers ||--o{ webhooks : possui
    webhooks ||--o{ webhook_outbox : recebe
    webhooks ||--o{ webhook_deliveries : registra
    webhook_outbox }o..|| orders : "snapshot de (sem FK)"
    webhook_dead_letter }o..|| webhooks : "referência (sem FK)"
```

---

## 6. Contratos públicos

Convenções herdadas do projeto: prefixo `/api/v1` (`src/app.ts`, linha 67), autenticação `Authorization: Bearer <JWT>` (`src/middlewares/auth.middleware.ts`), erros no formato `{ "error": { "code", "message", "details?" } }` (`src/middlewares/error.middleware.ts`), listas no formato `{ "data", "pagination" }` (`src/shared/http/response.ts`). A secret **nunca** aparece em respostas, exceto em FDD-CONTRATO-01 e FDD-CONTRATO-05.

### 6.1 Endpoints HTTP

#### FDD-CONTRATO-01 `POST /api/v1/webhooks` (cadastrar)

- Autorização: qualquer usuário autenticado ([09:37] Sofia).
- Headers: `Authorization: Bearer <JWT>`, `Content-Type: application/json`.
- Regras: `url` válida e `https`; `events` com pelo menos 1 valor de `OrderStatus`, sem repetição; `customerId` no body ([09:31] Marcos, [09:32] Larissa).
- Status codes: `201` criado; `400 VALIDATION_ERROR` formato inválido; `400 WEBHOOK_INVALID_URL`; `401 UNAUTHORIZED`; `404 WEBHOOK_CUSTOMER_NOT_FOUND`.

**Request**

```json
{
  "customerId": "6f1c2a7e-3b9d-4e2a-9c1f-2d7b8e4a5c10",
  "url": "https://api.cliente-exemplo.com/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"]
}
```

**Response `201`**

```json
{
  "id": "b2e4d6f8-1a3c-4e5f-8a7b-9c0d1e2f3a4b",
  "customerId": "6f1c2a7e-3b9d-4e2a-9c1f-2d7b8e4a5c10",
  "url": "https://api.cliente-exemplo.com/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "9f2c4e6a8b0d1f3e5a7c9e1b3d5f7a9c2e4b6d8f0a1c3e5b7d9f1a3c5e7b9d0f",
  "createdAt": "2026-05-20T14:03:11.204Z",
  "updatedAt": "2026-05-20T14:03:11.204Z"
}
```

#### FDD-CONTRATO-02 `GET /api/v1/webhooks?customerId={uuid}&page=1&pageSize=20` (listar os webhooks de um cliente)

- Autorização: qualquer usuário autenticado.
- Query: `customerId` obrigatório; `page` e `pageSize` com os mesmos limites de `listOrdersQuerySchema` (`src/modules/orders/order.schemas.ts`).
- Status codes: `200`; `400 VALIDATION_ERROR` sem `customerId`; `401 UNAUTHORIZED`.

**Request**

```http
GET /api/v1/webhooks?customerId=6f1c2a7e-3b9d-4e2a-9c1f-2d7b8e4a5c10&page=1&pageSize=20 HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response `200`**

```json
{
  "data": [
    {
      "id": "b2e4d6f8-1a3c-4e5f-8a7b-9c0d1e2f3a4b",
      "customerId": "6f1c2a7e-3b9d-4e2a-9c1f-2d7b8e4a5c10",
      "url": "https://api.cliente-exemplo.com/webhooks/pedidos",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "previousSecretExpiresAt": null,
      "createdAt": "2026-05-20T14:03:11.204Z",
      "updatedAt": "2026-05-20T14:03:11.204Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

#### FDD-CONTRATO-03 `PATCH /api/v1/webhooks/:id` (editar)

- Autorização: qualquer usuário autenticado.
- Body: qualquer subconjunto de `url`, `events`, `active` (pelo menos um campo). `customerId` não é editável.
- Efeito: desativar (`active: false`) não apaga eventos pendentes; o worker os move para a DLQ com `WEBHOOK_INACTIVE` ao processá-los, e eles podem ser reprocessados depois da reativação.
- Status codes: `200`; `400 VALIDATION_ERROR`; `400 WEBHOOK_INVALID_URL`; `401 UNAUTHORIZED`; `404 WEBHOOK_NOT_FOUND`.

**Request**

```json
{
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```

**Response `200`**

```json
{
  "id": "b2e4d6f8-1a3c-4e5f-8a7b-9c0d1e2f3a4b",
  "customerId": "6f1c2a7e-3b9d-4e2a-9c1f-2d7b8e4a5c10",
  "url": "https://api.cliente-exemplo.com/webhooks/pedidos",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "previousSecretExpiresAt": null,
  "createdAt": "2026-05-20T14:03:11.204Z",
  "updatedAt": "2026-05-21T09:12:40.017Z"
}
```

#### FDD-CONTRATO-04 `DELETE /api/v1/webhooks/:id` (remover)

- Autorização: qualquer usuário autenticado.
- Efeito: remove a configuração; eventos pendentes e histórico de entregas saem em cascata; itens da DLQ são preservados como evidência.
- Status codes: `204`; `401 UNAUTHORIZED`; `404 WEBHOOK_NOT_FOUND`.

**Request**

```http
DELETE /api/v1/webhooks/b2e4d6f8-1a3c-4e5f-8a7b-9c0d1e2f3a4b HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response `204`:** sem corpo. **Response `404`:**

```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

#### FDD-CONTRATO-05 `POST /api/v1/webhooks/:id/rotate-secret` (rotacionar secret)

- Autorização: qualquer usuário autenticado ([09:21] Sofia).
- Status codes: `200`; `401 UNAUTHORIZED`; `404 WEBHOOK_NOT_FOUND`.

**Request**

```http
POST /api/v1/webhooks/b2e4d6f8-1a3c-4e5f-8a7b-9c0d1e2f3a4b/rotate-secret HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response `200`**

```json
{
  "id": "b2e4d6f8-1a3c-4e5f-8a7b-9c0d1e2f3a4b",
  "secret": "4a6c8e0b2d4f6a8c0e2b4d6f8a0c2e4b6d8f0a2c4e6b8d0f2a4c6e8b0d2f4a6c",
  "previousSecretExpiresAt": "2026-05-22T10:00:00.000Z"
}
```

#### FDD-CONTRATO-06 `GET /api/v1/webhooks/:id/deliveries` (histórico de entregas)

- Autorização: qualquer usuário autenticado.
- Retorna as **últimas 100** tentativas, mais recentes primeiro, com sucesso ou falha, payload, resposta e tempo de resposta ([09:34] Marcos).
- Status codes: `200`; `401 UNAUTHORIZED`; `404 WEBHOOK_NOT_FOUND`.

**Request**

```http
GET /api/v1/webhooks/b2e4d6f8-1a3c-4e5f-8a7b-9c0d1e2f3a4b/deliveries HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response `200`**

```json
{
  "data": [
    {
      "id": "0c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
      "eventId": "3d6f9a2c-5b8e-4f1a-9c3d-7e0a2b4c6d8f",
      "attempt": 2,
      "success": true,
      "responseStatus": 200,
      "responseBody": "{\"received\":true}",
      "durationMs": 184,
      "errorCode": null,
      "requestPayload": {
        "event_id": "3d6f9a2c-5b8e-4f1a-9c3d-7e0a2b4c6d8f",
        "event_type": "order.status_changed",
        "timestamp": "2026-05-21T09:15:02.331Z",
        "order_id": "a7c9e1b3-d5f7-4a9c-8e2b-4d6f8a0c2e4b",
        "order_number": "ORD-000123",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "6f1c2a7e-3b9d-4e2a-9c1f-2d7b8e4a5c10",
        "total_cents": 15900
      },
      "createdAt": "2026-05-21T09:16:04.902Z"
    },
    {
      "id": "9f8e7d6c-5b4a-4392-8170-6f5e4d3c2b1a",
      "eventId": "3d6f9a2c-5b8e-4f1a-9c3d-7e0a2b4c6d8f",
      "attempt": 1,
      "success": false,
      "responseStatus": null,
      "responseBody": null,
      "durationMs": 10000,
      "errorCode": "WEBHOOK_DELIVERY_TIMEOUT",
      "requestPayload": { "event_id": "3d6f9a2c-5b8e-4f1a-9c3d-7e0a2b4c6d8f" },
      "createdAt": "2026-05-21T09:15:04.120Z"
    }
  ]
}
```

(O `requestPayload` da segunda entrada foi abreviado neste exemplo; na resposta real ele é o payload completo.)

#### FDD-CONTRATO-07 `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (replay da DLQ)

- Autorização: `requireRole('ADMIN')` ([09:36] Larissa). Execução registrada em log e em `replayedById` ([09:36] Sofia).
- Status codes: `202` reenfileirado; `401 UNAUTHORIZED`; `403 FORBIDDEN`; `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`; `404 WEBHOOK_NOT_FOUND`; `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`; `422 WEBHOOK_INACTIVE`.

**Request** (JWT de usuário com role `ADMIN`)

```http
POST /api/v1/admin/webhooks/dead-letter/5e7a9c1b-3d5f-4b7a-9c1e-3f5a7b9d1c3e/replay HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response `202`**

```json
{
  "deadLetterId": "5e7a9c1b-3d5f-4b7a-9c1e-3f5a7b9d1c3e",
  "eventId": "3d6f9a2c-5b8e-4f1a-9c3d-7e0a2b4c6d8f",
  "webhookId": "b2e4d6f8-1a3c-4e5f-8a7b-9c0d1e2f3a4b",
  "outboxId": "e1f2a3b4-c5d6-4e7f-8a9b-0c1d2e3f4a5b",
  "status": "PENDING",
  "replayedAt": "2026-05-22T08:30:00.000Z",
  "replayedById": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d"
}
```

**Response `403`** (usuário `OPERATOR`)

```json
{ "error": { "code": "FORBIDDEN", "message": "Insufficient permissions" } }
```

### 6.2 FDD-CONTRATO-08 Webhook enviado ao cliente (outbound)

`POST {webhook.url}`

| Header | Valor | Semântica | Origem |
| --- | --- | --- | --- |
| `Content-Type` | `application/json` | Corpo em JSON UTF-8 | [09:44] Diego |
| `X-Event-Id` | UUID | Igual em todas as tentativas e replays; chave de deduplicação | [09:25] Diego |
| `X-Webhook-Id` | UUID | Qual cadastro gerou o envio | [09:44] Sofia |
| `X-Timestamp` | ISO 8601 do envio | Permite ao cliente detectar replay attack. Formato ISO 8601 é **Proposta do FDD**, alinhado ao `timestamp` do corpo | [09:44] Diego |
| `X-Signature` | `sha256=<hex>` | HMAC-SHA256 do corpo bruto com a secret do endpoint. Durante o grace period: `sha256=<hex_nova>,sha256=<hex_anterior>`. Formato **Proposta do FDD** (RFC-QE-02) | [09:20] Sofia; [09:21] Sofia |

**Corpo**

```json
{
  "event_id": "3d6f9a2c-5b8e-4f1a-9c3d-7e0a2b4c6d8f",
  "event_type": "order.status_changed",
  "timestamp": "2026-05-21T09:15:02.331Z",
  "order_id": "a7c9e1b3-d5f7-4a9c-8e2b-4d6f8a0c2e4b",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f1c2a7e-3b9d-4e2a-9c1f-2d7b8e4a5c10",
  "total_cents": 15900
}
```

Campos definidos em [09:43] Diego. `order_number` segue o formato `ORD-NNNNNN` gerado por `reserveOrderNumber` (`src/modules/orders/order.service.ts`). Itens não são enviados; o cliente consulta `GET /api/v1/orders/:id` se precisar ([09:43] Diego).

**Resposta esperada do cliente:** qualquer `2xx` em até 10 s é sucesso. O corpo da resposta é ignorado para fins de controle e guardado (até 4 KB) no histórico.

**Verificação do lado do cliente** (exemplo para o portal do desenvolvedor, [09:26] Marcos):

```ts
import { createHmac, timingSafeEqual } from 'node:crypto';

function isValid(rawBody: string, header: string, secret: string): boolean {
  const expected = `sha256=${createHmac('sha256', secret).update(rawBody).digest('hex')}`;
  return header.split(',').some((sig) =>
    sig.length === expected.length && timingSafeEqual(Buffer.from(sig), Buffer.from(expected)),
  );
}
```

### 6.3 FDD-CONTRATO-09 Contrato interno `publishWebhookEvent`

Arquivo: `src/modules/webhooks/webhook.publisher.ts` (novo).

```ts
import type { Order, OrderStatus, Prisma } from '@prisma/client';

export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: Pick<Order, 'id' | 'orderNumber' | 'customerId' | 'totalCents'>,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<{ eventId: string; enqueued: number } | null>;
```

- Recebe o `tx` da transação corrente; não abre transação própria ([09:41] Bruno, [09:41] Diego).
- Retorna `null` quando nenhum webhook assina `toStatus`.
- Não captura erros: qualquer falha precisa derrubar a transação de `changeStatus`.

---

## 7. Matriz de erros

Classes novas em `src/modules/webhooks/webhook.errors.ts` (novo), no mesmo formato de `InvalidStatusTransitionError` (`src/shared/errors/http-errors.ts`, linhas 45 a 53). Prefixo `WEBHOOK_` em todos os códigos do módulo ([09:28] Bruno, [09:29] Larissa).

| ID | Código | HTTP | Condição | Classe | Tratamento |
| --- | --- | --- | --- | --- | --- |
| FDD-ERRO-01 | `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente em PATCH, DELETE, rotate, deliveries ou replay | `WebhookNotFoundError extends AppError` | Resposta pelo error middleware. Estende `AppError` direto porque `NotFoundError` fixa o código `NOT_FOUND` |
| FDD-ERRO-02 | `WEBHOOK_INVALID_URL` | 400 | URL malformada ou não `https` | `WebhookInvalidUrlError extends BadRequestError` | Rejeita o cadastro ou a edição ([09:23] Sofia) |
| FDD-ERRO-03 | `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | `customerId` não existe | `WebhookCustomerNotFoundError extends AppError` | Rejeita o cadastro |
| FDD-ERRO-04 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Item da DLQ inexistente | `WebhookDeadLetterNotFoundError extends AppError` | Rejeita o replay |
| FDD-ERRO-05 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | Item da DLQ já reprocessado | `WebhookDeadLetterAlreadyReplayedError extends ConflictError` | Rejeita o replay; evita duplicar evento na outbox |
| FDD-ERRO-06 | `WEBHOOK_INACTIVE` | 422 | Replay para webhook inativo; no worker, evento de webhook desativado | `WebhookInactiveError extends UnprocessableEntityError` | API: rejeita. Worker: DLQ sem envio |
| FDD-ERRO-07 | `WEBHOOK_PAYLOAD_TOO_LARGE` | não se aplica (worker) | Corpo serializado acima de 64 KB | `WebhookPayloadTooLargeError extends AppError` | DLQ sem envio e sem retry; log `error` ([09:23] Sofia, [09:24] Larissa) |
| FDD-ERRO-08 | `WEBHOOK_SECRET_REQUIRED` | não se aplica (worker) | Webhook sem secret no momento de assinar (invariante violada; a secret é sempre gerada na criação) | `WebhookSecretRequiredError extends AppError` | DLQ sem envio; log `error`. Código citado como exemplo em [09:28] Bruno |
| FDD-ERRO-09 | `WEBHOOK_DELIVERY_TIMEOUT` | não se aplica (worker) | Sem resposta em 10 s | registrado em `webhook_deliveries.errorCode` | Retry conforme FDD-FLUXO-03 ([09:42] Diego) |
| FDD-ERRO-10 | `WEBHOOK_DELIVERY_HTTP_ERROR` | não se aplica (worker) | Resposta fora da faixa 2xx | registrado em `webhook_deliveries.errorCode` | Retry |
| FDD-ERRO-11 | `WEBHOOK_DELIVERY_NETWORK_ERROR` | não se aplica (worker) | DNS, conexão recusada, erro de TLS, redirect | registrado em `webhook_deliveries.errorCode` | Retry |
| FDD-ERRO-12 | `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` | não se aplica (worker) | 6a chamada falhou | `failureReason` da DLQ | DLQ ([09:15] Diego) |

**Erros genéricos reutilizados (fora da matriz `WEBHOOK_`).** Não pertencem ao módulo; já existem no projeto e são emitidos pelos middlewares atuais sem alteração.

| ID | Código existente | HTTP | Condição | Origem no código | Tratamento |
| --- | --- | --- | --- | --- | --- |
| FDD-ERRO-13 | `VALIDATION_ERROR` | 400 | Body, query ou params fora do schema Zod | `ValidationError` existente | Sem mudança ([09:29] Bruno) |
| FDD-ERRO-14 | `UNAUTHORIZED` | 401 | JWT ausente ou inválido | `UnauthorizedError` existente | Sem mudança |
| FDD-ERRO-15 | `FORBIDDEN` | 403 | Replay sem role ADMIN | `ForbiddenError` via `requireRole` | Sem mudança ([09:36] Sofia) |
| FDD-ERRO-16 | `INTERNAL_SERVER_ERROR` | 500 | Falha ao gravar na outbox dentro de `changeStatus` | erro do Prisma, tratado pelo fallback do error middleware | Rollback: o status do pedido não muda ([09:40] Bruno) |

---

## 8. Estratégias de resiliência

| ID | Estratégia | Parâmetro | Default | Origem |
| --- | --- | --- | --- | --- |
| FDD-RES-01 | Polling | `WEBHOOK_POLL_INTERVAL_MS` | 2000 | [09:09] Diego; [09:10] Larissa |
| FDD-RES-02 | Batch pequeno | `WEBHOOK_BATCH_SIZE` | 10 (**Proposta do FDD**) | [09:08] Diego |
| FDD-RES-03 | Timeout por chamada | `WEBHOOK_HTTP_TIMEOUT_MS` | 10000 | [09:42] Diego |
| FDD-RES-04 | Backoff exponencial | `WEBHOOK_RETRY_SCHEDULE` (constante, injetável nos testes) | 1m, 5m, 30m, 2h, 12h | [09:17] Larissa |
| FDD-RES-05 | Limite de payload | `WEBHOOK_MAX_PAYLOAD_BYTES` (constante) | 65536 | [09:24] Larissa |
| FDD-RES-06 | Grace period de rotação | `WEBHOOK_SECRET_GRACE_PERIOD_MS` (constante) | 86400000 (24 h) | [09:22] Sofia |
| FDD-RES-07 | Fallback | DLQ com replay manual | não se aplica | [09:18] Diego |
| FDD-RES-08 | Recuperação de eventos presos | `PROCESSING` volta para `PENDING` na subida | não se aplica | Derivado de [09:24] Diego (at-least-once) e [09:12] Diego (single-worker) |
| FDD-RES-09 | Shutdown gracioso | Ao receber `SIGINT`/`SIGTERM`, para de agendar ciclos, termina o envio em andamento, chama `prisma.$disconnect()` e sai, como em `src/server.ts` | não se aplica | [09:11] Larissa |
| FDD-RES-10 | Histórico limitado | Consulta retorna as últimas 100 entregas | 100 | [09:34] Marcos |
| FDD-RES-11 | Ordenação por pedido | Evento só é enviado se não houver evento mais antigo, não entregue, do mesmo `(webhookId, orderId)` | ligado | [09:12] Diego; [09:13] Larissa (proposta para RFC-QE-01) |
| FDD-RES-12 | Sem redirect | `redirect: 'manual'`; 3xx conta como falha | ligado (**Proposta do FDD**) | Derivado de [09:23] Sofia |

Não há circuit breaker: não foi discutido, e o backoff por evento já reduz a pressão sobre um cliente fora do ar. Rate limiting de saída está fora do escopo ([09:39] Larissa).

Os três primeiros parâmetros entram em `src/config/env.ts`, com os defaults acima, para que os testes possam reduzir intervalos. Os valores decididos na reunião (backoff, 64 KB, 24 h) ficam como constantes em `src/modules/webhooks/webhook.constants.ts` (novo), para não divergirem entre ambientes.

**Invariantes**

- **FDD-INV-01** Status do pedido mudou se, e somente se, as linhas da outbox foram gravadas (quando há webhook interessado).
- **FDD-INV-02** `eventId` e `payload` nunca mudam depois da inserção, inclusive no replay.
- **FDD-INV-03** Cada par (evento, webhook) está em exatamente um lugar: na outbox (pendente, em processamento, falho ou entregue) ou na DLQ.
- **FDD-INV-04** `attempts` nunca passa de 6.
- **FDD-INV-05** A secret nunca aparece em log nem em resposta, exceto na criação e na rotação.

---

## 9. Observabilidade

O projeto tem hoje apenas o logger Pino (`src/shared/logger/index.ts`), com saída JSON, timestamp ISO e campos base `service` e `env`. Não há biblioteca de métricas nem de tracing em `package.json`, e a reunião decidiu não adicionar nada novo ([09:29] Bruno). Por isso, nesta fase, **métricas são derivadas dos logs estruturados e das tabelas**, e o **tracing é feito por correlação de ids**. A adoção de um exporter (por exemplo Prometheus ou OpenTelemetry) não foi discutida e fica fora do escopo.

**Métricas**

| ID | Nome | Tipo | Labels | Fonte nesta fase | Uso |
| --- | --- | --- | --- | --- | --- |
| FDD-OBS-01 | `webhook_events_enqueued_total` | counter | `to_status` | log `webhook_event_enqueued` | Volume de eventos gerados |
| FDD-OBS-02 | `webhook_delivery_attempts_total` | counter | `result`, `error_code` | `webhook_deliveries` | Taxa de sucesso e tipos de falha |
| FDD-OBS-03 | `webhook_delivery_duration_ms` | histogram | `result` | `webhook_deliveries.durationMs` | Tempo de resposta dos clientes |
| FDD-OBS-04 | `webhook_end_to_end_latency_ms` | histogram | `attempt` | `deliveredAt - createdAt` da outbox | Valida a meta de 10 s ([09:02] Marcos) |
| FDD-OBS-05 | `webhook_outbox_backlog` | gauge | `status` | `COUNT(*)` por status no log de heartbeat | Acúmulo de eventos |
| FDD-OBS-06 | `webhook_outbox_oldest_pending_age_ms` | gauge | nenhum | `MIN(createdAt)` dos pendentes no heartbeat | Worker parado ou lento |
| FDD-OBS-07 | `webhook_dead_letter_total` | counter | `failure_reason` | log `webhook_event_dead_lettered` | Falhas definitivas |

**Logs** (Pino, JSON; worker com `logger.child({ component: 'webhook-worker' })`)

| ID | Mensagem | Nível | Campos |
| --- | --- | --- | --- |
| FDD-OBS-08 | `webhook_event_enqueued` | info | `eventId`, `orderId`, `customerId`, `fromStatus`, `toStatus`, `webhookCount` |
| FDD-OBS-09 | `webhook_delivery_succeeded` | info | `eventId`, `webhookId`, `orderId`, `attempt`, `statusCode`, `durationMs` |
| FDD-OBS-10 | `webhook_delivery_failed` | warn | `eventId`, `webhookId`, `orderId`, `attempt`, `statusCode`, `errorCode`, `durationMs`, `nextAttemptAt` |
| FDD-OBS-11 | `webhook_event_dead_lettered` | warn (error para `WEBHOOK_PAYLOAD_TOO_LARGE` e `WEBHOOK_SECRET_REQUIRED`) | `eventId`, `webhookId`, `orderId`, `attempts`, `failureReason` |
| FDD-OBS-12 | `webhook_dead_letter_replayed` | info | `deadLetterId`, `eventId`, `webhookId`, `adminUserId` ([09:36] Sofia) |
| FDD-OBS-13 | `webhook_secret_rotated` | info | `webhookId`, `previousSecretExpiresAt` |
| FDD-OBS-14 | `webhook_worker_started`, `webhook_worker_recovered`, `webhook_worker_heartbeat`, `webhook_worker_stopped` | info | `recoveredCount`; no heartbeat, `backlog` por status e `oldestPendingAgeMs` (a cada 30 s, **Proposta do FDD**) |

Proteção de dados:

- Adicionar `'*.secret'` e `'*.previousSecret'` à lista `redactPaths` de `src/shared/logger/index.ts`.
- Não logar o payload completo nem o corpo da resposta; eles ficam só em `webhook_deliveries`.

**Tracing** (correlação por ids)

- **FDD-OBS-15** `eventId` é o identificador de rastreio de ponta a ponta: aparece no log de enfileiramento, em toda tentativa, na DLQ, no replay e, via `X-Event-Id`, nos logs do próprio cliente.
- **FDD-OBS-16** Para ligar o evento à requisição que o originou, o log `http_request` de `src/middlewares/request-logger.middleware.ts` já registra `requestId` e o path `/api/v1/orders/:id/status`; o join é feito por `orderId` e horário. Se um tracer for adotado no futuro, os spans sugeridos são `webhook.publish` (dentro da transação de pedido), `webhook.worker.cycle`, `webhook.deliver` (span HTTP client) e `webhook.dead_letter`.

**Alertas mínimos** (**Proposta do FDD**, derivados das metas)

- `webhook_outbox_oldest_pending_age_ms` acima de 60 s: worker parado ou atrasado (a meta é 10 s).
- Ausência de `webhook_worker_heartbeat` por mais de 1 min.
- Qualquer novo `webhook_event_dead_lettered`: alguém precisa olhar a DLQ, já que não há aviso automático ao cliente nesta fase ([09:37] Larissa).

---

## 10. Integração com o sistema existente

| ID | Arquivo | Hoje | O que muda ou como é reutilizado |
| --- | --- | --- | --- |
| FDD-INT-01 | `src/modules/orders/order.service.ts` | `changeStatus` (linhas 126 a 179) abre `$transaction`, valida a transição, ajusta estoque, atualiza `orders` e grava `order_status_history` | Uma linha nova após o insert no histórico (linha 167): `await publishWebhookEvent(tx, order, from, to)`. Usa `tx`, `order` (linha 132), `from` e `to` (linhas 138 e 139). `create` e `delete` não mudam ([09:40] Bruno) |
| FDD-INT-02 | `src/modules/orders/order.status.ts` | Máquina de estados (`transitions`, `canTransition`) | Sem alteração. Os eventos só existem para transições aceitas por `canTransition`, porque a publicação vem depois da validação. Os valores de `events` são validados com `z.nativeEnum(OrderStatus)`, como em `src/modules/orders/order.schemas.ts` |
| FDD-INT-03 | `src/shared/errors/app-error.ts` | `AppError(message, statusCode, errorCode, details)` | Base de todas as classes `Webhook*Error` |
| FDD-INT-04 | `src/shared/errors/http-errors.ts` | `BadRequestError`, `ConflictError`, `UnprocessableEntityError`, `InvalidStatusTransitionError`, `InsufficientStockError` | Superclasses dos erros novos (FDD-ERRO-02, 05, 06), no mesmo padrão de `InvalidStatusTransitionError`. Sem alteração no arquivo |
| FDD-INT-05 | `src/middlewares/error.middleware.ts` | Trata `AppError` (linhas 15 a 24), `ZodError` e erros Prisma `P2002`/`P2025` | Sem alteração. Os erros `WEBHOOK_*` saem no formato padrão automaticamente ([09:29] Bruno) |
| FDD-INT-06 | `src/middlewares/auth.middleware.ts` | `authenticate` e `requireRole(...roles)` (linhas 49 a 61) | Router de webhooks usa `router.use(authenticate)`, como `src/modules/customers/customer.routes.ts`. Router admin usa `authenticate, requireRole('ADMIN')`, como `src/modules/users/user.routes.ts` ([09:36] Larissa) |
| FDD-INT-07 | `src/middlewares/validate.middleware.ts` | Converte qualquer `ZodError` em `ValidationError` com código `VALIDATION_ERROR` (linhas 26 a 32) | Usado para formato de body, params e query. Por causa dessa conversão, a regra de URL `https` (schema `webhookUrlSchema`) é aplicada também no service, que lança `WEBHOOK_INVALID_URL` |
| FDD-INT-08 | `src/routes/index.ts` | `buildApiRouter` registra auth, users, customers, products e orders | Adicionar `webhooks` e `adminWebhooks` ao tipo `Controllers` e `router.use('/webhooks', ...)` e `router.use('/admin/webhooks', ...)` |
| FDD-INT-09 | `src/app.ts` | `buildControllers` instancia repository, service e controller por módulo | Instanciar `WebhookRepository`, `WebhookService`, `WebhookController` e `WebhookAdminController` (novos) |
| FDD-INT-10 | `src/server.ts` | Entry point da API com `bootstrap` e handlers de `SIGINT`/`SIGTERM` (linhas 13 a 21) | Sem alteração; serve de molde para `src/worker.ts` (novo) ([09:11] Larissa) |
| FDD-INT-11 | `src/config/database.ts` | `createPrismaClient()` e singleton `prisma` | Worker importa o mesmo módulo no seu processo, o que cria a sua própria instância ([09:30] Bruno) |
| FDD-INT-12 | `src/config/env.ts` | `envSchema` com `DATABASE_URL`, `JWT_SECRET`, `LOG_LEVEL` etc. | Adicionar `WEBHOOK_POLL_INTERVAL_MS`, `WEBHOOK_BATCH_SIZE`, `WEBHOOK_HTTP_TIMEOUT_MS` com defaults |
| FDD-INT-13 | `src/shared/logger/index.ts` | Pino com `redactPaths` e `base: { service, env }` | Adicionar `'*.secret'` e `'*.previousSecret'` em `redactPaths`; worker usa `logger.child` |
| FDD-INT-14 | `src/shared/http/response.ts` | `paginated(data, page, pageSize, total)` | Usado na listagem de webhooks (FDD-CONTRATO-02) |
| FDD-INT-15 | `src/middlewares/request-logger.middleware.ts` | Gera `X-Request-Id` com `uuid` v4 | Mesmo import de `uuid` para o `eventId`; `requestId` usado na correlação (FDD-OBS-16) |
| FDD-INT-16 | `prisma/schema.prisma` | Models `Customer`, `Order`, `OrderStatusHistory` etc. | Novos models e enum da seção 4; relação inversa `webhooks` em `Customer`. Nova migration em `prisma/migrations/` |
| FDD-INT-17 | `package.json` | Scripts `dev`, `start`, `build`; Node `>=20` | Scripts `"worker": "tsx watch --env-file=.env src/worker.ts"` e `"worker:start": "node --env-file=.env dist/worker.js"`, apontando para o entry point `src/worker.ts` (novo). `tsconfig.build.json` já compila `src/**/*.ts`, então `dist/worker.js` sai no build atual. Nenhuma dependência nova: `fetch`, `AbortSignal.timeout` e `crypto` são nativos do Node 20 |
| FDD-INT-18 | `tests/setup.ts` e `tests/helpers/factories.ts` | `beforeEach` limpa as tabelas; factories `getTestApp`, `bootstrapAuthenticatedUser(role)`, `createTestCustomer` | Limpar `webhook_dead_letter` (sem FK) e demais tabelas novas no `beforeEach`; criar factory `createTestWebhook`; usar `bootstrapAuthenticatedUser('ADMIN')` nos testes de replay |

**Novos arquivos** (todos `(novo)`): `src/worker.ts`, `src/modules/webhooks/webhook.controller.ts`, `webhook.admin.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts`, `webhook.schemas.ts`, `webhook.errors.ts`, `webhook.constants.ts`, `webhook.publisher.ts`, `webhook.signer.ts`, `webhook.worker.ts`, e `tests/webhooks.test.ts`.

---

## 11. Dependências e compatibilidade

| Componente | Versão | Observações |
| --- | --- | --- |
| Node.js | `>=20` (`package.json`, `engines`) | `fetch`, `AbortSignal.timeout`, `crypto.createHmac`, `crypto.randomBytes` nativos |
| MySQL | 8.0 (`docker-compose.yml`) | Colunas `JSON`; sem `LISTEN/NOTIFY`, por isso polling ([09:09] Diego) |
| `@prisma/client` / `prisma` | 5.22.0 | `$transaction` interativa, `createMany`, `Prisma.TransactionClient` |
| `express` | 4.21.1 | Routers do módulo |
| `zod` | 3.23.8 | Schemas do módulo |
| `pino` | 9.5.0 | Logs do módulo e do worker |
| `uuid` | 11.0.3 | `eventId` |
| `jsonwebtoken` | 9.0.2 | Sem alteração; JWT do operador ([09:32] Bruno) |
| `vitest` / `supertest` | 2.1.4 / 7.0.0 | Testes do módulo |

**Garantias de compatibilidade**

- Nenhum endpoint existente muda de contrato. `PATCH /api/v1/orders/:id/status` mantém request e response; o único efeito novo é falhar com 500 se a gravação na outbox falhar.
- Payload versionado por `event_type`. Adicionar campos é compatível; remover ou renomear exige um novo `event_type` (**Proposta do FDD**).
- Os testes existentes (`tests/orders.test.ts`, `tests/auth.test.ts`) continuam passando sem alteração de asserções.

---

## 12. Critérios de aceite técnicos

- [ ] **FDD-CA-01** Teste de integração: `changeStatus` com webhook interessado grava exatamente uma linha de outbox por webhook, com `eventId` UUID e payload igual ao contrato FDD-CONTRATO-08.
- [ ] **FDD-CA-02** Forçando erro em `publishWebhookEvent`, o status do pedido, o histórico e o estoque permanecem inalterados.
- [ ] **FDD-CA-03** Sem webhook ativo que assine o status destino, nenhuma linha é gravada.
- [ ] **FDD-CA-04** Com o worker rodando e um servidor HTTPS de teste respondendo 200, o evento fica `DELIVERED` e o envio começa em até 2 s após o commit.
- [ ] **FDD-CA-05** O servidor de teste valida `X-Signature` com HMAC-SHA256 do corpo bruto; durante o grace period ambas as secrets validam; depois de 24 h só a nova valida.
- [ ] **FDD-CA-06** Servidor que demora mais de 10 s gera `WEBHOOK_DELIVERY_TIMEOUT` e `nextAttemptAt` igual a falha + 1 min.
- [ ] **FDD-CA-07** Com relógio controlado, os reenvios acontecem em +1m, +5m, +30m, +2h e +12h; a 6a falha remove a linha da outbox e cria o item na DLQ com `WEBHOOK_MAX_ATTEMPTS_EXCEEDED`.
- [ ] **FDD-CA-08** Replay por `ADMIN` recria o evento como `PENDING` com o mesmo `eventId`; `OPERATOR` recebe `403 FORBIDDEN`; segundo replay recebe `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`; o log registra `adminUserId`.
- [ ] **FDD-CA-09** Cadastro com URL `http` recebe `400 WEBHOOK_INVALID_URL`. A secret só aparece nas respostas de criação e rotação.
- [ ] **FDD-CA-10** `GET /webhooks/:id/deliveries` retorna no máximo 100 itens, do mais recente para o mais antigo.
- [ ] **FDD-CA-11** Payload acima de 64 KB nunca é enviado e vai para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`.
- [ ] **FDD-CA-12** Nenhuma linha de log contém o valor de uma secret.
- [ ] **FDD-CA-13** Matando o worker com evento `PROCESSING`, no restart o evento volta para `PENDING` e é entregue com o mesmo `X-Event-Id`.
- [ ] **FDD-CA-14** Dois eventos do mesmo pedido para o mesmo webhook, com o primeiro em retry: o segundo não é enviado antes do primeiro (se RFC-QE-01 for confirmado).
- [ ] **FDD-CA-15** `npm test` e `npm run lint` passam, incluindo os testes já existentes.
- [ ] **FDD-CA-16** Revisão de segurança da Sofia concluída antes do deploy ([09:46] Sofia).

---

## 13. Riscos e mitigação

### FDD-RISCO-01 Transação de `changeStatus` mais longa

- **Probabilidade:** baixa
- **Impacto:** médio. Mais tempo de lock nas linhas de `orders` e `products` em horário de pico.
- **Mitigação:**
  - Uma única consulta indexada por `(customerId, active)` e um único `createMany`.
  - Payload pequeno, sem itens ([09:43] Diego).
- **Plano de contingência:** medir a duração de `PATCH /orders/:id/status` no log `http_request` antes e depois do deploy.

### FDD-RISCO-02 Bloqueio em fila por pedido (head-of-line)

- **Probabilidade:** média
- **Impacto:** médio. Com FDD-RES-11, um evento em retry segura os eventos seguintes do mesmo pedido para o mesmo webhook por até cerca de 15 h.
- **Mitigação:**
  - O bloqueio vale só para o par `(webhookId, orderId)`; outros pedidos seguem.
  - Se o endpoint está fora, os eventos seguintes falhariam de qualquer forma.
- **Plano de contingência:** se a revisão de RFC-QE-01 decidir que ordenação não compensa, desligar a regra; o cliente ordena pelo `timestamp` do corpo.

### FDD-RISCO-03 Worker parado sem ninguém perceber

- **Probabilidade:** média
- **Impacto:** alto para a promessa de 10 s; nenhum evento é perdido.
- **Mitigação:**
  - Heartbeat e alerta de idade do evento pendente mais antigo (seção 9).
  - Recuperação de `PROCESSING` na subida (FDD-RES-08).
- **Plano de contingência:** reiniciar o worker; os eventos acumulados são entregues em ordem.

### FDD-RISCO-04 Secret exposta em log ou resposta

- **Probabilidade:** baixa
- **Impacto:** alto. Permite forjar webhooks para aquele cliente.
- **Mitigação:**
  - Redaction no Pino e teste FDD-CA-12.
  - Respostas sem secret, exceto criação e rotação.
  - Revisão de segurança da Sofia ([09:46] Sofia).
- **Plano de contingência:** rotação imediata da secret afetada ([09:21] Sofia).

### FDD-RISCO-05 Crescimento das tabelas `webhook_outbox` e `webhook_deliveries`

- **Probabilidade:** alta no médio prazo
- **Impacto:** médio. Consultas mais lentas e mais armazenamento.
- **Mitigação:**
  - Índices de status, `created_at` e `(webhookId, createdAt)`.
  - Consulta de histórico limitada a 100 itens.
- **Plano de contingência:** o arquivamento está fora do escopo desta feature ([09:08] Diego); se o volume apertar antes da fase seguinte, fazer limpeza manual combinada com o time de Plataforma.

### FDD-RISCO-06 URL de webhook apontando para a rede interna (SSRF)

- **Probabilidade:** baixa
- **Impacto:** alto. O worker faria `POST` para serviços internos.
- **Mitigação:**
  - Exigência de `https` e não seguir redirects (FDD-RES-12) reduzem o risco, mas não o eliminam.
  - **Não discutido na reunião**: levar para a revisão de segurança da Sofia ([09:46] Sofia) a decisão de bloquear IPs privados e `localhost`.
- **Plano de contingência:** desativar o webhook suspeito com `PATCH active: false`.
