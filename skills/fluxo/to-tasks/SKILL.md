---
name: to-tasks
description: "Quebra um plano, spec ou a conversa atual em tarefas tracer-bullet, cada uma declarando suas arestas de bloqueio, publicadas como issues no tracker configurado (GitHub por padrão)."
disable-model-invocation: true
origem: mattpocock/skills (to-tickets) e addyosmani/agent-skills (planning-and-task-breakdown), MIT. Traduzido e combinado.
---

# Para tarefas

Quebre um plano, spec ou conversa em um conjunto de **tarefas**: fatias verticais tracer-bullet, cada uma declarando as tarefas que a **bloqueiam**. Publique-as como issues.

O issue tracker e o vocabulário de labels devem ter sido informados a você (`docs/agents/issue-tracker.md`). Se não, diga ao usuário para rodar `/setup-asdlc-skills`.

## Processo

### 1. Reunir contexto

Trabalhe a partir do que já está no contexto da conversa. Se o usuário passar uma referência (caminho de spec, número ou URL de issue) como argumento, busque-a e leia o corpo completo e os comentários.

### 2. Explorar o código (opcional)

Se você ainda não explorou o código, faça-o para entender o estado atual. Títulos e descrições das tarefas devem usar o vocabulário do glossário do projeto (`<wiki>/GLOSSARY.md`) e respeitar os ADRs da área que você vai tocar.

Procure oportunidades de preparar o código (prefactoring) para facilitar a implementação. "Faça a mudança ficar fácil, depois faça a mudança fácil."

### 3. Rascunhar fatias verticais

Quebre o trabalho em tarefas **tracer bullet**.

<regras-de-fatia-vertical>

- Cada fatia corta um caminho estreito mas COMPLETO por todas as camadas (schema, API, UI, testes): vertical, NÃO uma fatia horizontal de uma só camada
- Uma fatia concluída é demonstrável ou verificável sozinha
- Cada fatia tem o tamanho que cabe em uma única janela de contexto nova
- Qualquer prefactoring vem primeiro
- Tamanho: XS (1 arquivo), S (1-2), M (3-5), L (5-8). **XL (8+ arquivos) é grande demais: quebre mais.** Se o título precisa de "e" para descrever a tarefa, ela provavelmente são duas.
- Ordene para falhar cedo: tarefas de maior risco ou incerteza vêm antes

</regras-de-fatia-vertical>

Dê a cada tarefa suas **arestas de bloqueio**: as outras tarefas que precisam terminar antes que ela comece. Uma tarefa sem bloqueadoras pode começar imediatamente.

Para cada tarefa, registre também:

- **Áreas tocadas**: as camadas ou módulos que a tarefa altera, no vocabulário do glossário (por exemplo, "rota de status da API, painel de status do portal, testes da rota"). Não use caminhos de arquivo. A lista serve de conferência do tamanho: se as áreas já sugerem mais de 8 arquivos, a tarefa é XL e deve ser quebrada.
- **Riscos e restrições**: incerteza ou limite externo que pode quebrar a tarefa (por exemplo, um limite de taxa de uma API). Omita quando não houver. Todo risco que impõe um comportamento também vira critério de aceite. Tarefas com risco registrado entram cedo na ordenação ("falhar cedo").
- **Verificação concreta**: enumere os casos que o teste cobre (estados, bordas, erros) e cite a referência de aceite quando houver (mock aprovado, contrato, spec).

**Refatorações amplas são a exceção ao fatiamento vertical.** Uma **refatoração ampla** é uma mudança mecânica única (renomear uma coluna, retipar um símbolo compartilhado) cujo **raio de explosão** se espalha pelo código todo, então uma única edição quebra milhares de pontos de chamada de uma vez e nenhuma fatia vertical consegue ficar verde. Não force isso em um tracer bullet; sequencie como **expandir–contrair**. Primeiro expanda: adicione a forma nova ao lado da antiga para que nada quebre. Depois migre os pontos de chamada em lotes dimensionados pelo raio de explosão (por pacote, por diretório), cada lote sua própria tarefa bloqueada pela expansão, mantendo o CI verde entre lotes porque a forma antiga ainda existe. Por fim contraia: apague a forma antiga quando nenhum chamador restar, em uma tarefa bloqueada por todos os lotes de migração. Quando nem os lotes ficam verdes sozinhos, mantenha a sequência mas deixe-os compartilhar uma branch de integração, bloqueando uma tarefa final de integrar-e-verificar; o verde só é prometido ali.

### 4. Questionar o usuário

Apresente a divisão proposta como lista numerada. Para cada tarefa, mostre:

