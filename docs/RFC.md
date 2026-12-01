# RFC: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| Autor | Rafael Moraes, a partir da reunião técnica conduzida por Larissa (Tech Lead) |
| Status | Em revisão |
| Data | Reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição) |
| Revisores | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança) |
| Documentos relacionados | [PRD](PRD.md), [FDD](FDD.md), [ADRs](adrs/README.md), [Tracker](TRACKER.md) |

---

## 1. Resumo executivo (TL;DR)

Propomos notificar clientes B2B por **webhooks de saída** sempre que o status de um pedido mudar. O evento é gravado em uma tabela **outbox no MySQL, na mesma transação** do `changeStatus`, e entregue por um **worker em processo separado** que faz polling a cada **2 s**. A entrega é **at-least-once**, identificada por `X-Event-Id` e assinada com **HMAC-SHA256** usando uma secret por endpoint. Falhas são retentadas **5 vezes com backoff** (1m, 5m, 30m, 2h, 12h) e depois vão para uma **DLQ** com replay manual restrito a ADMIN. Nenhuma infraestrutura nova é necessária.

## 2. Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo pediram formalmente para saber, em tempo real, quando o status dos seus pedidos muda. Hoje eles fazem polling em `GET /orders`, o que deixa a integração lenta e cara; a Atlas sinalizou que pode migrar para um concorrente se a entrega não sair até o fim do trimestre ([09:00] Marcos). Para eles, "tempo real" é qualquer coisa **abaixo de 10 segundos** ([09:02] Marcos). O fluxo é só de saída ([09:02] Marcos).

O OMS não tem nenhum mecanismo de eventos ou notificação externa. A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), numa transação Prisma que valida a máquina de estados (`src/modules/orders/order.status.ts`), atualiza `orders`, grava `order_status_history` e mexe no estoque. Uma chamada HTTP ali dentro deixaria a mudança de status refém de cada cliente ([09:04] Bruno).

O problema técnico, portanto, é: **como publicar eventos de mudança de status de forma confiável, sem acoplar a API de pedidos aos endpoints dos clientes, sem infraestrutura nova e dentro de 10 segundos.**

## 3. Proposta técnica

### 3.1 Visão geral

```mermaid
flowchart LR
    API["API (src/server.ts)<br/>PATCH /orders/:id/status"] -->|"mesma transação"| DB[("MySQL<br/>orders + history<br/>+ webhook_outbox")]
    W["Worker (src/worker.ts, novo)<br/>polling 2 s"] -->|"lê pendentes"| DB
    W -->|"POST HTTPS assinado"| C["Endpoint do cliente"]
    W -->|"5 retries esgotados"| DLQ[("webhook_dead_letter")]
    ADM["ADMIN"] -->|"replay manual"| DLQ
```

- **RFC-PROP-01** Ao mudar o status, `changeStatus` chama `publishWebhookEvent(tx, order, fromStatus, toStatus)` dentro da transação existente. A função insere um evento por webhook ativo do cliente que assina aquele status; se nenhum assina, nada é inserido. Se a inserção falhar, a mudança de status inteira faz rollback ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)).
- **RFC-PROP-02** O payload é renderizado no momento da inserção (snapshot) e é enxuto: identificação do evento e do pedido, status de origem e destino, cliente e total, sem itens ([ADR-007](adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md)).
- **RFC-PROP-03** Um worker em processo próprio lê os eventos pendentes mais antigos a cada 2 s, em batch pequeno, assina e envia ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md)).
- **RFC-PROP-04** Sem resposta de sucesso em 10 s, o envio conta como falha e é retentado com backoff; esgotadas as tentativas, o evento vai para a DLQ ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)).
- **RFC-PROP-05** O módulo segue a estrutura e os padrões já existentes no projeto ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)).

### 3.2 Componentes e responsabilidades

| Componente | Responsabilidade |
| --- | --- |
| `publishWebhookEvent` | Filtrar webhooks interessados e gravar o snapshot na outbox com o `tx` recebido |
| `webhook_outbox` | Fila durável de eventos, com status e agenda de retentativa |
| Worker (`src/worker.ts`, novo) | Polling, assinatura, envio com timeout, retry e DLQ |
| `webhook_dead_letter` | Eventos que esgotaram as tentativas |
| Módulo `src/modules/webhooks/` (novo) | Configuração, rotação de secret, histórico de entregas e replay |

### 3.3 Garantias e limitações conhecidas

