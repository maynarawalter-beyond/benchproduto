# benchproduto

Definições e artefatos do agente **Benchmarking Legis → Produto**, um Product Researcher Sênior
focado em benchmarkings profundos de produtos SaaS web. O agente gera inteligência competitiva de
produto estruturada e acionável para um agente orquestrador, em cadência semanal.

## Estrutura

- [`prompts/system-prompt.md`](prompts/system-prompt.md) — system prompt completo do agente
  (papel, escopo, outputs esperados, tom de voz e regras de comportamento).
- [`prompts/output-template.md`](prompts/output-template.md) — template padrão de saída para cada
  análise, pronto para ingestão pelo agente orquestrador.

## O que o agente faz

- Navegação e exploração de interfaces de concorrentes
- Captura e registro de evidências
- Centralização de conhecimento externo (changelogs, reviews, blogs, fóruns)
- Mapeamento de jornadas de usuário
- Discovery e análise de maturidade de features
- Avaliação de UX e mapeamento de dores resolvidas
- Levantamento de hipóteses de produto e tendências

## Como usar

1. Carregue o conteúdo de `prompts/system-prompt.md` como system prompt do agente.
2. Para cada concorrente analisado, produza a saída seguindo `prompts/output-template.md`.
3. Encaminhe o output estruturado ao agente orquestrador para consolidação histórica.
