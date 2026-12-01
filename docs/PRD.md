# PRD: Order Management System (OMS) | Sistema de Webhooks de Notificação de Pedidos

Versão: 1.0
Data: reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
Responsável: Marcos (Product Manager), consolidado por Rafael Moraes
Documentos relacionados: [RFC](RFC.md), [FDD](FDD.md), [ADRs](adrs/README.md), [Tracker](TRACKER.md)

---

## 1. Resumo e contexto

Clientes B2B querem ser avisados automaticamente quando o status dos seus pedidos muda no OMS, em vez de consultar a plataforma de tempos em tempos. Esta feature cria **webhooks de saída**: o cliente cadastra uma URL HTTPS, escolhe quais status quer receber, e a plataforma envia uma notificação assinada a cada mudança de status de pedido, com retentativas automáticas e histórico de entregas.

O pedido veio formalmente de três clientes: **Atlas Comercial, MaxDistribuição e Nova Cargo** ([09:00] Marcos). O fluxo é só de saída: os clientes querem receber, não enviar ([09:02] Marcos).

Onde essa feature será implantada

- No OMS existente (Node.js, TypeScript, Express, Prisma, MySQL), como um novo módulo igual aos demais e um novo processo de worker que usa o mesmo banco ([09:27] Bruno, [09:11] Diego). Nenhuma infraestrutura nova ([09:07] Diego).

---

## 2. Problema e motivação

Problemas priorizados

- **PRD-PROB-01 Integração lenta e cara.** Hoje os clientes fazem polling em `GET /orders` para descobrir se algo mudou, o que deixa a integração lenta e cara para eles ([09:00] Marcos). Prioridade: alta.
- **PRD-PROB-02 Risco comercial.** A Atlas sinalizou que pode migrar para um concorrente se a entrega não acontecer até o fim do trimestre ([09:00] Marcos), e pediu a entrega para o fim de novembro ([09:45] Marcos). Prioridade: alta.
- **PRD-PROB-03 Ausência de mecanismo de notificação.** O OMS não tem eventos, filas nem notificação externa: a mudança de status termina em `src/modules/orders/order.service.ts` sem avisar ninguém fora da plataforma. Prioridade: alta.

---

## 3. Público-alvo e cenários de uso

Público-alvo

- **Clientes B2B integradores**, começando por Atlas Comercial, MaxDistribuição e Nova Cargo ([09:00] Marcos).
- **Usuários do OMS que representam o cliente**, que cadastram e mantêm os webhooks pela API com o JWT do sistema ([09:32] Marcos).
- **Administradores da plataforma** (role ADMIN), responsáveis por reprocessar entregas que falharam definitivamente ([09:36] Sofia).

Cenários de uso chave

- **PRD-CEN-01** O cliente só quer saber quando o pedido vira `SHIPPED` e `DELIVERED` e cadastra um webhook filtrando esses status ([09:33] Marcos).
- **PRD-CEN-02** O cliente fica duas horas fora do ar em manutenção planejada e recebe os eventos depois, sem intervenção ([09:16] Diego).
- **PRD-CEN-03** O cliente vazou a secret em log e pede uma nova, mantendo a antiga por 24 h enquanto atualiza os sistemas ([09:22] Diego, [09:21] Sofia).
- **PRD-CEN-04** O cliente quer ver as últimas entregas, com sucesso ou falha, payload, resposta e tempo de resposta ([09:34] Marcos).
- **PRD-CEN-05** O cliente com vários cadastros identifica qual deles gerou cada envio ([09:44] Sofia).
- **PRD-CEN-06** Um administrador reprocessa um evento que esgotou as tentativas ([09:18] Diego).

---