- **RFC-PROP-06 Atomicidade:** status mudou se, e somente se, o evento foi registrado ([09:40] Bruno).
- **RFC-PROP-07 Entrega at-least-once:** o cliente deduplica por `X-Event-Id` ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).
- **RFC-PROP-08 Autenticidade:** HMAC-SHA256 sobre o corpo, secret por endpoint, rotação com 24 h de convivência, URL obrigatoriamente `https` ([ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)).
- **RFC-PROP-09 Latência:** até 2 s de espera do polling mais o tempo de resposta do cliente, dentro da meta de 10 s ([09:10] Larissa).
- **RFC-LIM-01 Ordenação:** garantida apenas **por pedido e enquanto houver um único worker**; não há ordenação global ([09:13] Larissa).
- **RFC-LIM-02 Atraso máximo:** um evento pode levar até cerca de 15 h para ser entregue em caso de indisponibilidade do cliente ([09:17] Diego).

### 3.4 Interfaces expostas (visão nominal)

Contratos completos, payloads e erros estão no [FDD](FDD.md).

- **RFC-PROP-10** CRUD de configuração de webhook (criar, listar por cliente, editar, remover), para qualquer usuário autenticado ([09:33] Bruno, [09:37] Sofia).
- **RFC-PROP-11** Rotação de secret pelo cliente ([09:21] Sofia).
- **RFC-PROP-12** Histórico das últimas 100 entregas de um webhook ([09:34] Marcos).
- **RFC-PROP-13** Replay manual de item da DLQ, restrito a ADMIN e auditado ([09:36] Sofia).
- **RFC-PROP-14** O webhook de saída em si: `POST` JSON com os headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type` ([09:44] Diego, [09:44] Sofia).

## 4. Alternativas consideradas

### 4.1 RFC-ALT-01 Disparo síncrono dentro de `changeStatus`

- **Proposta:** fazer a chamada HTTP para o cliente no próprio fluxo de mudança de status.
- **Por que foi descartada (trade-off):** seria a solução com menor latência e menos peças, mas um cliente lento travaria a mudança de status de outros pedidos, e um cliente fora do ar não tem tratamento aceitável, porque não se dá rollback de mudança de status por causa disso ([09:04] Bruno). "Síncrono está fora de questão" ([09:06] Diego).

### 4.2 RFC-ALT-02 Redis Streams como fila

- **Proposta:** publicar os eventos em Redis Streams e consumir em um worker ([09:07] Larissa).
- **Por que foi descartada (trade-off):** daria mais throughput e menor latência, mas exige subir e operar infraestrutura nova; para um time pequeno, Redis Cluster "é overengineering" e a outbox no MySQL existente resolve ([09:07] Diego).

### 4.3 Outras alternativas descartadas

| ID | Alternativa | Trade-off que motivou o descarte | Origem | ADR |
| --- | --- | --- | --- | --- |
| RFC-ALT-03 | Trigger do MySQL para acordar o worker | MySQL não tem `LISTEN/NOTIFY`; trigger só executa SQL. Polling de 2 s já atende 10 s | [09:09] Diego | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| RFC-ALT-04 | Worker dentro do processo da API | Se a API reinicia, o worker para junto | [09:11] Diego | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| RFC-ALT-05 | Retry indefinido | Evento fica pendurado para sempre se o cliente sumir | [09:15] Diego | [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| RFC-ALT-06 | 3 tentativas | Esgota em cerca de 30 min; não cobre indisponibilidade de 2 h | [09:16] Diego | [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| RFC-ALT-07 | Falha marcada na própria outbox, sem DLQ | Polui a leitura da outbox; tabela separada serve de evidência | [09:18] Diego | [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| RFC-ALT-08 | Secret global da plataforma | Se vaza uma, vaza tudo | [09:21] Sofia | [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) |
| RFC-ALT-09 | Entrega exactly-once | Exige coordenação dos dois lados, muito mais complexo | [09:25] Diego | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| RFC-ALT-10 | Guardar só `order_id` e renderizar no envio | O evento descreveria um estado diferente do que o gerou | [09:52] Larissa | [ADR-007](adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md) |

## 5. Questões em aberto

### 5.1 Levantadas na reunião

| ID | Questão | Origem | Próximo passo |
| --- | --- | --- | --- |
| RFC-QA-01 | **Rate limiting de saída:** se um cliente tiver 50 pedidos mudando de status em um minuto, enviamos 50 chamadas? | [09:38] Diego; [09:39] Larissa | Fora do escopo. Observar volume por cliente em produção e decidir depois |
| RFC-QA-02 | **Escalar para mais de um worker** sem perder ordenação por pedido (particionar por `order_id` ou lock pessimista) | [09:13] Diego | Limitação conhecida; revisitar quando o throughput de um worker não bastar |
| RFC-QA-03 | **Endurecer a autorização** do CRUD de configuração, hoje aberto a qualquer usuário autenticado | [09:37] Sofia | Sofia propõe a regra em fase posterior |
| RFC-QA-04 | **Avisar o cliente quando o webhook dele falha** (ex: e-mail após 3 falhas seguidas) | [09:37] Marcos; [09:37] Larissa | Próxima fase, depois de medir o impacto |
| RFC-QA-05 | **Arquivamento** das linhas entregues da outbox ("30 dias ou assim") | [09:08] Diego | Fora do escopo desta feature; precisa de dono antes de a tabela crescer |

### 5.2 Pontos identificados na elaboração deste RFC

Lacunas que a reunião não cobriu. O [FDD](FDD.md) traz uma proposta para cada uma, a confirmar na sessão de revisão com Bruno e Diego ([09:50] Larissa) e na revisão de segurança ([09:46] Sofia).

| ID | Questão | Relacionado a | Proposta |
| --- | --- | --- | --- |
| RFC-QE-01 | Evento B de um pedido pode ultrapassar o evento A, que está em retry? | [09:12] Diego | Segurar B até A ser entregue ou ir para a DLQ |
| RFC-QE-02 | Formato do `X-Signature` no grace period, com duas secrets válidas | [09:21] Sofia | Duas assinaturas no mesmo header |
| RFC-QE-03 | Secret em repouso: o HMAC exige a secret original, não um hash | [09:46] Sofia | Decidir na revisão de segurança |
| RFC-QE-04 | `X-Timestamp` não é assinado (o HMAC cobre só o corpo) | [09:22] Sofia | Cliente usa o `timestamp` do corpo, que é assinado |
| RFC-QE-05 | Não há endpoint para listar a DLQ | [09:18] Diego | Consulta ao banco e logs nesta fase |
| RFC-QE-06 | 4xx do cliente é falha retentável? | [09:42] Diego | Todo não-2xx é retentável |
| RFC-QE-07 | Criação do pedido não passa por `changeStatus` e não gera evento | [09:40] Bruno | Manter |

## 6. Impacto e riscos

### 6.1 Impacto

- **Código:** uma chamada nova em `changeStatus`, rotas novas em `src/routes/index.ts`, script `npm run worker` em `package.json` e o entry point `src/worker.ts` (novo). Detalhes no [FDD](FDD.md), seção 10.
- **Banco:** uma migration Prisma com configuração, outbox, DLQ e histórico de entregas.
- **Operação:** um processo novo para implantar e monitorar; se ele parar, os eventos se acumulam sem perda.
- **API:** `PATCH /orders/:id/status` passa a falhar também se a gravação na outbox falhar, de propósito.

### 6.2 Riscos

| ID | Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| RFC-RISCO-01 | Três sprints contra o prazo de fim de novembro da Atlas | Média | Alto: perda da Atlas ([09:00] Marcos) | Escopo fechado; revisão de segurança já incluída ([09:47] Larissa) |
| RFC-RISCO-02 | Outbox cresce sem arquivamento | Alta no médio prazo | Médio | Índices em status e `created_at` ([09:08] Diego); dar dono à RFC-QA-05 |
| RFC-RISCO-03 | Worker único parado | Média | Médio: atraso, sem perda | Recuperação no restart e alerta de backlog |
| RFC-RISCO-04 | Cliente não deduplica | Média | Médio, no cliente | Portal do desenvolvedor ([09:26] Marcos) |
| RFC-RISCO-05 | Cliente vaza a secret ([09:22] Diego) | Média | Médio, um endpoint | Secret por endpoint e rotação ([09:21] Sofia) |

## 7. Decisões relacionadas

- [ADR-001: Padrão Outbox no MySQL, na mesma transação do `changeStatus`](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em processo separado, em polling de 2 segundos](adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003: Retry com backoff exponencial (5 tentativas) e DLQ em tabela separada](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-004: HMAC-SHA256 com secret por endpoint e rotação com grace period de 24 h](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005: Entrega at-least-once com `X-Event-Id`](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso máximo dos padrões existentes do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Payload enxuto, renderizado como snapshot na inserção](adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md)

## 8. Plano de entrega

**Três sprints**, com a revisão de segurança incluída no fim ([09:47] Larissa): outbox e DLQ (1 sprint), worker e retry (1 sprint), CRUD e histórico (0,5), integração no `order.service` e testes ponta a ponta (0,5), mais HMAC, schemas e validações ([09:46] Larissa). A Sofia precisa de pelo menos 2 dias úteis de revisão antes do deploy ([09:46] Sofia). A Atlas quer a entrega até o fim de novembro ([09:45] Marcos). Antes de codar, Larissa revisa este RFC e o FDD com Bruno e Diego ([09:50] Larissa).
