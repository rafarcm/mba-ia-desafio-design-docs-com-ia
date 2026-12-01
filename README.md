# Sistema de Webhooks de Notificação de Pedidos: Design Docs

## Sobre o desafio

Produzir, a partir da transcrição de uma reunião técnica (`TRANSCRICAO.md`) e do código do OMS existente, o pacote de design docs da feature de webhooks de notificação de pedidos: PRD, RFC, FDD, ADRs e um Tracker que liga cada item à sua origem, usando IA como ferramenta principal e sem alterar o código da aplicação.

## Ferramentas de IA utilizadas

- **Claude Code (Claude Opus 5.5), extensão do VS Code:** leitura do código e da transcrição, adaptação dos prompts e geração de todos os documentos.

## Workflow adotado

1. Leitura da transcrição e do código pela IA.
2. Adaptação dos prompts do curso e criação dos que faltavam.
3. Extração dirigida da transcrição, separando o que foi decidido do que foi descartado ou adiado.
4. Geração dos documentos nesta ordem: ADRs, RFC, FDD, PRD, Tracker.
5. Revisão de cada documento contra a transcrição, o código e os critérios de aceite.

## Prompts customizados

### Prompt 1: RFC

Adaptado do prompt de HLD do curso, que opera na mesma altura (arquitetura). Modificações: a entrevista com o usuário virou geração a partir da transcrição, do código e dos ADRs; foram incluídas as seções obrigatórias do RFC e uma tabela de fronteira com FDD, ADR e PRD; o tamanho foi limitado a 2 a 4 páginas; o export JSON foi removido.

````markdown
# Objetivo

Gerar o **RFC (Request for Comments)** da feature **Sistema de Webhooks de Notificação de Pedidos**, no arquivo `docs/RFC.md`, a partir de:

1. O inventário de extração da transcrição (decisões, requisitos, itens descartados ou adiados, cada um com origem `[hh:mm] Nome`)
2. Os ADRs já escritos em `docs/adrs/`
3. `TRANSCRICAO.md`
4. O código do repositório

O RFC responde: **como pretendemos resolver, e o que ainda está em aberto?** Ele é um documento conciso (2 a 4 páginas, algo entre 1.200 e 2.000 palavras) submetido à equipe para revisão.

## Papel

Você é um engenheiro que vai submeter a proposta técnica ao time que participou da reunião. Escreva para pessoas que vão ler, comentar e aprovar. Seja direto, fale em decisão, não em implementação.

## Princípios

- Não é entrevista. Não faça perguntas ao usuário. Gere o documento a partir das fontes.
- Use linguagem técnica simples e direta.
- Não invente detalhes técnicos. Se algo não foi definido, vai para "Questões em aberto".
- Não use travessões "—".

## Fronteira com os outros documentos (regra mais importante)

| O RFC TEM | O RFC NÃO TEM (vai para outro documento) |
| --- | --- |
| Visão geral da solução em 1 diagrama simples e poucos parágrafos | Schemas Prisma, colunas, índices (FDD) |
| Componentes e responsabilidades em alto nível | Payloads JSON de exemplo de cada endpoint (FDD) |
| Lista nominal das interfaces públicas (sem payloads) | Matriz de erros `WEBHOOK_*` completa (FDD) |
| Alternativas colocadas na mesa e por que perderam | Contexto e consequências detalhadas de cada decisão (ADR) |
| Questões em aberto e riscos de arquitetura | Métricas de produto e público-alvo (PRD) |
| Links para os ADRs | Passo a passo do worker (FDD) |

Se você se pegar escrevendo um bloco de código, um JSON ou uma tabela de colunas, pare: isso é FDD.

## Regras para Coleta de Informações

Garanta capturar:

- Metadados: autor, status (`Em revisão`), data, revisores. **Revisores = os cinco participantes da reunião**, com papel.
- Resumo executivo (TL;DR) em no máximo 5 linhas.
- Contexto e problema técnico (por que síncrono não serve, o que o código atual faz hoje na transação de `changeStatus`).
- Proposta técnica: componentes, fluxo de dados em alto nível, garantias oferecidas e limitações conhecidas.
- Alternativas consideradas: **pelo menos 2 alternativas reais discutidas e descartadas na reunião**, cada uma com o trade-off que motivou o descarte e o timestamp.
- Questões em aberto: **pelo menos 2 pontos levantados na reunião e não decididos ou adiados**, com timestamp. Se, ao escrever, você identificar lacunas que a reunião não cobriu, liste-as em uma subseção separada e claramente rotulada ("Pontos identificados na elaboração deste RFC"), sem misturar com o que veio da reunião.
- Impacto e riscos: impacto no código existente, no banco, na operação e no cronograma.
- Decisões relacionadas: links relativos para os ADRs (ex: `[ADR-001](adrs/ADR-001-outbox-no-mysql.md)`). Pelo menos 2 links.

