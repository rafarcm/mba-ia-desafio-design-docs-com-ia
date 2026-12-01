# Tracker de Rastreabilidade

Este tracker liga cada item registrado no pacote de design docs à sua origem: uma fala da reunião em `TRANSCRICAO.md` ou um arquivo real do código.
Ele existe para proteger a documentação contra alucinação: um item sem linha aqui, ou com uma localização que não existe, deve ser corrigido ou removido do documento.

Como ler:

- **ID** é o mesmo identificador usado no documento (ex: `PRD-FR-01`, `FDD-CONTRATO-03`). IDs com sufixo `-CTX`, `-ALT-NN`, `-TO` e `-REF` nos ADRs identificam contexto, alternativa, trade-off e referência de código de cada ADR.
- **Fonte** `TRANSCRICAO` aponta para `[hh:mm] Nome`; quando um item foi proposto e fechado em falas diferentes, as duas aparecem separadas por `;`.
- **Fonte** `CODIGO` aponta para um arquivo que existe hoje no repositório. Arquivos marcados como `(novo)` nos documentos nunca são usados como fonte.
- **Tipo** `Detalhe Derivado` marca propostas do FDD que a reunião não definiu; a localização aponta para a decisão da qual elas derivam.

Validado por script: todo timestamp foi conferido contra uma linha `[hh:mm] Nome:` da transcrição, todo caminho de código foi conferido no repositório e todo ID citado nos documentos tem linha nesta tabela.

## Resumo

| Métrica | Valor |
| --- | --- |
| Total de linhas | 307 |
| Linhas com Fonte `TRANSCRICAO` | 259 (84.4%) |
| Linhas com Fonte `CODIGO` | 48 (15.6%) |
| IDs citados nos documentos com linha no tracker | 244 de 244 (100%) |
| Itens órfãos (sem origem identificável) | 0 |

