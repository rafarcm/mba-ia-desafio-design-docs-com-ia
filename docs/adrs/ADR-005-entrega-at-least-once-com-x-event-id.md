# ADR-005: Garantia de entrega at-least-once com `X-Event-Id` para deduplicação no cliente

## Status

Aceito

## Metadados

- **Data:** reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
- **Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior, Plataforma), com ressalva registrada por Sofia (Segurança) e compromisso de documentação de Marcos (PM)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md), [FDD](../FDD.md)

## Contexto

Com outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), worker em polling ([ADR-002](ADR-002-worker-separado-em-polling.md)) e retry ([ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)), existem cenários em que o mesmo evento é enviado mais de uma vez:

- O cliente processa a requisição, mas a resposta não chega em 10 s ([09:42] Diego) e o worker agenda retry.
- O worker cai depois do envio e antes de marcar o evento como entregue.
- Um ADMIN faz replay de um item da DLQ que o cliente, na verdade, já tinha processado.

É preciso declarar qual garantia a plataforma oferece e como o cliente lida com duplicatas ([09:24] Diego, [09:25] Bruno).

## Fatores de decisão

- Nenhum evento commitado pode ser perdido silenciosamente.
- Complexidade compatível com o time e com o prazo de três sprints ([09:46] Larissa).
- Aderência ao que o mercado pratica e os clientes já conhecem ([09:25] Diego).

## Decisão

1. A plataforma garante entrega **at-least-once**: o cliente pode receber o mesmo evento mais de uma vez e precisa estar preparado ([09:24] Diego).
2. Cada evento recebe um **UUID gerado no momento em que entra na outbox**, enviado no header **`X-Event-Id`** ([09:25] Diego). O valor é único por evento e se mantém em todos os retries e replays do mesmo evento.
3. O cliente **deduplica pelo `event_id`** do lado dele ([09:25] Diego).
4. O comportamento é documentado com destaque no portal do desenvolvedor ([09:26] Marcos).
5. Decisão registrada por Larissa: "at-least-once com X-Event-Id pra dedup do lado do cliente" ([09:26] Larissa).

O UUID usa a biblioteca `uuid` já presente no projeto (`package.json`), a mesma usada para gerar o `X-Request-Id` em `src/middlewares/request-logger.middleware.ts`.

## Alternativas Consideradas

### Exactly-once

- **Descrição:** garantir que cada evento seja processado exatamente uma vez pelo cliente.
- **Por que foi descartada:** exigiria coordenação dos dois lados e "fica muito mais complexo"; at-least-once com `event_id` "resolve 99% dos casos" e é o que Stripe e GitHub fazem ([09:25] Diego).

### At-most-once (enviar uma vez, sem retry)

- **Descrição:** nunca reenviar, aceitando perda. (alternativa plausível, não discutida explicitamente na reunião)
- **Por que foi descartada:** contradiz a política de retry de 5 tentativas decidida em [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md) e o objetivo de tirar o cliente do polling ([09:00] Marcos).

## Consequências

**Positivas**
- Nenhum evento commitado é perdido: ou é entregue, ou termina na DLQ com evidência.
- Implementação simples do lado da plataforma.
- Modelo conhecido pelos clientes (mesmo padrão de Stripe e GitHub).

**Negativas**
- Transfere para o cliente a responsabilidade de deduplicar, ponto levantado por Sofia ([09:25] Sofia).
- Clientes que ignorarem o `X-Event-Id` podem processar eventos em duplicidade.
- O `X-Event-Id` precisa ser estável: o replay da DLQ não pode gerar um novo id (regra detalhada no [FDD](../FDD.md)).

**Trade-off aceito:** troca-se a comodidade do cliente (não precisar deduplicar) por uma implementação simples e confiável, sem perda de eventos, mitigando com documentação destacada no portal.

## Referências

- Transcrição: [09:00] Marcos, [09:24] Diego, [09:25] Bruno, [09:25] Diego, [09:25] Sofia, [09:26] Marcos, [09:26] Larissa, [09:42] Diego, [09:46] Larissa
- Código: `package.json` (dependência `uuid`), `src/middlewares/request-logger.middleware.ts`