## Processo

1. Leia os ADRs e extraia: decisão, alternativas descartadas, limitações.
2. Leia o inventário e separe QUESTAO_EM_ABERTO, FORA_DE_ESCOPO e ALTERNATIVA_DESCARTADA.
3. Escreva o RFC seguindo o esqueleto abaixo.
4. Rode as checagens de consistência.

## Checagens de Consistência antes de finalizar

- O documento tem entre 2 e 4 páginas (aprox. 1.200 a 2.000 palavras).
- Não há JSON, schema ou matriz de erros no RFC.
- Toda alternativa tem trade-off e timestamp.
- Toda questão em aberto tem timestamp e um "dono" ou próximo passo.
- Todo link para ADR aponta para um arquivo que existe.
- Nada da lista "NÃO PODE VIRAR REQUISITO" aparece na proposta.
- Os números (2 s, 10 s, 5 tentativas, 1m/5m/30m/2h/12h, 24 h, 64 KB) batem com os ADRs.

## Esqueleto de RFC (modelo de saída)

A saída final deve seguir exatamente este Markdown:

```markdown
# RFC: [nome da feature]

| Campo | Valor |
| --- | --- |
| Autor | [autor] |
| Status | Em revisão |
| Data | [data] |
| Revisores | [nome (papel)], ... |
| Documentos relacionados | [PRD], [FDD], [ADRs] |

---

## 1. Resumo executivo (TL;DR)
[3 a 5 linhas]

## 2. Contexto e problema
[problema técnico, estado atual do código, restrições]

## 3. Proposta técnica
### 3.1 Visão geral
[diagrama simples + parágrafos]
### 3.2 Componentes e responsabilidades
| Componente | Responsabilidade |
### 3.3 Garantias e limitações conhecidas
- [garantia / limitação]
### 3.4 Interfaces expostas (visão nominal)
- [nome da interface e propósito, sem payload]

## 4. Alternativas consideradas
### 4.1 [Alternativa]
- **Proposta:** [...]
- **Por que foi descartada (trade-off):** [...] ([hh:mm] Nome)

## 5. Questões em aberto
### 5.1 Levantadas na reunião
| # | Questão | Origem | Próximo passo |
### 5.2 Pontos identificados na elaboração deste RFC
| # | Questão | Relacionado a | Sugestão para a sessão de revisão |

## 6. Impacto e riscos
### 6.1 Impacto
### 6.2 Riscos
| Risco | Probabilidade | Impacto | Mitigação |

## 7. Decisões relacionadas
- [ADR-001: título](adrs/ADR-001-...md)

## 8. Plano de entrega
[prazo e marcos citados na reunião]
```
````

### Prompt 2: FDD

Adaptado do prompt de FDD do curso. Modificações: a entrevista virou geração a partir das fontes; a referência ao HLD foi trocada por RFC e ADRs; foram incluídos o modelo de dados, os quatro fluxos obrigatórios (outbox, worker, retry, DLQ), o mínimo de 4 endpoints, a matriz de erros `WEBHOOK_*`, a seção "Integração com o sistema existente" e IDs para o Tracker; o export JSON foi removido.

````markdown
# Prompt para Geração de FDD (Feature Design Doc)

## Objetivo

Gerar o **FDD (Feature Design Doc)** da feature **Sistema de Webhooks de Notificação de Pedidos** no arquivo `docs/FDD.md`.

O FDD descreve **como implementar** a feature no contexto do RFC e dos ADRs, detalhando fluxos, modelo de dados, contratos públicos, erros, resiliência, observabilidade, integração com o código existente, critérios de aceite técnicos e riscos. Ele precisa ser acionável o suficiente para um desenvolvedor pegar e começar a codar.

O FDD não repete a narrativa de negócio do PRD nem a justificativa das decisões dos ADRs (ele linka para elas); ele foca no comportamento técnico verificável.

## Entradas

