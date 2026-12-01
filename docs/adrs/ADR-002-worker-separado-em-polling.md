# ADR-002: Worker em processo separado, lendo a outbox em polling de 2 segundos

## Status

Aceito

## Metadados

- **Data:** reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
- **Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior, Plataforma), Bruno (Engenheiro Pleno, Pedidos), Marcos (PM, validou a latência)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md), [FDD](../FDD.md)

## Contexto

Com a outbox definida ([ADR-001](ADR-001-outbox-no-mysql.md)), falta decidir **como** e **onde** os eventos são lidos e enviados ([09:08] Larissa).

O requisito de produto é que o cliente seja notificado em menos de 10 segundos ([09:02] Marcos). O banco é MySQL (`prisma/schema.prisma`, `provider = "mysql"`), que não tem um mecanismo de notificação para processos externos como o `LISTEN/NOTIFY` do PostgreSQL ([09:09] Diego).

Hoje a aplicação tem um único entry point, `src/server.ts`, que sobe o Express e trata `SIGINT`/`SIGTERM` desconectando o Prisma.

## Fatores de decisão

- Atender "abaixo de 10 segundos" com folga ([09:02] Marcos).
- Não perder o processamento quando a API reinicia ([09:11] Diego).
- Reutilizar a mesma stack e o mesmo banco ([09:11] Bruno, [09:11] Diego).
- Simplicidade operacional para um time pequeno.

## Decisão

1. **Polling em loop a cada 2 segundos**: o worker busca os eventos pendentes mais antigos em batch pequeno, processa e marca o resultado ([09:09] Diego, [09:08] Diego). A latência mínima no pior caso fica em 2 segundos, e isso foi aceito ([09:10] Larissa, [09:10] Marcos).
2. **Processo separado da API**: novo entry point `src/worker.ts` (novo) e script `npm run worker`, no mesmo molde de `src/server.ts` ([09:11] Larissa, [09:28] Bruno). A lógica de processamento fica dentro do módulo, em `src/modules/webhooks/webhook.worker.ts` (novo) ([09:28] Bruno).
3. **Mesmo banco, instância própria de PrismaClient**: o worker usa a mesma `DATABASE_URL`, mas cria seu próprio `PrismaClient`, porque o client é por processo ([09:30] Bruno). O factory `createPrismaClient()` de `src/config/database.ts` já existe e pode ser reaproveitado.
4. **Single-worker nesta fase**: com um único worker processando em ordem de `created_at`, o cliente recebe os eventos de um mesmo pedido na ordem em que aconteceram. Não há garantia de ordenação global; a garantia é **por `order_id` e enquanto houver um único worker**. Isso fica registrado como **limitação conhecida** ([09:12] Diego, [09:13] Larissa). Os clientes não pediram ordenação global ([09:14] Marcos).

## Alternativas Consideradas

### Trigger do MySQL para tornar o worker reativo

- **Descrição:** usar trigger para avisar o worker assim que um evento entra na outbox ([09:09] Bruno).
- **Por que foi descartada:** a trigger do MySQL só executa SQL e não notifica processo externo; avisar o worker exigiria improvisos como escrever em arquivo ou chamar um endpoint ([09:09] Diego). O polling de 2 s já cumpre o requisito de 10 s.

### Worker rodando dentro do processo da API

- **Descrição:** iniciar o loop de polling no mesmo processo do Express.
- **Por que foi descartada:** "se a API reinicia, perde o worker" ([09:11] Diego). Também acoplaria a carga de envio HTTP à capacidade da API.

### Múltiplos workers em paralelo

- **Descrição:** escalar horizontalmente o consumo da outbox.
- **Por que não foi adotada agora:** perde a garantia de ordenação por pedido. Caminhos futuros citados: particionar por `order_id` ou usar lock pessimista. "Isso é problema do futuro, não agora" ([09:13] Diego).

## Consequências

**Positivas**
- Implementação simples, sem dependência nova, testável com o mesmo MySQL dos testes.
- Reinício ou deploy da API não interrompe entregas, e vice-versa.
- Ordenação por pedido garantida enquanto houver um único worker.

**Negativas**
- Latência de até 2 s somada ao tempo de envio, mesmo com a outbox vazia.
- Consultas periódicas ao banco mesmo sem eventos (custo baixo, mitigado pelos índices de status e `created_at` do [ADR-001](ADR-001-outbox-no-mysql.md)).
- Throughput limitado a um único processo. Escalar exige rever a garantia de ordenação.
- O worker vira um novo processo a ser implantado, monitorado e reiniciado em caso de queda.

**Trade-off aceito:** abre-se mão de reatividade imediata e de escala horizontal em troca de simplicidade, ausência de infraestrutura nova e ordenação por pedido, dentro da meta de 10 segundos.

## Referências

- Transcrição: [09:02] Marcos, [09:08] Diego, [09:08] Larissa, [09:09] Diego, [09:09] Bruno, [09:10] Larissa, [09:10] Marcos, [09:11] Diego, [09:11] Larissa, [09:11] Bruno, [09:12] Diego, [09:13] Diego, [09:13] Larissa, [09:14] Marcos, [09:28] Bruno, [09:30] Bruno
- Código: `src/server.ts`, `src/config/database.ts`, `prisma/schema.prisma`, `package.json` (seção `scripts`)