## 4. Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta |
| --- | --- | --- | --- |
| PRD-OBJ-01 | Notificar o cliente em "tempo real" | Tempo entre a mudança de status e a entrega bem-sucedida na primeira tentativa | **Abaixo de 10 segundos** ([09:02] Marcos); medido no p95 (percentil: hipótese a validar) |
| PRD-OBJ-02 | Atender os clientes que pediram a feature | Clientes solicitantes com webhook ativo recebendo eventos em produção | **3 de 3** (Atlas, MaxDistribuição, Nova Cargo) até o fim de novembro ([09:00] Marcos, [09:45] Marcos) |
| PRD-OBJ-03 | Nenhuma mudança de status perdida | Percentual de mudanças de status com webhook interessado que geram evento | **100%** ([09:40] Bruno) |
| PRD-OBJ-04 | Tolerar indisponibilidade do cliente | Janela coberta por retentativas automáticas | **Cerca de 15 horas** ([09:17] Diego) |
| PRD-OBJ-05 | Tirar os clientes do polling | Volume de chamadas a `GET /orders` dos três clientes | Queda em relação ao volume atual (hipótese a validar: a reunião não trouxe o volume atual nem uma meta de redução) ([09:00] Marcos) |

---

## 5. Escopo

### 5.1 Incluso

- Cadastro, listagem, edição e remoção de webhooks por cliente, com filtro por status.
- Envio automático e assinado a cada mudança de status de pedido.
- Rotação de secret com 24 h de convivência.
- Retentativas automáticas e fila de falhas definitivas (DLQ) com reprocessamento manual por ADMIN.
- Histórico das últimas 100 entregas por webhook.
- Documentação de integração no portal do desenvolvedor ([09:26] Marcos, [09:40] Marcos).

### 5.2 Fora de escopo

- **PRD-OOS-01** Avisar o cliente por e-mail quando o webhook dele falha. Adiado para a próxima fase, depois de medir o impacto ([09:37] Larissa).
- **PRD-OOS-02** Dashboard visual para o cliente ver os webhooks. Projeto separado do time de frontend; nesta fase, só endpoints ([09:40] Larissa).
- **PRD-OOS-03** Rate limiting de saída. Fica como "observar e decidir depois" ([09:39] Larissa).
- **PRD-OOS-04** Arquivamento das notificações já entregues (cerca de 30 dias). Fora do escopo desta feature ([09:08] Diego).
- **PRD-OOS-05** Webhooks de entrada (cliente enviando para a plataforma) ([09:02] Marcos).
- **PRD-OOS-06** Ordenação global de eventos e processamento por vários workers em paralelo ([09:13] Larissa).
- **PRD-OOS-07** Garantia de entrega exatamente uma vez (exactly-once) ([09:25] Diego).
- **PRD-OOS-08** Restringir o cadastro de webhooks a papéis específicos. Por enquanto, qualquer usuário autenticado ([09:37] Sofia).

---

## 6. Requisitos funcionais

### PRD-FR-01 Cadastrar webhook

O usuário cadastra um webhook para um cliente informando a URL e a lista de status que quer receber. A plataforma gera a secret e a devolve na criação.

**Fluxo principal**

- O usuário autenticado envia cliente, URL e lista de status.
- A plataforma valida os dados, gera a secret e salva o webhook como ativo.
- A resposta traz o webhook e a secret.

**Fluxos alternativos e exceções**

- O cliente é informado na requisição, não deduzido do login, porque o login é do usuário do OMS ([09:32] Larissa).

**Erros previstos**

- URL que não é HTTPS ou é inválida.
- Cliente inexistente.
- Lista de status vazia ou com status inexistente.

**Prioridade:** alta
(Origem: [09:31] Marcos; [09:32] Larissa)

---

### PRD-FR-02 Listar webhooks de um cliente

O usuário consulta todos os webhooks cadastrados para um cliente.

**Fluxo principal**

- O usuário informa o cliente.
- A plataforma devolve a lista paginada, sem expor as secrets.

**Fluxos alternativos e exceções**

- Cliente sem webhooks: lista vazia.

**Erros previstos**

- Cliente não informado.

**Prioridade:** alta
(Origem: [09:33] Bruno)

---

### PRD-FR-03 Editar webhook

O usuário altera URL, lista de status ou estado ativo de um webhook.

**Fluxo principal**

- O usuário envia os campos a alterar.
- A plataforma valida e salva.

**Fluxos alternativos e exceções**

- Desativar o webhook interrompe novos envios para ele.

**Erros previstos**