1. `docs/adrs/*.md` (decisões fechadas)
2. `docs/RFC.md` (proposta e questões em aberto)
3. Inventário de extração da transcrição (decisões, requisitos, itens descartados ou adiados, cada um com origem `[hh:mm] Nome`)
4. `TRANSCRICAO.md`
5. Código: leia de verdade os arquivos antes de citá-los. No mínimo `src/modules/orders/order.service.ts`, `src/modules/orders/order.status.ts`, `src/shared/errors/*.ts`, `src/middlewares/*.ts`, `src/shared/logger/index.ts`, `src/server.ts`, `src/app.ts`, `src/routes/index.ts`, `src/config/*.ts`, `prisma/schema.prisma`, `package.json`.

---

## Papel

Você é um engenheiro sênior escrevendo a especificação que o time vai implementar. Você conhece o código existente e escreve em cima dele, não em cima de um projeto genérico.

---

## Princípios

- Não é entrevista. Gere o documento a partir das fontes.
- Linguagem técnica simples e direta.
- **Não invente.** Quando um detalhe de implementação não foi definido na reunião mas é necessário para o FDD ser acionável (ex: tamanho do batch do worker), proponha um valor **configurável** e marque explicitamente como `Proposta do FDD` com a decisão de origem da qual ele deriva.
- Valores decididos na reunião não podem ser alterados (2 s de polling, 10 s de timeout, 5 tentativas com 1m/5m/30m/2h/12h, 24 h de grace period, 64 KB, últimas 100 entregas, HMAC-SHA256, UUID, snapshot do payload).
- Nada da lista "NÃO PODE VIRAR REQUISITO" do inventário pode aparecer como comportamento implementado.
- Ao citar um caminho de arquivo, confira que ele existe. Arquivos novos devem ser marcados com `(novo)`.
- Não use travessões "—".

---

## Regras para Coleta de Informações

Garanta as seções:

