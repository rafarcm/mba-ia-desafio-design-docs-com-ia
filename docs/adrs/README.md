# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) da feature **Sistema de Webhooks de Notificação de Pedidos**.
Cada decisão arquitetural relevante é registrada em um arquivo individual, no formato MADR adaptado para português, nomeado como `ADR-NNN-titulo-em-kebab-case.md`.

| ADR | Decisão | Status |
| --- | --- | --- |
| [ADR-001](ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL, na mesma transação do `changeStatus` | Aceito |
| [ADR-002](ADR-002-worker-separado-em-polling.md) | Worker em processo separado, em polling de 2 segundos | Aceito |
| [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial (5 tentativas) e DLQ em tabela separada | Aceito |
| [ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint e rotação com grace period de 24 h | Aceito |
| [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com `X-Event-Id` para deduplicação | Aceito |
| [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso máximo dos padrões existentes do projeto | Aceito |
| [ADR-007](ADR-007-payload-enxuto-com-snapshot-na-insercao.md) | Payload enxuto, renderizado como snapshot na inserção (decisão secundária) | Aceito |

A rastreabilidade de cada decisão está em [`docs/TRACKER.md`](../TRACKER.md).