- Webhook inexistente.
- URL nova que não é HTTPS.

**Prioridade:** alta
(Origem: [09:33] Bruno)

---

### PRD-FR-04 Remover webhook

O usuário remove um webhook que não quer mais usar.

**Fluxo principal**

- O usuário pede a remoção.
- A plataforma remove o cadastro e para de enviar para ele.

**Erros previstos**

- Webhook inexistente.

**Prioridade:** média
(Origem: [09:33] Bruno)

---

### PRD-FR-05 Filtrar eventos por status

Cada webhook recebe apenas as mudanças para os status que escolheu.

**Fluxo principal**

- O pedido muda de status.
- A plataforma identifica os webhooks ativos do cliente que querem aquele status.
- Só esses webhooks recebem a notificação.

**Fluxos alternativos e exceções**

- Nenhum webhook quer aquele status: nenhuma notificação é gerada ([09:34] Bruno).

**Erros previstos**

- Não se aplica.

**Prioridade:** alta
(Origem: [09:33] Marcos; [09:34] Bruno)

---

### PRD-FR-06 Notificar mudança de status

A cada mudança de status de um pedido, a plataforma envia ao webhook um aviso com os dados essenciais do pedido.

**Fluxo principal**

- A mudança de status é confirmada e o aviso é registrado junto, de forma indivisível ([09:40] Bruno).
- A notificação é enviada em poucos segundos.
- O aviso traz identificador do evento, tipo `order.status_changed`, data e hora, pedido, número do pedido, status anterior e novo, cliente e valor total ([09:43] Diego).

**Fluxos alternativos e exceções**

- O aviso reflete o pedido no momento da mudança, mesmo que ele mude de novo antes do envio ([09:52] Larissa).
- Os itens do pedido não vão no aviso; o cliente consulta o pedido se precisar ([09:43] Diego).

**Erros previstos**

- Se não for possível registrar o aviso, a mudança de status também não acontece ([09:40] Bruno).
- Aviso acima de 64 KB não é enviado ([09:24] Larissa).

**Prioridade:** alta
(Origem: [09:00] Marcos; [09:40] Bruno; [09:43] Diego)

---

### PRD-FR-07 Assinar cada notificação

Toda notificação é assinada para o cliente confirmar que veio da plataforma e não foi alterada.

**Fluxo principal**

- A plataforma assina o conteúdo com a secret daquele webhook (HMAC-SHA256).
- A assinatura vai no cabeçalho `X-Signature`, junto com `X-Event-Id`, `X-Timestamp` e `X-Webhook-Id`.
- O cliente verifica a assinatura do lado dele.

**Fluxos alternativos e exceções**

- Durante as 24 h depois de uma rotação, a assinatura também é válida para a secret anterior.

**Erros previstos**

- Assinatura não confere no cliente: o cliente deve rejeitar a notificação.

**Prioridade:** alta
(Origem: [09:20] Sofia; [09:22] Sofia; [09:44] Diego; [09:44] Sofia)

---

### PRD-FR-08 Rotacionar secret

O cliente pede uma nova secret pela API, e a antiga continua valendo por 24 horas.

**Fluxo principal**

- O usuário pede a rotação.
- A plataforma gera a nova secret e a devolve.
- A antiga continua válida por 24 h e depois deixa de valer.

**Erros previstos**

- Webhook inexistente.

**Prioridade:** alta
(Origem: [09:21] Sofia; [09:22] Sofia)

---

### PRD-FR-09 Retentar automaticamente e isolar falhas definitivas

Se o cliente não responder com sucesso, a plataforma tenta de novo em intervalos crescentes e, esgotadas as tentativas, guarda a notificação em uma fila de falhas.

**Fluxo principal**

- Envio sem sucesso ou sem resposta em 10 segundos conta como falha ([09:42] Diego).
- A plataforma tenta de novo depois de 1 min, 5 min, 30 min, 2 h e 12 h ([09:17] Diego).
- Esgotadas as 5 tentativas, a notificação vai para a fila de falhas (DLQ) com o motivo e o horário ([09:18] Diego).

**Fluxos alternativos e exceções**

