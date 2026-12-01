# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period de 24 h

## Status

Aceito

## Metadados

- **Data:** reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
- **Decisores:** Sofia (Engenheira de Segurança), Larissa (Tech Lead), com contribuições de Bruno e Diego
- **Relacionados:** [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-007](ADR-007-payload-enxuto-com-snapshot-na-insercao.md), [FDD](../FDD.md)

## Contexto

Os webhooks levam dados de pedidos para endpoints fora da nossa infraestrutura. O cliente precisa conseguir verificar que a requisição veio da plataforma e que o payload não foi adulterado no caminho ([09:19] Sofia).

O histórico reforça o cuidado: já houve cliente que vazou secret em log da própria aplicação ([09:22] Diego).

Hoje o projeto não tem nenhum mecanismo de assinatura de saída. O logger (`src/shared/logger/index.ts`) já faz redaction de `authorization`, `password`, `token` e similares, mas não conhece nenhum campo de secret de webhook.

## Fatores de decisão

- Autenticidade e integridade do payload ([09:19] Sofia).
- Padrão de mercado com biblioteca disponível em qualquer stack de cliente ([09:20] Sofia).
- Limitar o raio de impacto de um vazamento ([09:21] Sofia).
- Permitir troca de secret sem janela de indisponibilidade para o cliente ([09:21] Sofia).

## Decisão

1. Cada envio é assinado com **HMAC-SHA256 sobre o corpo do request**, e a assinatura vai no header **`X-Signature`** ([09:20] Sofia, [09:22] Sofia).
2. **Uma secret por endpoint de webhook**, nunca uma secret global da plataforma ([09:21] Sofia). A configuração do webhook guarda url, secret, `customer_id` e estado ativo ([09:21] Bruno).
3. A secret é **gerada pela plataforma** e devolvida ao cliente na criação do webhook ([09:31] Marcos).
4. **Rotação via API**: o cliente pede uma nova secret; a antiga continua válida em paralelo por **24 horas** e depois deixa de valer ([09:21] Sofia, [09:22] Sofia).
5. **TLS obrigatório**: a URL cadastrada precisa ser `https`; `http` é recusado com erro de validação no schema Zod ([09:23] Sofia). Sofia deixou claro que isso é validação, não decisão arquitetural; está aqui por contexto.
6. O código de HMAC e de geração de secret passa por **revisão de segurança da Sofia**, com pelo menos dois dias úteis reservados antes do deploy ([09:46] Sofia).

## Alternativas Consideradas

### Secret global da plataforma

- **Descrição:** uma única secret compartilhada para assinar os webhooks de todos os clientes.
- **Por que foi descartada:** "se vaza uma, vaza tudo" ([09:21] Sofia).

### Secret sem rotação (troca imediata)

- **Descrição:** ao trocar a secret, a antiga deixa de valer no mesmo instante. (alternativa plausível, não discutida explicitamente na reunião; é o oposto do que foi decidido)
- **Por que foi descartada:** obrigaria o cliente a atualizar todos os seus sistemas no mesmo instante da troca; o grace period de 24 h existe para dar tempo de migrar ([09:21] Sofia).

### Enviar sem assinatura, confiando apenas no TLS

- **Descrição:** usar só HTTPS como garantia. (alternativa plausível, não discutida na reunião)
- **Por que foi descartada:** TLS protege o canal, mas não prova ao cliente que o remetente é a plataforma; qualquer um que conheça a URL poderia enviar eventos falsos. Por isso o requisito explícito de "validar que a requisição veio realmente da gente" ([09:19] Sofia).

## Consequências

**Positivas**
- O cliente valida origem e integridade com bibliotecas padrão de HMAC-SHA256.
- Vazamento de uma secret afeta só um endpoint de um cliente.
- Rotação sem downtime para o cliente.

**Negativas**
- A plataforma precisa guardar a secret de forma recuperável, porque o HMAC exige a secret original para assinar. A forma de armazenamento (texto puro ou cifrado em repouso) não foi definida na reunião e está nas questões em aberto do [RFC](../RFC.md).
- Durante o grace period, o worker precisa produzir assinatura válida para as duas secrets. O formato exato do header nessa janela não foi definido na reunião; a proposta está no [FDD](../FDD.md) e precisa de validação da Sofia.
- A assinatura cobre apenas o corpo, conforme decidido. O header `X-Timestamp` não é assinado; o corpo carrega o seu próprio `timestamp` assinado ([ADR-007](ADR-007-payload-enxuto-com-snapshot-na-insercao.md)).
- O logger precisa passar a mascarar campos de secret, alterando a lista `redactPaths` de `src/shared/logger/index.ts`.

**Trade-off aceito:** aceita-se o custo de gerenciar uma secret por endpoint, com rotação e janela dupla, em troca de isolamento de vazamentos e de um mecanismo de verificação que qualquer cliente sério já sabe implementar.

## Referências

- Transcrição: [09:19] Sofia, [09:20] Sofia, [09:21] Sofia, [09:21] Bruno, [09:22] Diego, [09:22] Sofia, [09:23] Sofia, [09:31] Marcos, [09:46] Sofia
- Código: `src/shared/logger/index.ts` (lista `redactPaths`)