## Tabela de rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | `docs/PRD.md` | Contexto | Três clientes B2B (Atlas, MaxDistribuição, Nova Cargo) pediram notificação de mudança de status | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | `docs/PRD.md` | Restrição | Webhooks apenas de saída (plataforma para o cliente) | TRANSCRICAO | [09:02] Marcos; [09:03] Sofia |
| PRD-CTX-03 | `docs/PRD.md` | Contexto | Feature implantada no OMS existente como novo módulo e novo processo de worker | TRANSCRICAO | [09:27] Bruno; [09:11] Diego |
| PRD-PROB-01 | `docs/PRD.md` | Problema | Clientes fazem polling em GET /orders; integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-02 | `docs/PRD.md` | Problema | Risco de a Atlas migrar para concorrente; entrega pedida para fim de novembro | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos |
| PRD-PROB-03 | `docs/PRD.md` | Problema | OMS não tem mecanismo de notificação externa; mudança de status termina no service de pedidos | CODIGO | `src/modules/orders/order.service.ts` |
| PRD-CEN-01 | `docs/PRD.md` | Cenário de uso | Cliente filtra só SHIPPED e DELIVERED | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-02 | `docs/PRD.md` | Cenário de uso | Cliente fica 2 h fora em manutenção planejada e recebe depois | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-03 | `docs/PRD.md` | Cenário de uso | Cliente vazou secret e rotaciona mantendo a antiga por 24 h | TRANSCRICAO | [09:22] Diego; [09:21] Sofia |
| PRD-CEN-04 | `docs/PRD.md` | Cenário de uso | Cliente consulta últimas entregas com resultado, payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| PRD-CEN-05 | `docs/PRD.md` | Cenário de uso | Cliente com vários cadastros identifica a origem pelo X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| PRD-CEN-06 | `docs/PRD.md` | Cenário de uso | ADMIN reprocessa evento que esgotou tentativas | TRANSCRICAO | [09:18] Diego |
| PRD-OBJ-01 | `docs/PRD.md` | Objetivo / Métrica | Notificação em menos de 10 s (tempo real para o cliente) | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | `docs/PRD.md` | Objetivo / Métrica | 3 de 3 clientes solicitantes recebendo eventos até fim de novembro | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos |
| PRD-OBJ-03 | `docs/PRD.md` | Objetivo / Métrica | 100% das mudanças de status com webhook interessado geram evento | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-04 | `docs/PRD.md` | Objetivo / Métrica | Janela de retentativa de cerca de 15 h | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-05 | `docs/PRD.md` | Objetivo / Métrica | Reduzir polling em GET /orders (meta numérica não definida, hipótese) | TRANSCRICAO | [09:00] Marcos |
| PRD-OOS-01 | `docs/PRD.md` | Fora de Escopo | Aviso por e-mail quando webhook falha (próxima fase) | TRANSCRICAO | [09:37] Larissa |
| PRD-OOS-02 | `docs/PRD.md` | Fora de Escopo | Dashboard visual para o cliente (time de frontend) | TRANSCRICAO | [09:40] Larissa |
| PRD-OOS-03 | `docs/PRD.md` | Fora de Escopo | Rate limiting de saída (observar e decidir depois) | TRANSCRICAO | [09:39] Larissa |
| PRD-OOS-04 | `docs/PRD.md` | Fora de Escopo | Arquivamento de linhas entregues após cerca de 30 dias | TRANSCRICAO | [09:08] Diego |
| PRD-OOS-05 | `docs/PRD.md` | Fora de Escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| PRD-OOS-06 | `docs/PRD.md` | Fora de Escopo | Ordenação global e múltiplos workers | TRANSCRICAO | [09:13] Larissa |
| PRD-OOS-07 | `docs/PRD.md` | Fora de Escopo | Entrega exactly-once | TRANSCRICAO | [09:25] Diego |
| PRD-OOS-08 | `docs/PRD.md` | Fora de Escopo | Restrição de papéis no CRUD de webhooks (endurecer depois) | TRANSCRICAO | [09:37] Sofia |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook com url e lista de status; secret gerada pela plataforma e devolvida | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Listar webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Editar webhook (PATCH) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Remover webhook (DELETE) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Filtro de eventos por status aplicado na inserção | TRANSCRICAO | [09:33] Marcos; [09:34] Bruno |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Notificar cada mudança de status com payload enxuto | TRANSCRICAO | [09:40] Bruno; [09:43] Diego |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Assinar cada envio com HMAC-SHA256 e headers X-* | TRANSCRICAO | [09:20] Sofia; [09:44] Diego |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Rotacionar secret com 24 h de convivência | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Retentar 5 vezes com backoff e mover para DLQ | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Replay manual da DLQ por ADMIN, auditado | TRANSCRICAO | [09:35] Diego; [09:36] Sofia |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Identificador único do evento (X-Event-Id) para deduplicação | TRANSCRICAO | [09:25] Diego; [09:26] Larissa |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Entrega em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Espera máxima de 2 s pelo polling | TRANSCRICAO | [09:10] Larissa |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Timeout de 10 s por envio | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | Worker em processo separado; reinício da API não interrompe entregas | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | URL obrigatoriamente HTTPS | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-06 | `docs/PRD.md` | Requisito Não Funcional | HMAC-SHA256, secret por webhook, rotação 24 h | TRANSCRICAO | [09:22] Sofia |
| PRD-NFR-07 | `docs/PRD.md` | Requisito Não Funcional | Replay restrito a ADMIN e auditado | TRANSCRICAO | [09:36] Sofia |
| PRD-NFR-08 | `docs/PRD.md` | Requisito Não Funcional | Revisão de segurança de 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-NFR-09 | `docs/PRD.md` | Requisito Não Funcional | Atomicidade entre mudança de status e evento | TRANSCRICAO | [09:40] Bruno |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Entrega at-least-once | TRANSCRICAO | [09:26] Larissa |
| PRD-NFR-11 | `docs/PRD.md` | Requisito Não Funcional | Ordenação só por pedido e com único worker | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-12 | `docs/PRD.md` | Requisito Não Funcional | Limite de 64 KB com erro, sem truncar | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-13 | `docs/PRD.md` | Requisito Não Funcional | Logs estruturados com Pino, sem ferramenta nova | TRANSCRICAO | [09:29] Bruno |
| PRD-NFR-14 | `docs/PRD.md` | Requisito Não Funcional | Mesma stack e padrões, sem infraestrutura nova | TRANSCRICAO | [09:30] Larissa; [09:07] Diego |
| PRD-DEC-01 | `docs/PRD.md` | Decisão | Outbox no MySQL na transação de mudança de status | TRANSCRICAO | [09:08] Larissa |
| PRD-DEC-02 | `docs/PRD.md` | Decisão | Worker separado em polling de 2 s | TRANSCRICAO | [09:10] Larissa |
| PRD-DEC-03 | `docs/PRD.md` | Decisão | 5 tentativas 1m/5m/30m/2h/12h e DLQ | TRANSCRICAO | [09:17] Larissa |
| PRD-DEC-04 | `docs/PRD.md` | Decisão | HMAC-SHA256 com secret por webhook | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-05 | `docs/PRD.md` | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| PRD-DEC-06 | `docs/PRD.md` | Decisão | Reuso dos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-07 | `docs/PRD.md` | Decisão | Payload enxuto renderizado como snapshot | TRANSCRICAO | [09:52] Bruno |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Revisão de segurança da Sofia agendada antes do deploy | TRANSCRICAO | [09:46] Sofia; [09:49] Sofia |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | Documentação no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Clientes expõem HTTPS, validam HMAC e deduplicam | TRANSCRICAO | [09:20] Sofia; [09:25] Diego |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Confirmação do prazo com a Atlas | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-05 | `docs/PRD.md` | Dependência | Ambiente roda o worker como processo próprio (npm run worker) | TRANSCRICAO | [09:11] Larissa |
| PRD-DEP-06 | `docs/PRD.md` | Dependência | Sessão de revisão do design com Bruno e Diego | TRANSCRICAO | [09:50] Larissa |
| PRD-RISCO-01 | `docs/PRD.md` | Risco | Atraso e perda da Atlas | TRANSCRICAO | [09:00] Marcos; [09:47] Larissa |
| PRD-RISCO-02 | `docs/PRD.md` | Risco | Cliente não trata duplicatas | TRANSCRICAO | [09:25] Sofia |
| PRD-RISCO-03 | `docs/PRD.md` | Risco | Cliente fora por mais de 15 h sem aviso automático | TRANSCRICAO | [09:37] Larissa |
| PRD-RISCO-04 | `docs/PRD.md` | Risco | Volume alto de notificações para um cliente | TRANSCRICAO | [09:38] Diego |
| PRD-RISCO-05 | `docs/PRD.md` | Risco | Vazamento de secret pelo cliente | TRANSCRICAO | [09:22] Diego |
| PRD-CA-01 | `docs/PRD.md` | Critério de Aceite | Filtro por status respeitado na entrega | TRANSCRICAO | [09:33] Marcos |
| PRD-CA-02 | `docs/PRD.md` | Critério de Aceite | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-03 | `docs/PRD.md` | Critério de Aceite | Entrega em menos de 10 s em homologação | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-04 | `docs/PRD.md` | Critério de Aceite | Falha no registro do evento impede a mudança de status | TRANSCRICAO | [09:40] Bruno |
| PRD-CA-05 | `docs/PRD.md` | Critério de Aceite | Cliente valida X-Signature | TRANSCRICAO | [09:20] Sofia |
| PRD-CA-06 | `docs/PRD.md` | Critério de Aceite | Secret anterior válida por 24 h após rotação | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-07 | `docs/PRD.md` | Critério de Aceite | Retentativas nos intervalos decididos e DLQ ao final | TRANSCRICAO | [09:17] Larissa |
| PRD-CA-08 | `docs/PRD.md` | Critério de Aceite | Replay só por ADMIN, com registro de quem fez | TRANSCRICAO | [09:36] Sofia |
| PRD-CA-09 | `docs/PRD.md` | Critério de Aceite | Histórico com 100 últimas tentativas | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-10 | `docs/PRD.md` | Critério de Aceite | Mesmo X-Event-Id em retries e replays | TRANSCRICAO | [09:25] Diego |
| PRD-CA-11 | `docs/PRD.md` | Critério de Aceite | Revisão de segurança concluída antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-TEST-01 | `docs/PRD.md` | Estratégia de Teste | Testes de integração no padrão Vitest + Supertest existente | CODIGO | `tests/orders.test.ts` |
| PRD-TEST-02 | `docs/PRD.md` | Estratégia de Teste | Revisão de segurança manual de HMAC e geração de secret | TRANSCRICAO | [09:46] Sofia |
| RFC-META-01 | `docs/RFC.md` | Contexto | Revisores: os cinco participantes; Larissa abre o doc de design | TRANSCRICAO | [09:50] Larissa |
| RFC-CTX-01 | `docs/RFC.md` | Contexto | Transação de changeStatus atualiza orders, grava history e mexe em estoque | CODIGO | `src/modules/orders/order.service.ts` |
| RFC-CTX-02 | `docs/RFC.md` | Contexto | Máquina de estados valida transições antes da mudança | CODIGO | `src/modules/orders/order.status.ts` |
| RFC-PROP-01 | `docs/RFC.md` | Decisão | publishWebhookEvent(tx, ...) dentro da transação; rollback se falhar | TRANSCRICAO | [09:41] Bruno; [09:40] Bruno |
| RFC-PROP-02 | `docs/RFC.md` | Decisão | Payload snapshot e enxuto, sem itens | TRANSCRICAO | [09:52] Larissa; [09:43] Diego |
| RFC-PROP-03 | `docs/RFC.md` | Decisão | Worker próprio em polling de 2 s com batch pequeno | TRANSCRICAO | [09:09] Diego; [09:08] Diego |
| RFC-PROP-04 | `docs/RFC.md` | Decisão | Timeout de 10 s, retry com backoff e DLQ | TRANSCRICAO | [09:42] Diego; [09:17] Larissa |
| RFC-PROP-05 | `docs/RFC.md` | Decisão | Módulo segue padrões existentes | TRANSCRICAO | [09:30] Larissa |
| RFC-PROP-06 | `docs/RFC.md` | Restrição | Atomicidade status/evento | TRANSCRICAO | [09:40] Bruno |
| RFC-PROP-07 | `docs/RFC.md` | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| RFC-PROP-08 | `docs/RFC.md` | Decisão | HMAC-SHA256, secret por endpoint, rotação 24 h, https | TRANSCRICAO | [09:22] Sofia; [09:23] Sofia |
| RFC-PROP-09 | `docs/RFC.md` | Requisito Não Funcional | Latência de até 2 s de polling dentro da meta de 10 s | TRANSCRICAO | [09:10] Larissa |
| RFC-PROP-10 | `docs/RFC.md` | Contrato | CRUD de configuração para qualquer usuário autenticado | TRANSCRICAO | [09:33] Bruno; [09:37] Sofia |
| RFC-PROP-11 | `docs/RFC.md` | Contrato | Rotação de secret pelo cliente | TRANSCRICAO | [09:21] Sofia |
| RFC-PROP-12 | `docs/RFC.md` | Contrato | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| RFC-PROP-13 | `docs/RFC.md` | Contrato | Replay da DLQ restrito a ADMIN e auditado | TRANSCRICAO | [09:36] Sofia |
| RFC-PROP-14 | `docs/RFC.md` | Contrato | Webhook de saída com X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id | TRANSCRICAO | [09:44] Diego; [09:44] Sofia |
| RFC-LIM-01 | `docs/RFC.md` | Limitação Conhecida | Ordenação só por pedido e com único worker | TRANSCRICAO | [09:13] Larissa |
| RFC-LIM-02 | `docs/RFC.md` | Limitação Conhecida | Entrega pode atrasar até cerca de 15 h | TRANSCRICAO | [09:17] Diego |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa Descartada | Disparo síncrono no changeStatus: cliente lento trava pedidos | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa Descartada | Redis Streams: infraestrutura nova, overengineering para time pequeno | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa Descartada | Trigger MySQL: não notifica processo externo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa Descartada | Worker no processo da API: para junto com a API | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa Descartada | Retry indefinido: evento pendurado para sempre | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-06 | `docs/RFC.md` | Alternativa Descartada | 3 tentativas: não cobre indisponibilidade de 2 h | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-07 | `docs/RFC.md` | Alternativa Descartada | Falha marcada na outbox sem DLQ separada | TRANSCRICAO | [09:18] Diego |
| RFC-ALT-08 | `docs/RFC.md` | Alternativa Descartada | Secret global: se vaza uma, vaza tudo | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-09 | `docs/RFC.md` | Alternativa Descartada | Exactly-once: coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-10 | `docs/RFC.md` | Alternativa Descartada | Renderizar no envio em vez de snapshot | TRANSCRICAO | [09:51] Bruno; [09:52] Larissa |
| RFC-QA-01 | `docs/RFC.md` | Questão em Aberto | Rate limiting de saída | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| RFC-QA-02 | `docs/RFC.md` | Questão em Aberto | Escalar para múltiplos workers (partição por order_id ou lock) | TRANSCRICAO | [09:13] Diego |
| RFC-QA-03 | `docs/RFC.md` | Questão em Aberto | Endurecer autorização do CRUD | TRANSCRICAO | [09:37] Sofia |
| RFC-QA-04 | `docs/RFC.md` | Questão em Aberto | Aviso ao cliente quando o webhook falha (e-mail) | TRANSCRICAO | [09:37] Marcos; [09:37] Larissa |
| RFC-QA-05 | `docs/RFC.md` | Questão em Aberto | Arquivamento de linhas entregues | TRANSCRICAO | [09:08] Diego |
| RFC-QE-01 | `docs/RFC.md` | Questão em Aberto | Interação entre retry e ordenação por pedido (elaboração) | TRANSCRICAO | [09:12] Diego; [09:17] Larissa |
| RFC-QE-02 | `docs/RFC.md` | Questão em Aberto | Formato do X-Signature no grace period (elaboração) | TRANSCRICAO | [09:21] Sofia |
| RFC-QE-03 | `docs/RFC.md` | Questão em Aberto | Armazenamento da secret em repouso (elaboração) | TRANSCRICAO | [09:46] Sofia |
| RFC-QE-04 | `docs/RFC.md` | Questão em Aberto | X-Timestamp fora da assinatura (elaboração) | TRANSCRICAO | [09:22] Sofia; [09:44] Diego |
| RFC-QE-05 | `docs/RFC.md` | Questão em Aberto | Sem endpoint de listagem da DLQ (elaboração) | TRANSCRICAO | [09:18] Diego |
| RFC-QE-06 | `docs/RFC.md` | Questão em Aberto | Quais respostas são falha retentável (elaboração) | TRANSCRICAO | [09:42] Diego |
| RFC-QE-07 | `docs/RFC.md` | Questão em Aberto | Criação do pedido não passa por changeStatus e não gera evento (elaboração) | TRANSCRICAO | [09:40] Bruno |
| RFC-IMP-01 | `docs/RFC.md` | Impacto | Novas rotas registradas no router da API | CODIGO | `src/routes/index.ts` |
| RFC-IMP-02 | `docs/RFC.md` | Impacto | Novo script npm run worker | CODIGO | `package.json` |
| RFC-RISCO-01 | `docs/RFC.md` | Risco | Prazo de 3 sprints contra fim de novembro | TRANSCRICAO | [09:45] Marcos; [09:47] Larissa |
| RFC-RISCO-02 | `docs/RFC.md` | Risco | Crescimento da outbox sem arquivamento | TRANSCRICAO | [09:08] Diego |
| RFC-RISCO-03 | `docs/RFC.md` | Risco | Worker único parado | TRANSCRICAO | [09:12] Diego |
| RFC-RISCO-04 | `docs/RFC.md` | Risco | Cliente não deduplica | TRANSCRICAO | [09:26] Marcos |
| RFC-RISCO-05 | `docs/RFC.md` | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego |
| RFC-PLANO-01 | `docs/RFC.md` | Restrição | Estimativa de três sprints com revisão de segurança incluída | TRANSCRICAO | [09:46] Larissa; [09:47] Larissa |
| RFC-PLANO-02 | `docs/RFC.md` | Restrição | Revisão de segurança de pelo menos 2 dias úteis | TRANSCRICAO | [09:46] Sofia |
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Outbox no MySQL na mesma transação do changeStatus | TRANSCRICAO | [09:06] Diego; [09:08] Larissa |
| ADR-001-CTX | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | changeStatus usa $transaction com orders, history e estoque | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-001-ALT-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa Descartada | HTTP síncrono no changeStatus | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa Descartada | Redis Streams | TRANSCRICAO | [09:07] Diego |
| ADR-001-TO | `docs/adrs/ADR-001-outbox-no-mysql.md` | Trade-off | Consistência e zero infra nova em troca de latência de polling e crescimento da tabela | TRANSCRICAO | [09:07] Diego; [09:08] Diego |
| ADR-002 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Worker separado (src/worker.ts, novo) em polling de 2 s, single-worker | TRANSCRICAO | [09:10] Larissa; [09:11] Larissa |
| ADR-002-CTX | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | Entry point único hoje, com shutdown que desconecta o Prisma | CODIGO | `src/server.ts` |
| ADR-002-ALT-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa Descartada | Trigger MySQL para acordar o worker | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| ADR-002-ALT-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa Descartada | Worker no processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa Descartada | Múltiplos workers (adiado) | TRANSCRICAO | [09:13] Diego |
| ADR-002-TO | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Trade-off | Simplicidade e ordenação por pedido em troca de reatividade e escala | TRANSCRICAO | [09:13] Larissa |
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Decisão | 5 tentativas 1m/5m/30m/2h/12h, DLQ em tabela separada, replay ADMIN | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-003-ALT-01 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Alternativa Descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-02 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Alternativa Descartada | 3 tentativas | TRANSCRICAO | [09:16] Bruno; [09:16] Diego |
| ADR-003-ALT-03 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Alternativa Descartada | Status failed na própria outbox | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-003-TO | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Trade-off | Atraso de até 15 h e operação manual da DLQ em troca de tolerância a indisponibilidade | TRANSCRICAO | [09:17] Marcos |
| ADR-003-REF | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Integração | Replay protegido pelo requireRole existente | CODIGO | `src/middlewares/auth.middleware.ts` |
| ADR-004 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | HMAC-SHA256 sobre o corpo, secret por endpoint, rotação 24 h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-ALT-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Alternativa Descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-02 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Alternativa Descartada | Troca de secret sem grace period (plausível) | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-03 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Alternativa Descartada | Confiar só no TLS, sem assinatura (plausível) | TRANSCRICAO | [09:19] Sofia |
| ADR-004-TO | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | Gerenciar uma secret por endpoint em troca de isolamento de vazamentos | TRANSCRICAO | [09:22] Diego |
| ADR-004-REF | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Integração | Lista redactPaths do logger precisa mascarar secrets | CODIGO | `src/shared/logger/index.ts` |
| ADR-005 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | At-least-once com X-Event-Id (UUID gerado na outbox) | TRANSCRICAO | [09:24] Diego; [09:25] Diego; [09:26] Larissa |
| ADR-005-ALT-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa Descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-005-ALT-02 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa Descartada | At-most-once (plausível), contradiz o retry | TRANSCRICAO | [09:15] Diego |
| ADR-005-TO | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Trade-off | Cliente deduplica em troca de implementação simples sem perda | TRANSCRICAO | [09:25] Sofia; [09:26] Marcos |
| ADR-005-REF | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Integração | UUID com a biblioteca uuid já usada para X-Request-Id | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Reuso máximo: módulo, AppError, Pino, error middleware, Zod, WEBHOOK_ | TRANSCRICAO | [09:30] Larissa |
| ADR-006-CTX-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Classe base AppError com statusCode, errorCode e details | CODIGO | `src/shared/errors/app-error.ts` |
| ADR-006-CTX-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Erros específicos com código SCREAMING_SNAKE_CASE | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-006-CTX-03 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Error middleware trata AppError, ZodError e Prisma | CODIGO | `src/middlewares/error.middleware.ts` |
| ADR-006-CTX-04 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | validate converte ZodError em VALIDATION_ERROR | CODIGO | `src/middlewares/validate.middleware.ts` |
| ADR-006-ALT-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa Descartada | Injetar WebhookRepository no OrderService | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| ADR-006-ALT-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa Descartada | Infraestrutura própria de logger e erros | TRANSCRICAO | [09:29] Bruno |
| ADR-006-ALT-03 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa Descartada | Compartilhar PrismaClient entre API e worker | TRANSCRICAO | [09:30] Bruno |
| ADR-006-TO | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Trade-off | Herdar limitações dos padrões em troca de consistência e velocidade | TRANSCRICAO | [09:29] Bruno |
| ADR-007 | `docs/adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md` | Decisão | Payload enxuto como snapshot na inserção; headers; limite 64 KB | TRANSCRICAO | [09:52] Larissa; [09:43] Diego |
| ADR-007-CTX | `docs/adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md` | Contexto | Model Order tem orderNumber, customerId, totalCents; itens em OrderItem | CODIGO | `prisma/schema.prisma` |
| ADR-007-ALT-01 | `docs/adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md` | Alternativa Descartada | Guardar só order_id e renderizar no envio | TRANSCRICAO | [09:51] Bruno; [09:52] Larissa |
| ADR-007-ALT-02 | `docs/adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md` | Alternativa Descartada | Incluir itens do pedido | TRANSCRICAO | [09:43] Diego |
| ADR-007-ALT-03 | `docs/adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md` | Alternativa Descartada | Truncar eventos acima do limite | TRANSCRICAO | [09:23] Sofia |
| ADR-007-TO | `docs/adrs/ADR-007-payload-enxuto-com-snapshot-na-insercao.md` | Trade-off | Mais armazenamento por linha em troca de eventos imutáveis | TRANSCRICAO | [09:52] Diego |
| FDD-OBJ-01 | `docs/FDD.md` | Objetivo Técnico | Atomicidade status/evento | TRANSCRICAO | [09:40] Bruno |
| FDD-OBJ-02 | `docs/FDD.md` | Objetivo Técnico | Envio em até 2 s e entrega abaixo de 10 s | TRANSCRICAO | [09:10] Larissa; [09:02] Marcos |
| FDD-OBJ-03 | `docs/FDD.md` | Objetivo Técnico | Retry determinístico 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| FDD-OBJ-04 | `docs/FDD.md` | Objetivo Técnico | Timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| FDD-OBJ-05 | `docs/FDD.md` | Objetivo Técnico | 100% dos envios assinados | TRANSCRICAO | [09:22] Sofia |
| FDD-OBJ-06 | `docs/FDD.md` | Objetivo Técnico | X-Event-Id estável | TRANSCRICAO | [09:25] Diego |
| FDD-OBJ-07 | `docs/FDD.md` | Objetivo Técnico | Nenhum corpo acima de 64 KB | TRANSCRICAO | [09:24] Larissa |
| FDD-SUP-01 | `docs/FDD.md` | Detalhe Derivado | 5 tentativas = 5 reenvios após o envio inicial (14 h 36 min) | TRANSCRICAO | [09:17] Diego |
| FDD-SUP-02 | `docs/FDD.md` | Restrição | customerId no body ou query, nunca do JWT | TRANSCRICAO | [09:32] Larissa |
| FDD-SUP-03 | `docs/FDD.md` | Detalhe Derivado | Um event_id por mudança; uma linha por (evento, webhook) | TRANSCRICAO | [09:25] Diego; [09:44] Sofia |
| FDD-SUP-04 | `docs/FDD.md` | Detalhe Derivado | Só changeStatus gera eventos | TRANSCRICAO | [09:40] Bruno |
| FDD-SUP-05 | `docs/FDD.md` | Detalhe Derivado | Todo não-2xx é falha retentável | TRANSCRICAO | [09:42] Diego |
| FDD-SUP-06 | `docs/FDD.md` | Detalhe Derivado | timestamp do corpo = mudança; X-Timestamp = envio | TRANSCRICAO | [09:44] Diego |
| FDD-DADOS-01 | `docs/FDD.md` | Modelo de Dados | Tabela webhooks com url, secret, customer_id, ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-02 | `docs/FDD.md` | Modelo de Dados | Outbox indexada por status e created_at | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-03 | `docs/FDD.md` | Modelo de Dados | DLQ com payload, motivo, timestamp e auditoria de replay | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| FDD-DADOS-04 | `docs/FDD.md` | Modelo de Dados | orderId sem FK porque pedidos CANCELLED podem ser apagados | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-DADOS-05 | `docs/FDD.md` | Modelo de Dados | Tabela de entregas com resultado, payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-06 | `docs/FDD.md` | Detalhe Derivado | responseBody truncado em 4 KB (proposta) | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-07 | `docs/FDD.md` | Restrição | Ids UUID em todas as tabelas novas | TRANSCRICAO | [09:51] Larissa |
| FDD-DADOS-08 | `docs/FDD.md` | Modelo de Dados | Convenções de ids Char(36), @@map snake_case e índices do schema existente | CODIGO | `prisma/schema.prisma` |
| FDD-FLUXO-01 | `docs/FDD.md` | Fluxo | Criação do evento na outbox dentro de changeStatus | TRANSCRICAO | [09:40] Bruno; [09:41] Bruno |
| FDD-FLUXO-02 | `docs/FDD.md` | Fluxo | Worker: recuperação, seleção, reserva, assinatura e envio | TRANSCRICAO | [09:09] Diego; [09:08] Diego |
| FDD-FLUXO-03 | `docs/FDD.md` | Fluxo | Retry com tabela de reenvios | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-04 | `docs/FDD.md` | Fluxo | Movimentação para DLQ e replay com mesmo eventId | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-05 | `docs/FDD.md` | Fluxo | Cadastro com validação https e geração de secret | TRANSCRICAO | [09:31] Marcos; [09:23] Sofia |
| FDD-FLUXO-06 | `docs/FDD.md` | Fluxo | Rotação de secret com previousSecret por 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | POST /api/v1/webhooks | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | GET /api/v1/webhooks?customerId= | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | PATCH /api/v1/webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | `docs/FDD.md` | Contrato | DELETE /api/v1/webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato | POST /api/v1/webhooks/:id/rotate-secret | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | GET /api/v1/webhooks/:id/deliveries (100 últimas) | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | POST /api/v1/admin/webhooks/dead-letter/:id/replay (ADMIN) | TRANSCRICAO | [09:35] Diego; [09:36] Larissa |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | Webhook outbound: headers e corpo JSON | TRANSCRICAO | [09:43] Diego; [09:44] Diego |
| FDD-CONTRATO-09 | `docs/FDD.md` | Contrato | Assinatura de publishWebhookEvent(tx, order, from, to) | TRANSCRICAO | [09:41] Bruno |
| FDD-CONTRATO-10 | `docs/FDD.md` | Contrato | Prefixo /api/v1 e formato de erro herdados | CODIGO | `src/app.ts` |
| FDD-CONTRATO-11 | `docs/FDD.md` | Contrato | order_number no formato ORD-NNNNNN de reserveOrderNumber | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-ERRO-01 | `docs/FDD.md` | Erro | WEBHOOK_NOT_FOUND 404 | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | `docs/FDD.md` | Erro | WEBHOOK_INVALID_URL 400 | TRANSCRICAO | [09:28] Bruno; [09:23] Sofia |
| FDD-ERRO-03 | `docs/FDD.md` | Erro | WEBHOOK_CUSTOMER_NOT_FOUND 404 | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-04 | `docs/FDD.md` | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND 404 | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-05 | `docs/FDD.md` | Erro | WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED 409 | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-06 | `docs/FDD.md` | Erro | WEBHOOK_INACTIVE 422 | TRANSCRICAO | [09:21] Bruno |
| FDD-ERRO-07 | `docs/FDD.md` | Erro | WEBHOOK_PAYLOAD_TOO_LARGE (worker, DLQ) | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa |
| FDD-ERRO-08 | `docs/FDD.md` | Erro | WEBHOOK_SECRET_REQUIRED (worker, invariante) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-09 | `docs/FDD.md` | Erro | WEBHOOK_DELIVERY_TIMEOUT (retry) | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-10 | `docs/FDD.md` | Erro | WEBHOOK_DELIVERY_HTTP_ERROR (retry) | TRANSCRICAO | [09:15] Diego |
| FDD-ERRO-11 | `docs/FDD.md` | Erro | WEBHOOK_DELIVERY_NETWORK_ERROR (retry) | TRANSCRICAO | [09:14] Larissa |
| FDD-ERRO-12 | `docs/FDD.md` | Erro | WEBHOOK_MAX_ATTEMPTS_EXCEEDED (DLQ) | TRANSCRICAO | [09:15] Diego |
| FDD-ERRO-13 | `docs/FDD.md` | Erro | VALIDATION_ERROR reutilizado | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-ERRO-14 | `docs/FDD.md` | Erro | UNAUTHORIZED reutilizado | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-ERRO-15 | `docs/FDD.md` | Erro | FORBIDDEN reutilizado via requireRole | TRANSCRICAO | [09:36] Larissa |
| FDD-ERRO-16 | `docs/FDD.md` | Erro | Falha na outbox vira 500 e rollback do status | TRANSCRICAO | [09:40] Bruno |
| FDD-RES-01 | `docs/FDD.md` | Resiliência | Polling de 2000 ms | TRANSCRICAO | [09:09] Diego |
| FDD-RES-02 | `docs/FDD.md` | Detalhe Derivado | Batch de 10 (proposta para batch pequeno) | TRANSCRICAO | [09:08] Diego |
| FDD-RES-03 | `docs/FDD.md` | Resiliência | Timeout de 10000 ms | TRANSCRICAO | [09:42] Diego |
| FDD-RES-04 | `docs/FDD.md` | Resiliência | Backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-05 | `docs/FDD.md` | Resiliência | Limite de 65536 bytes | TRANSCRICAO | [09:24] Diego |
| FDD-RES-06 | `docs/FDD.md` | Resiliência | Grace period de 24 h | TRANSCRICAO | [09:22] Sofia |
| FDD-RES-07 | `docs/FDD.md` | Resiliência | Fallback para DLQ com replay manual | TRANSCRICAO | [09:18] Diego |
| FDD-RES-08 | `docs/FDD.md` | Detalhe Derivado | PROCESSING volta a PENDING no restart (at-least-once) | TRANSCRICAO | [09:24] Diego |
| FDD-RES-09 | `docs/FDD.md` | Resiliência | Shutdown gracioso no molde do server.ts | CODIGO | `src/server.ts` |
| FDD-RES-10 | `docs/FDD.md` | Resiliência | Histórico limitado a 100 | TRANSCRICAO | [09:34] Marcos |
| FDD-RES-11 | `docs/FDD.md` | Detalhe Derivado | Regra de ordenação por (webhookId, orderId) | TRANSCRICAO | [09:12] Diego |
| FDD-RES-12 | `docs/FDD.md` | Detalhe Derivado | Não seguir redirects (proposta derivada do https) | TRANSCRICAO | [09:23] Sofia |
| FDD-INV-01 | `docs/FDD.md` | Invariante | Status mudou se e somente se outbox gravada | TRANSCRICAO | [09:06] Diego |
| FDD-INV-02 | `docs/FDD.md` | Invariante | eventId e payload imutáveis | TRANSCRICAO | [09:52] Larissa |
| FDD-INV-03 | `docs/FDD.md` | Invariante | Par (evento, webhook) em um único lugar | TRANSCRICAO | [09:18] Diego |
| FDD-INV-04 | `docs/FDD.md` | Invariante | attempts nunca passa de 6 | TRANSCRICAO | [09:17] Larissa |
| FDD-INV-05 | `docs/FDD.md` | Invariante | Secret nunca em log ou resposta, exceto criação e rotação | TRANSCRICAO | [09:22] Diego |
| FDD-OBS-01 | `docs/FDD.md` | Métrica | webhook_events_enqueued_total | TRANSCRICAO | [09:06] Diego |
| FDD-OBS-02 | `docs/FDD.md` | Métrica | webhook_delivery_attempts_total | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-03 | `docs/FDD.md` | Métrica | webhook_delivery_duration_ms | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-04 | `docs/FDD.md` | Métrica | webhook_end_to_end_latency_ms valida meta de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-05 | `docs/FDD.md` | Métrica | webhook_outbox_backlog | TRANSCRICAO | [09:07] Bruno |
| FDD-OBS-06 | `docs/FDD.md` | Métrica | webhook_outbox_oldest_pending_age_ms | TRANSCRICAO | [09:07] Bruno |
| FDD-OBS-07 | `docs/FDD.md` | Métrica | webhook_dead_letter_total | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-08 | `docs/FDD.md` | Log | webhook_event_enqueued | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-09 | `docs/FDD.md` | Log | webhook_delivery_succeeded | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-10 | `docs/FDD.md` | Log | webhook_delivery_failed | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-11 | `docs/FDD.md` | Log | webhook_event_dead_lettered | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-12 | `docs/FDD.md` | Log | webhook_dead_letter_replayed com adminUserId | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-13 | `docs/FDD.md` | Log | webhook_secret_rotated sem o valor da secret | TRANSCRICAO | [09:22] Diego |
| FDD-OBS-14 | `docs/FDD.md` | Log | Logs de ciclo de vida e heartbeat do worker | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-15 | `docs/FDD.md` | Tracing | eventId como id de rastreio ponta a ponta | TRANSCRICAO | [09:25] Diego |
| FDD-OBS-16 | `docs/FDD.md` | Tracing | Correlação com requestId do request-logger | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-OBS-17 | `docs/FDD.md` | Restrição | Sem biblioteca de métricas ou tracing no projeto; nada novo | CODIGO | `package.json` |
| FDD-INT-01 | `docs/FDD.md` | Integração | changeStatus chama publishWebhookEvent após o insert no histórico | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | `docs/FDD.md` | Integração | Máquina de estados sem alteração; events validados por nativeEnum | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração | AppError como base dos erros Webhook* | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-INT-04 | `docs/FDD.md` | Integração | Superclasses de http-errors no padrão de InvalidStatusTransitionError | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-05 | `docs/FDD.md` | Integração | Error middleware sem alteração | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração | authenticate e requireRole('ADMIN') | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-07 | `docs/FDD.md` | Integração | validate converte Zod em VALIDATION_ERROR; regra https também no service | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-08 | `docs/FDD.md` | Integração | Registro de /webhooks e /admin/webhooks | CODIGO | `src/routes/index.ts` |
| FDD-INT-09 | `docs/FDD.md` | Integração | buildControllers instancia o módulo | CODIGO | `src/app.ts` |
| FDD-INT-10 | `docs/FDD.md` | Integração | server.ts como molde do worker.ts | CODIGO | `src/server.ts` |
| FDD-INT-11 | `docs/FDD.md` | Integração | createPrismaClient no processo do worker | CODIGO | `src/config/database.ts` |
| FDD-INT-12 | `docs/FDD.md` | Integração | Novas variáveis no envSchema | CODIGO | `src/config/env.ts` |
| FDD-INT-13 | `docs/FDD.md` | Integração | redactPaths e logger.child | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-14 | `docs/FDD.md` | Integração | paginated() na listagem | CODIGO | `src/shared/http/response.ts` |
| FDD-INT-15 | `docs/FDD.md` | Integração | uuid e requestId do request-logger | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-INT-16 | `docs/FDD.md` | Integração | Novos models e relação inversa em Customer | CODIGO | `prisma/schema.prisma` |
| FDD-INT-17 | `docs/FDD.md` | Integração | Scripts worker e worker:start; Node >=20 | CODIGO | `package.json` |
| FDD-INT-18 | `docs/FDD.md` | Integração | Limpeza das tabelas novas e factories de teste | CODIGO | `tests/setup.ts` |
| FDD-INT-19 | `docs/FDD.md` | Integração | Padrão de router com authenticate do módulo customers | CODIGO | `src/modules/customers/customer.routes.ts` |
| FDD-INT-20 | `docs/FDD.md` | Integração | Padrão de rota admin com requireRole('ADMIN') | CODIGO | `src/modules/users/user.routes.ts` |
| FDD-DEP-01 | `docs/FDD.md` | Dependência | MySQL 8.0 sem LISTEN/NOTIFY | TRANSCRICAO | [09:09] Diego |
| FDD-DEP-02 | `docs/FDD.md` | Dependência | MySQL 8.0 no ambiente local | CODIGO | `docker-compose.yml` |
| FDD-CA-01 | `docs/FDD.md` | Critério de Aceite | Uma linha de outbox por webhook com payload do contrato | TRANSCRICAO | [09:41] Bruno |
| FDD-CA-02 | `docs/FDD.md` | Critério de Aceite | Erro na publicação mantém status, histórico e estoque | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-03 | `docs/FDD.md` | Critério de Aceite | Sem webhook interessado, nenhuma linha | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-04 | `docs/FDD.md` | Critério de Aceite | Entrega iniciada em até 2 s | TRANSCRICAO | [09:10] Larissa |
| FDD-CA-05 | `docs/FDD.md` | Critério de Aceite | Assinatura válida, inclusive no grace period | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-06 | `docs/FDD.md` | Critério de Aceite | Timeout de 10 s gera retry em +1 min | TRANSCRICAO | [09:42] Diego |
| FDD-CA-07 | `docs/FDD.md` | Critério de Aceite | Sequência de reenvios e DLQ na 6a falha | TRANSCRICAO | [09:17] Larissa |
| FDD-CA-08 | `docs/FDD.md` | Critério de Aceite | Replay ADMIN, 403 para OPERATOR, 409 no segundo replay | TRANSCRICAO | [09:36] Larissa |
| FDD-CA-09 | `docs/FDD.md` | Critério de Aceite | URL http recusada; secret só em criação e rotação | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-10 | `docs/FDD.md` | Critério de Aceite | Deliveries com no máximo 100 itens | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-11 | `docs/FDD.md` | Critério de Aceite | Payload acima de 64 KB vai para a DLQ | TRANSCRICAO | [09:24] Larissa |
| FDD-CA-12 | `docs/FDD.md` | Critério de Aceite | Nenhum log com secret | TRANSCRICAO | [09:22] Diego |
| FDD-CA-13 | `docs/FDD.md` | Critério de Aceite | Recuperação de PROCESSING com mesmo X-Event-Id | TRANSCRICAO | [09:24] Diego |
| FDD-CA-14 | `docs/FDD.md` | Critério de Aceite | Ordenação por pedido respeitada durante retry | TRANSCRICAO | [09:12] Diego |
| FDD-CA-15 | `docs/FDD.md` | Critério de Aceite | Testes e lint existentes continuam passando | CODIGO | `tests/orders.test.ts` |
| FDD-CA-16 | `docs/FDD.md` | Critério de Aceite | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| FDD-RISCO-01 | `docs/FDD.md` | Risco | Transação de changeStatus mais longa | TRANSCRICAO | [09:04] Bruno |
| FDD-RISCO-02 | `docs/FDD.md` | Risco | Bloqueio por pedido durante retry (head-of-line) | TRANSCRICAO | [09:12] Diego |
| FDD-RISCO-03 | `docs/FDD.md` | Risco | Worker parado sem ninguém perceber | TRANSCRICAO | [09:11] Diego |
| FDD-RISCO-04 | `docs/FDD.md` | Risco | Secret exposta em log ou resposta | TRANSCRICAO | [09:22] Diego |
| FDD-RISCO-05 | `docs/FDD.md` | Risco | Crescimento das tabelas | TRANSCRICAO | [09:08] Diego |
| FDD-RISCO-06 | `docs/FDD.md` | Risco | SSRF via URL interna (não discutido; levar à revisão de segurança) | TRANSCRICAO | [09:46] Sofia |
