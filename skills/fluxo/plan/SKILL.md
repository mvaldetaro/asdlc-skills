---
name: plan
description: "Transforma a conversa atual em uma spec e a publica no issue tracker do projeto: sem entrevista, só a síntese do que já foi discutido."
disable-model-invocation: true
origem: mattpocock/skills (to-spec) e addyosmani/agent-skills (spec-driven-development), MIT. Traduzido e combinado.
---

Esta skill pega o contexto da conversa atual e o seu entendimento do código e produz uma spec. **NÃO** entreviste o usuário; apenas sintetize o que você já sabe. Se faltar entendimento, o caminho é voltar a `/discovery`.

Quando o usuário passar um mapa de escopos temporário e um ID (gerado por `/scopes` e escolhido em `/discovery-scope`), leia o recorte correspondente e mantenha a spec dentro de seu limite.

O issue tracker e o vocabulário de labels devem ter sido informados a você (`docs/agents/issue-tracker.md`). Se não, diga ao usuário para rodar `/setup-asdlc-skills`.

## Processo

1. Explore o repositório para entender o estado atual do código, se ainda não o fez. Leia `<wiki>/README.md` primeiro para achar o que importa. Use o vocabulário do glossário (`<wiki>/GLOSSARY.md`) em toda a spec e respeite os ADRs da área que você vai tocar.

2. **Liste as suposições.** Antes de escrever a spec, escreva o que você está assumindo (tipo de aplicação, stack, escopo, ambiente) e peça ao usuário para corrigir o que estiver errado. Suposições não declaradas são a origem da maioria das specs que dão errado.

3. **Cercas existentes.** Para cada coisa que a spec muda ou remove, descubra por que ela está lá antes de planejar mexer (procure ADRs, histórico do git, issues antigas, `<wiki>/LOG.md`). Se ninguém sabe, registre isso como risco na spec. Não remova uma cerca sem saber o que ela segura.

4. Esboce os **seams** (pontos de fronteira pública) em que a feature será testada. Prefira os seams existentes aos novos. Use o seam mais alto possível. Se forem necessários novos, proponha-os no ponto mais alto que conseguir. Quanto menos seams no código, melhor: o número ideal é um. Confirme com o usuário que esses seams batem com a expectativa dele. (O vocabulário de seam, módulo e profundidade está na skill `design-de-modulos`.)

5. Escreva a spec usando o modelo abaixo e publique-a no issue tracker do projeto. Aplique a label `ready-for-agent`; não é necessária triagem adicional.

6. **Se o pedido agrupa várias capacidades testáveis de forma independente** (por exemplo identidade, faturamento, notificações, relatórios), não escreva uma spec gigante. Proponha antes um **mapa de capacidades** pequeno e revisável (módulos com id estável em kebab-case, o que cada um faz, de quem depende, ordem de construção, sem ciclos) e espere aprovação. Depois escreva uma spec por módulo, em ordem de dependência.

7. Se esta spec veio de `.scratch/escopos/<slug>.md`, depois de publicá-la altere apenas o status daquele ID para `planejado`. Se todos estiverem `planejado`, remova o mapa temporário; ele já foi absorvido pelas specs. Caso contrário, informe quais IDs ainda estão pendentes ou em discovery.

<modelo-de-spec>

## Problema

O problema que o usuário enfrenta, do ponto de vista do usuário.

## Solução

A solução para o problema, do ponto de vista do usuário.

## Histórias de usuário

Uma lista LONGA e numerada de histórias de usuário. Cada uma no formato:

1. Como <ator>, quero <funcionalidade>, para que <benefício>

<exemplo-de-historia>
1. Como cliente de um banco pelo celular, quero ver o saldo das minhas contas, para tomar decisões melhores sobre meus gastos
</exemplo-de-historia>

A lista deve ser extremamente abrangente e cobrir todos os aspectos da feature.

## Decisões de implementação

Uma lista das decisões de implementação tomadas. Pode incluir:

- Os módulos que serão construídos ou modificados
- As interfaces desses módulos que serão modificadas
- Esclarecimentos técnicos do desenvolvedor
- Decisões arquiteturais
- Mudanças de schema
- Contratos de API
- Interações específicas

NÃO inclua caminhos de arquivo nem trechos de código específicos. Eles ficam desatualizados muito rápido.

Exceção: se um protótipo produziu um trecho que codifica uma decisão com mais precisão que a prosa (máquina de estados, reducer, schema, forma de um tipo), inclua-o dentro da decisão relevante e anote brevemente que veio de um protótipo. Corte para as partes ricas em decisão, não um demo funcional, só o essencial.

## Decisões de teste

Uma lista das decisões de teste tomadas. Inclua:

- Uma descrição do que faz um bom teste (testar só comportamento externo, não detalhes de implementação)
- Quais módulos serão testados, e em quais seams
- Arte prévia dos testes (testes similares já existentes no código)

## Limites

Três listas curtas:

- **Sempre**: o que o agente faz sem perguntar (rodar testes antes de commitar, seguir convenções de nomenclatura)
- **Perguntar antes**: o que exige aprovação humana (mudar schema, adicionar dependência, alterar CI)
- **Nunca**: o que está proibido (commitar segredos, editar `<wiki>/evidencias/`, remover testes que falham)

## Fora de escopo

Uma descrição das coisas que estão fora do escopo desta spec.

## Notas adicionais

Quaisquer outras notas sobre a feature.

</modelo-de-spec>
