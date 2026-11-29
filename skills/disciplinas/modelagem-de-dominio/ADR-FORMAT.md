# Formato de decisão (ADR)

Os ADRs vivem em `<wiki>/decisoes/` e usam **numeração sequencial**: `0001-slug.md`, `0002-slug.md` etc.

Crie o diretório `<wiki>/decisoes/` sob demanda: só quando o primeiro ADR for necessário.

## Modelo

```md
---
titulo: {Título curto da decisão}
tipo: adr
status: vigente
atualizado: AAAA-MM-DD
fontes: [#123, PR #130]
verificacao: "{o que foi conferido e o que não foi}"
---

# {Título curto da decisão}

{1 a 3 frases: qual é o contexto, o que decidimos e por quê.}
```

É só isso. Um ADR pode ser um único parágrafo. O valor está em registrar *que* uma decisão foi tomada e *por quê*, não em preencher seções. O campo `fontes` aponta para a issue, o PR, o commit ou a evidência que originou a decisão.

## Seções opcionais

Só inclua quando agregarem valor real. A maioria dos ADRs não precisa delas.

- **Contexto anterior**: quando a decisão substitui outra, o que valia antes e por que mudou
- **Alternativas consideradas**: só quando as alternativas rejeitadas valem ser lembradas
- **Consequências**: só quando efeitos a jusante não óbvios precisam ser destacados
- **Critérios para revisar**: quando a decisão tem um gatilho claro de reabertura

## Numeração

Procure em `<wiki>/decisoes/` o maior número existente e some um. Se a wiki já tem decisões sem número, as novas continuam a partir de `0001`; ofereça numerar as antigas com `git mv` (atualizando links e índice), só com a aprovação do usuário.

## Status

`status` vale `rascunho`, `vigente`, `substituido` ou `descontinuado`.

## Substituir um ADR

Nunca apague nem reescreva a decisão antiga. Crie um ADR novo, marque o antigo com `status: substituido` e `substituido_por: NNNN`, e atualize o índice em `<wiki>/README.md`.

## Quando oferecer uma decisão

As três condições precisam valer:

1. **Difícil de reverter**: o custo de mudar de ideia depois é significativo
2. **Surpreendente sem contexto**: um leitor futuro olhará o código e se perguntará "por que raios fizeram assim?"
3. **Resultado de um trade-off real**: havia alternativas genuínas e você escolheu uma por motivos específicos

Se a decisão é fácil de reverter, pule: você simplesmente reverte. Se não é surpreendente, ninguém vai se perguntar o porquê. Se não havia alternativa real, não há o que registrar além de "fizemos o óbvio".

### O que qualifica

- **Forma arquitetural.** "Usamos um monorepo." "O modelo de escrita usa event sourcing; o de leitura é projetado no Postgres."
- **Padrões de integração entre contextos.** "Pedidos e Faturamento se comunicam por eventos de domínio, não por HTTP síncrono."
- **Escolhas de tecnologia com lock-in.** Banco, fila de mensagens, provedor de autenticação, destino de deploy. Não toda biblioteca: só as que levariam um trimestre para trocar.
- **Contratos e pisos de qualidade.** "A cobertura mínima é 90% em cada uma das quatro métricas." O que é exigido, de onde vem a exigência e como se revisa.
- **Decisões de fronteira e escopo.** "Os dados de Cliente pertencem ao contexto Cliente; os outros contextos os referenciam só por ID." Os "nãos" explícitos valem tanto quanto os "sins".
- **Desvios deliberados do caminho óbvio.** "Usamos SQL manual em vez de ORM porque X." Qualquer coisa em que um leitor razoável presumiria o contrário. Isso impede o próximo engenheiro de "consertar" algo que foi deliberado (a cerca que alguém colocou de propósito).
- **Restrições invisíveis no código.** "Não podemos usar AWS por exigência de conformidade." "O tempo de resposta precisa ficar abaixo de 200 ms por contrato com a API do parceiro."
- **Alternativas rejeitadas quando a rejeição não é óbvia.** Se você considerou GraphQL e escolheu REST por motivos sutis, registre; senão alguém vai sugerir GraphQL de novo em seis meses.