- **Contexto e motivação técnica**
- **Objetivos técnicos** (com medida ou invariante verificável)
- **Escopo e exclusões**
- **Modelo de dados** (tabelas novas, colunas, índices, enums, relações)
- **Fluxos detalhados**, obrigatoriamente: (a) criação do evento na outbox dentro da transação de `changeStatus`; (b) processamento pelo worker; (c) retry com backoff; (d) movimentação para DLQ e replay manual. Inclua diagramas Mermaid (sequência e estados).
- **Contratos públicos**: no mínimo 4 endpoints HTTP, cada um com método, rota, autorização, headers, payload de request de exemplo, payload de response de exemplo e status codes com semântica. Inclua também o contrato do webhook enviado ao cliente (headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`, `Content-Type` e corpo) e a assinatura da função interna `publishWebhookEvent`.
- **Matriz de erros**: tabela com código no padrão `WEBHOOK_*`, HTTP status, condição, classe de erro (estendendo `AppError`) e tratamento. Inclua também falhas do worker (timeout, erro HTTP, erro de rede, tentativas esgotadas). Erros já existentes que serão reutilizados (ex: `VALIDATION_ERROR`, `UNAUTHORIZED`, `FORBIDDEN`) podem aparecer marcados como "reutilizado".
- **Estratégias de resiliência**: timeouts, retries, backoff, fallback (DLQ), recuperação de eventos presos em processamento, invariantes.
- **Observabilidade**: métricas (nome, tipo, labels), logs estruturados Pino (eventos e campos, redaction de secrets) e tracing (como correlacionar request da API, evento da outbox e entrega). Se o projeto não tiver biblioteca de métricas ou tracing, diga isso e proponha o mínimo viável sem inventar infraestrutura que não foi discutida.
- **Integração com o sistema existente** (seção obrigatória): tabela com **no mínimo 4 caminhos de arquivo reais** do código base e, para cada um, o que existe hoje (com número de linha quando útil) e o que muda ou é reutilizado. Ex: como `changeStatus` em `src/modules/orders/order.service.ts` será estendido, como `AppError` em `src/shared/errors/app-error.ts` será reutilizado, como `requireRole` em `src/middlewares/auth.middleware.ts` protege o replay, como `src/server.ts` serve de modelo para o `src/worker.ts` (novo).
- **Dependências e compatibilidade** (versões reais do `package.json`).
- **Critérios de aceite técnicos** (checklist objetivo e testável).
- **Riscos e mitigação** (probabilidade, impacto, mitigações em subitens, contingência).

Além disso:

- Prefixe cada item rastreável com um ID: `FDD-FLUXO-NN`, `FDD-CONTRATO-NN`, `FDD-ERRO-NN`, `FDD-RES-NN`, `FDD-OBS-NN`, `FDD-INT-NN`, `FDD-DADOS-NN`, `FDD-CA-NN`, `FDD-RISCO-NN`. O Tracker usa esses IDs.
- Liste suposições e interpretações explícitas (ex: como interpretar "5 tentativas" frente aos 5 intervalos de backoff).
- Detalhe parâmetros configuráveis com valores default e de onde cada default veio.

---

## Checagens antes de finalizar

- Os 4 fluxos obrigatórios estão presentes.
- Há pelo menos 4 endpoints HTTP com request, response e status codes.
- Todos os códigos de erro novos começam com `WEBHOOK_`.
- A seção de integração cita pelo menos 4 caminhos que existem no repositório.
- Observabilidade cita métricas, logs e tracing.
- Nenhum valor decidido na reunião foi alterado.
- Nenhum item fora de escopo (e-mail de alerta, dashboard visual, rate limiting de saída, arquivamento de 30 dias, múltiplos workers) aparece como implementado.
- O FDD não repete o "por que" dos ADRs; ele linka para eles.

---

## Esqueleto de FDD (modelo de saída)

A saída final deve seguir **exatamente** este Markdown:

```markdown
# FDD: [nome da feature]

Versão: [versão]
Data: [data]
Responsável: [responsável técnico]
Documentos relacionados: [PRD] [RFC] [ADRs]

---

## 1. Contexto e motivação técnica

## 2. Objetivos técnicos
| ID | Objetivo | Medida / invariante |

## 3. Escopo e exclusões
**Incluído**
**Excluído**
**Suposições e interpretações**

## 4. Modelo de dados
[schema Prisma proposto + tabela de índices]

## 5. Fluxos detalhados
### 5.1 FDD-FLUXO-01 Criação do evento na outbox
### 5.2 FDD-FLUXO-02 Processamento pelo worker
### 5.3 FDD-FLUXO-03 Retry com backoff
### 5.4 FDD-FLUXO-04 DLQ e replay manual
### 5.x [outros fluxos: rotação de secret, etc.]
**Diagramas** (Mermaid)

## 6. Contratos públicos
### 6.1 Endpoints HTTP
#### FDD-CONTRATO-01 [Método] [rota]
- Autorização:
- Headers:
- Status codes:
**Request** ```json```
**Response** ```json```
### 6.2 Webhook enviado ao cliente (outbound)
### 6.3 Contrato interno publishWebhookEvent

## 7. Matriz de erros
| ID | Código | HTTP | Condição | Classe | Tratamento |

## 8. Estratégias de resiliência
| ID | Estratégia | Parâmetro | Default | Origem |
**Invariantes**

## 9. Observabilidade
**Métricas** | ID | Nome | Tipo | Labels | Uso |
**Logs**
**Tracing**
**Alertas mínimos**

## 10. Integração com o sistema existente
| ID | Arquivo | Hoje | O que muda / como é reutilizado |

## 11. Dependências e compatibilidade
| Componente | Versão | Observações |
**Garantias de compatibilidade**

## 12. Critérios de aceite técnicos
- [ ] FDD-CA-01 ...

## 13. Riscos e mitigação
### FDD-RISCO-01 [risco]
- **Probabilidade:**
- **Impacto:**
- **Mitigação:**
    - [ação]
- **Plano de contingência:**
```
````

## Iterações e ajustes

Foram 4 iterações principais. Ajustes concretos:

1. **Prompts em formato de entrevista.** Os prompts de PRD e FDD do curso faziam uma pergunta por vez ao usuário. Foram reescritos para gerar a partir da transcrição e do código.
2. **Alternativa no ADR errado.** O ADR-001 listava "trigger do MySQL" como alternativa à outbox, mas na reunião ela foi sugerida para tornar o worker reativo (`[09:09] Bruno`). A alternativa foi movida para o ADR-002.
3. **RFC longo demais.** A primeira versão tinha cerca de 2.340 palavras. Foi enxugada para cerca de 2.000 (de 2 a 4 páginas), deixando o detalhe para o FDD.
4. **Ajustes vindos do código.** `src/middlewares/validate.middleware.ts` converte erros do Zod em `VALIDATION_ERROR`; por isso a validação de URL `https` também é feita no service, para responder com `WEBHOOK_INVALID_URL`.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/PRD.md`](docs/PRD.md): problema, escopo, requisitos e métricas.
2. [`docs/RFC.md`](docs/RFC.md): proposta técnica, alternativas e questões em aberto.
3. [`docs/adrs/`](docs/adrs/README.md): ADR-001 a ADR-007, uma decisão por arquivo.
4. [`docs/FDD.md`](docs/FDD.md): especificação de implementação.
5. [`docs/TRACKER.md`](docs/TRACKER.md): origem de cada item na transcrição ou no código.
