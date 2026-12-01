---
name: code-slop
description: Remove code slop gerado por IA e limpa o estilo do código. Use ao limpar alterações de uma branch para remover excessos e alinhar ao estilo do repositório.
origem: cursor-team-kit/skills/deslop/SKILL.md (deslop), MIT. Traduzido e adaptado.
---

# Remover code slop de IA

Verifique o diff em relação à base da branch e remova o code slop gerado por IA introduzido na branch. A base é a branch base do PR; senão, a branch da qual esta foi criada; senão, a branch padrão do repositório. Inclua alterações não commitadas.

## Áreas de foco

- Comentários extras desnecessários ou inconsistentes com o estilo local
- Checagens defensivas ou blocos try/catch anormais para caminhos de código confiáveis
- Casts para `any` usados apenas para contornar problemas de tipagem
- Código com aninhamento profundo que deveria ser simplificado com early returns
- Outros padrões inconsistentes com o arquivo e a codebase ao redor

## Guardrails

- Mantenha o comportamento inalterado, a menos que esteja corrigindo um bug claro.
- Prefira edições mínimas e focadas em vez de reescritas amplas.
- Após editar, rode novamente as verificações que validaram a mudança.
- Mantenha o resumo final conciso (1 a 3 frases).