- **Título**: nome curto e descritivo
- **Bloqueada por**: quais outras tarefas (se houver) precisam terminar antes
- **O que entrega**: o comportamento ponta a ponta que a tarefa faz funcionar
- **Áreas tocadas**: as camadas ou módulos que ela altera
- **Riscos e restrições**: apenas quando houver

Acrescente **pontos de verificação** (checkpoints) a cada 2 ou 3 tarefas: todos os testes passam, o build passa, o fluxo principal funciona ponta a ponta, revisão humana antes de seguir.

Pergunte ao usuário:

- A granularidade parece certa? (grossa demais / fina demais)
- As arestas de bloqueio estão corretas: cada tarefa depende só do que realmente a trava?
- Alguma tarefa deve ser fundida ou dividida mais?
- Os riscos e restrições estão completos, e os que impõem comportamento viraram critérios de aceite?

Itere até o usuário aprovar a divisão.

### 5. Publicar as tarefas no tracker configurado

Publique as tarefas aprovadas. **Como** depende do tracker que `/setup-asdlc-skills` configurou; as tarefas são as mesmas, só muda o formato das arestas de bloqueio:

- **Arquivos locais** → escreva um arquivo por tarefa em `.scratch/<slug-da-feature>/issues/<NN>-<slug>.md`, numerados a partir de `01` em ordem de dependência (bloqueadoras primeiro). O campo "Bloqueada por" de cada arquivo lista os números/títulos de que depende. Use o modelo de arquivo abaixo: uma tarefa por arquivo, nunca um arquivo combinado.
- **Tracker real (GitHub, Linear, …)** → publique uma issue por tarefa em ordem de dependência (bloqueadoras primeiro), para que as arestas de bloqueio de cada tarefa possam referenciar identificadores reais. Use a relação nativa de bloqueio da plataforma quando existir (no GitHub, as dependências de issues, veja `issue-tracker.md`); senão, preencha "Bloqueada por" com as issues bloqueadoras. Se a origem era uma issue existente, torne cada tarefa sua sub-issue. Aplique a label `ready-for-agent`, salvo instrução em contrário; as tarefas são pegáveis por agente por construção.

Trabalhe pela **fronteira**: qualquer tarefa cujas bloqueadoras estão todas concluídas. Para uma cadeia puramente linear, isso significa de cima para baixo.

NÃO feche nem modifique nenhuma issue pai.

<modelo-de-tarefa-local>

# <NN>: <Título da tarefa>

**Origem**: a spec, issue ou conversa de onde a tarefa saiu, com a data quando houver.

**Áreas tocadas**: as camadas ou módulos que a tarefa altera, no vocabulário do glossário, sem caminhos de arquivo.

**O que construir:** o comportamento ponta a ponta que esta tarefa faz funcionar, do ponto de vista do usuário, não uma lista de implementação camada por camada.

**Bloqueada por:** os números/títulos das tarefas que a travam, ou "Nenhuma (pode começar imediatamente)".

**Status:** ready-for-agent

- [ ] Critério de aceite 1
- [ ] Critério de aceite 2

**Verificação:**

- [ ] Teste focado: <comando do projeto>
- [ ] Comportamento observável em execução: <o que olhar>

</modelo-de-tarefa-local>

<modelo-de-issue>

## Origem

O título da issue pai seguido da referência dela no tracker.

## O que construir

O comportamento ponta a ponta que esta tarefa faz funcionar, do ponto de vista do usuário, não implementação camada por camada.

## Áreas tocadas

As camadas ou módulos que a tarefa altera, no vocabulário do glossário, sem caminhos de arquivo.

## Critérios de aceite

- [ ] Critério 1
- [ ] Critério 2

## Riscos e restrições

Incerteza ou limite externo que pode quebrar a tarefa. Omita esta seção se não houver. Todo risco que impõe um comportamento também aparece como critério de aceite.

## Verificação

- [ ] Teste focado: <comando do projeto>
- [ ] Comportamento observável em execução: <o que olhar>

## Bloqueada por

- Uma referência a cada tarefa bloqueadora, ou "Nenhuma (pode começar imediatamente)". Omita esta seção quando as bloqueadoras foram definidas como arestas nativas.

</modelo-de-issue>

Em qualquer formato, evite caminhos de arquivo e trechos de código específicos: ficam desatualizados rápido. Exceção: se um protótipo produziu um trecho que codifica uma decisão com mais precisão que a prosa (máquina de estados, reducer, schema, forma de um tipo), inclua-o e anote brevemente que veio de um protótipo. Corte para as partes ricas em decisão, não um demo funcional, só o essencial.