- Se o cliente voltar a responder durante as tentativas, a notificação é entregue normalmente.

**Erros previstos**

- Cliente fora do ar por mais de cerca de 15 horas: a notificação termina na DLQ.

**Prioridade:** alta
(Origem: [09:15] Diego; [09:17] Larissa; [09:18] Diego)

---

### PRD-FR-10 Reprocessar falha definitiva (replay)

Um administrador recoloca na fila de envio uma notificação que está na DLQ.

**Fluxo principal**

- O ADMIN pede o reprocessamento de um item da DLQ.
- A notificação volta para a fila de envio com o mesmo identificador.
- A plataforma registra quem fez o reprocessamento ([09:36] Sofia).

**Erros previstos**

- Usuário sem papel ADMIN: acesso negado ([09:36] Larissa).
- Item inexistente ou já reprocessado.

**Prioridade:** média
(Origem: [09:18] Diego; [09:35] Diego; [09:36] Sofia)

---

### PRD-FR-11 Consultar histórico de entregas

O cliente vê as últimas 100 notificações enviadas para um webhook.

**Fluxo principal**

- O usuário pede o histórico de um webhook.
- A plataforma devolve as últimas 100 tentativas, com sucesso ou falha, payload, resposta e tempo de resposta.

**Erros previstos**

- Webhook inexistente.

**Prioridade:** média
(Origem: [09:34] Marcos)

---

### PRD-FR-12 Identificar cada evento para deduplicação

Cada notificação carrega um identificador único do evento, que se repete em todas as tentativas, para o cliente descartar duplicatas.

**Fluxo principal**

- O evento recebe um identificador único quando é registrado.
- O identificador vai no cabeçalho `X-Event-Id` de toda tentativa e de todo reprocessamento.
- O cliente ignora identificadores que já processou.

**Fluxos alternativos e exceções**

- O cliente pode receber a mesma notificação mais de uma vez; isso é esperado (at-least-once) ([09:24] Diego).

**Prioridade:** alta
(Origem: [09:25] Diego; [09:26] Larissa)

---

## 7. Requisitos não funcionais

| ID | Categoria | Requisito | Origem |
| --- | --- | --- | --- |
| PRD-NFR-01 | Performance | Notificação entregue em menos de 10 s após a mudança de status, quando o cliente responde normalmente | [09:02] Marcos |
| PRD-NFR-02 | Performance | Espera máxima de 2 s até o início do envio, por causa do ciclo de verificação | [09:10] Larissa |
| PRD-NFR-03 | Performance | Cada envio espera no máximo 10 s pela resposta do cliente | [09:42] Diego |
| PRD-NFR-04 | Disponibilidade | Meta numérica de disponibilidade não definida na reunião. O envio roda em processo separado: reinício da API não interrompe as entregas, e queda do worker não perde eventos | [09:11] Diego |
| PRD-NFR-05 | Segurança | URL do webhook obrigatoriamente HTTPS | [09:23] Sofia |
| PRD-NFR-06 | Segurança | Assinatura HMAC-SHA256 com secret exclusiva por webhook, rotacionável com 24 h de convivência | [09:22] Sofia |
| PRD-NFR-07 | Segurança | Reprocessamento da DLQ restrito a ADMIN e auditado | [09:36] Sofia |
| PRD-NFR-08 | Segurança | Revisão de segurança de pelo menos 2 dias úteis antes do deploy | [09:46] Sofia |
| PRD-NFR-09 | Confiabilidade | Mudança de status e registro do evento acontecem juntos ou não acontecem | [09:40] Bruno |
| PRD-NFR-10 | Confiabilidade | Entrega at-least-once com identificador de evento | [09:26] Larissa |
| PRD-NFR-11 | Confiabilidade | Ordem dos eventos garantida por pedido enquanto houver um único worker; sem ordenação global | [09:13] Larissa |
| PRD-NFR-12 | Capacidade | Notificação limitada a 64 KB; acima disso, erro e não envio | [09:24] Larissa |
| PRD-NFR-13 | Observabilidade | Logs estruturados com o logger já usado no projeto (Pino), sem ferramenta nova | [09:29] Bruno |
| PRD-NFR-14 | Compatibilidade | Mesma stack, mesmo banco e mesmos padrões de código do projeto, sem infraestrutura nova | [09:30] Larissa; [09:07] Diego |

