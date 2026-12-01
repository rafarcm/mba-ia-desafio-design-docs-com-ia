# ADR-007: Payload enxuto, renderizado como snapshot no momento da inserção na outbox

## Status

Aceito

## Metadados

- **Data:** reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
- **Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior, Plataforma), Bruno (Engenheiro Pleno, Pedidos), Sofia (limite de tamanho e header adicional)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [FDD](../FDD.md)

> Decisão secundária. Formato de payload, headers e limite de tamanho não são decisões arquiteturais de primeira ordem ([09:24] Larissa), mas a escolha entre **snapshot na inserção** e **renderização no envio** muda o significado do evento e por isso foi registrada como ADR.

## Contexto

O evento na outbox pode guardar o payload já renderizado ou apenas o `order_id`, montando o corpo na hora do envio ([09:51] Bruno). Como o envio pode acontecer até cerca de 15 horas depois por causa do retry ([ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)), o pedido pode ter mudado várias vezes nesse intervalo.

Também era preciso definir o conteúdo do payload ([09:43] Marcos), os headers ([09:44] Marcos) e o que fazer com eventos grandes demais ([09:23] Sofia).

O model `Order` em `prisma/schema.prisma` tem os campos `id`, `orderNumber`, `customerId`, `status` e `totalCents`, entre outros; os itens ficam em `OrderItem`.

## Fatores de decisão

- O evento deve refletir o estado do pedido **no momento da mudança de status** ([09:52] Larissa).
- Payload pequeno e estável ([09:44] Bruno).
- O cliente tem como buscar detalhes por conta própria via `GET /orders/:id` ([09:43] Diego).

## Decisão

1. **Snapshot na inserção**: o payload é renderizado e gravado na outbox dentro da transação de `changeStatus` ([09:52] Larissa, [09:52] Diego, [09:52] Bruno).
2. **Payload JSON enxuto** com: `event_id`, `event_type` (`"order.status_changed"`), `timestamp` em ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido como `total_cents`. **Sem a lista de itens** ([09:43] Diego, [09:44] Bruno).
3. **Headers** do envio: `X-Event-Id`, `X-Signature`, `X-Timestamp` (momento do envio, para o cliente poder detectar replay attack), `Content-Type: application/json` ([09:44] Diego) e `X-Webhook-Id`, para o cliente com vários cadastros saber qual deles gerou o envio ([09:44] Sofia, [09:45] Diego).
4. **Limite de 64 KB**: evento acima disso não é enviado e é tratado como erro, nunca truncado ([09:23] Sofia, [09:24] Diego, [09:24] Larissa).

## Alternativas Consideradas

### Guardar só o `order_id` e renderizar no envio

- **Descrição:** o worker busca o pedido atual e monta o payload na hora de enviar ([09:51] Bruno).
- **Por que foi descartada:** se o pedido mudar entre a inserção e o envio, o evento passaria a descrever um estado diferente do que gerou a notificação; "senão tem caso esquisito" ([09:52] Larissa).

### Incluir os itens do pedido no payload

- **Descrição:** mandar o pedido completo. (alternativa citada e rejeitada na própria fala que definiu o payload)
- **Por que foi descartada:** "não manda items pra não inflar"; o cliente consulta `GET /orders/:id` se precisar ([09:43] Diego).

### Truncar eventos acima do limite

- **Descrição:** cortar o payload para caber no limite ([09:23] Sofia).
- **Por que foi descartada:** um evento desse tamanho indica que algo está errado; a preferência é falhar ([09:23] Sofia, [09:24] Larissa).

## Consequências

**Positivas**
- O evento é imutável e fiel ao momento da mudança; retries e replays enviam exatamente o mesmo corpo, o que mantém a assinatura e o `X-Event-Id` estáveis ([ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)).
- O worker não precisa consultar `orders` para enviar.
- Payload pequeno, muito abaixo de 64 KB ([09:24] Diego).

**Negativas**
- Mais dados por linha na outbox (o JSON completo do evento).
- Mudar o formato do payload no futuro exige cuidado com eventos já gravados com o formato antigo.
- O cliente que precisar dos itens faz uma chamada adicional a `GET /orders/:id`.

**Trade-off aceito:** paga-se um pouco de armazenamento e uma chamada extra do cliente, quando ele precisar de detalhes, em troca de eventos imutáveis, consistentes e baratos de reenviar.

## Referências

- Transcrição: [09:23] Sofia, [09:24] Diego, [09:24] Larissa, [09:43] Marcos, [09:43] Diego, [09:44] Bruno, [09:44] Marcos, [09:44] Diego, [09:44] Sofia, [09:45] Diego, [09:51] Bruno, [09:52] Larissa, [09:52] Diego, [09:52] Bruno
- Código: `prisma/schema.prisma` (models `Order` e `OrderItem`), `src/modules/orders/order.routes.ts` (rota `GET /:id`)