---

## 8. Decisões e trade-offs principais

| ID | Decisão | Justificativa | Trade-off | ADR |
| --- | --- | --- | --- | --- |
| PRD-DEC-01 | Outbox no MySQL, na mesma transação da mudança de status | Consistência total sem infraestrutura nova | Latência de alguns segundos em vez de imediata | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| PRD-DEC-02 | Worker separado lendo a cada 2 s | Atende 10 s, sobrevive a reinício da API | Um processo a mais para operar; um único worker | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| PRD-DEC-03 | 5 retentativas (1m a 12h) e DLQ | Cobre indisponibilidades de horas sem retentar para sempre | Notificação pode chegar até cerca de 15 h depois | [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| PRD-DEC-04 | HMAC-SHA256 com secret por webhook | Padrão de mercado; vazamento atinge só um endpoint | Gerenciar e rotacionar uma secret por endpoint | [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) |
| PRD-DEC-05 | At-least-once com `X-Event-Id` | Simples e sem perda; padrão de Stripe e GitHub | Cliente precisa deduplicar | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| PRD-DEC-06 | Reuso dos padrões do projeto | Consistência e velocidade | Herda limitações atuais (sem métricas nativas) | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |
| PRD-DEC-07 | Payload enxuto, fotografado no momento da mudança | Evento fiel ao que aconteceu e barato de reenviar | Cliente consulta o pedido para ver itens | [ADR-007](adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md) |

---

## 9. Dependências

### PRD-DEP-01 Organizacional: revisão de segurança

A Sofia precisa de pelo menos dois dias úteis para revisar o código de HMAC e de geração de secret antes do deploy; a revisão precisa ser agendada ([09:46] Sofia, [09:49] Sofia).

### PRD-DEP-02 Organizacional: portal do desenvolvedor

O Marcos documenta no portal como integrar via API, com destaque para a deduplicação por `X-Event-Id` ([09:26] Marcos, [09:40] Marcos).

### PRD-DEP-03 Externa: adaptação dos clientes

Cada cliente precisa expor um endpoint HTTPS, validar a assinatura HMAC-SHA256 e deduplicar por `X-Event-Id` ([09:20] Sofia, [09:25] Diego).

### PRD-DEP-04 Organizacional: prazo com a Atlas

O Marcos confirma com a Atlas o prazo de três sprints ([09:47] Marcos).

### PRD-DEP-05 Técnica: novo processo em produção

O ambiente precisa rodar o worker como processo próprio (`npm run worker`), além da API ([09:11] Larissa).

### PRD-DEP-06 Técnica: revisão do design

Sessão da Larissa com Bruno e Diego para revisar o design antes de começar a codar ([09:50] Larissa).

---

## 10. Riscos e mitigação

### PRD-RISCO-01 Atraso na entrega e perda da Atlas

- **Probabilidade:** média
- **Impacto:** alto. A Atlas pode migrar para um concorrente ([09:00] Marcos).
- **Mitigação:**
  - Escopo fechado na reunião, com itens adiados explícitos (seção 5).
  - Estimativa de três sprints já incluindo a revisão de segurança ([09:47] Larissa).
  - Prazo confirmado com a Atlas pelo Marcos ([09:47] Marcos).
- **Plano de contingência:** priorizar os requisitos de prioridade alta e entregar histórico e replay logo em seguida.

### PRD-RISCO-02 Cliente não trata duplicatas

- **Probabilidade:** média
- **Impacto:** médio. O cliente pode processar duas vezes a mesma mudança ([09:25] Sofia).
- **Mitigação:**
  - Documentação destacada no portal do desenvolvedor ([09:26] Marcos).
  - Identificador de evento estável em todas as tentativas.
- **Plano de contingência:** apoio do time aos clientes durante a integração.

### PRD-RISCO-03 Cliente fora do ar por mais de 15 horas sem perceber

- **Probabilidade:** baixa
- **Impacto:** médio. Notificações ficam paradas na DLQ e o cliente não é avisado automaticamente, porque o aviso por e-mail ficou para a próxima fase ([09:37] Larissa).
- **Mitigação:**
  - Monitoramento interno da DLQ.
  - Reprocessamento manual por ADMIN ([09:18] Diego).
- **Plano de contingência:** reavaliar o aviso por e-mail na próxima fase, com os dados medidos.

### PRD-RISCO-04 Volume alto de notificações para um mesmo cliente

- **Probabilidade:** média
- **Impacto:** médio. Muitos pedidos mudando de status ao mesmo tempo geram muitas chamadas ao cliente ([09:38] Diego).
- **Mitigação:**
  - Filtro por status reduz o volume ao que o cliente quer.
  - Observar o volume por cliente em produção ([09:39] Larissa).
- **Plano de contingência:** decidir sobre rate limiting de saída com os dados observados.

### PRD-RISCO-05 Vazamento de secret pelo cliente

- **Probabilidade:** média. Já aconteceu antes ([09:22] Diego).
- **Impacto:** médio. Terceiros poderiam forjar notificações para aquele endpoint.
- **Mitigação:**
  - Secret exclusiva por webhook ([09:21] Sofia).
  - Rotação com 24 h de convivência ([09:21] Sofia).
- **Plano de contingência:** rotação imediata pelo próprio cliente.

---

## 11. Critérios de aceitação

- [ ] **PRD-CA-01** Um webhook cadastrado com URL HTTPS e filtro `SHIPPED` recebe a notificação quando um pedido do cliente muda para `SHIPPED`, e não recebe quando muda para `PAID`.
- [ ] **PRD-CA-02** Um cadastro com URL `http` é recusado com erro de validação.
- [ ] **PRD-CA-03** Em ambiente de homologação, com o cliente respondendo normalmente, a notificação chega em menos de 10 segundos após a mudança de status.
- [ ] **PRD-CA-04** Se o registro do evento falhar, o status do pedido não muda.
- [ ] **PRD-CA-05** O cliente consegue validar a assinatura `X-Signature` com a secret recebida no cadastro.
- [ ] **PRD-CA-06** Depois de uma rotação, a secret anterior continua válida por 24 horas e deixa de valer depois disso.
- [ ] **PRD-CA-07** Com o cliente fora do ar, a plataforma retenta em 1 min, 5 min, 30 min, 2 h e 12 h e, depois disso, a notificação aparece na DLQ com motivo e horário.
- [ ] **PRD-CA-08** Um ADMIN consegue reprocessar um item da DLQ e o registro mostra quem fez; um usuário sem papel ADMIN recebe acesso negado.
- [ ] **PRD-CA-09** O histórico de um webhook mostra as últimas 100 tentativas com sucesso ou falha, payload, resposta e tempo de resposta.
- [ ] **PRD-CA-10** Todas as tentativas e reprocessamentos de um mesmo evento chegam com o mesmo `X-Event-Id`.
- [ ] **PRD-CA-11** A revisão de segurança da Sofia foi concluída antes do deploy.

---

## 12. Estratégia de testes e validação

Tipos de teste obrigatórios

- Testes unitários para assinatura HMAC, cálculo dos intervalos de retentativa, filtro por status e montagem do payload.
- Testes de integração, no mesmo padrão de `tests/orders.test.ts` (Vitest e Supertest), para o CRUD de webhooks, a gravação do evento junto com a mudança de status e as permissões do replay.
- Teste ponta a ponta do worker contra um servidor HTTPS de teste, cobrindo sucesso, timeout, retentativas e DLQ.
- Testes de segurança: URL `http` recusada, secret nunca exposta em logs ou listagens, replay negado a quem não é ADMIN.
- Revisão de segurança manual pela Sofia ([09:46] Sofia).

Estratégia de validação

- Critérios técnicos detalhados no [FDD](FDD.md), seção 12.
- Validação em homologação com os três clientes solicitantes antes da virada em produção (hipótese a validar: a reunião não definiu como a validação com os clientes acontece; Marcos ficou de atualizar os clientes, [09:49] Marcos).
