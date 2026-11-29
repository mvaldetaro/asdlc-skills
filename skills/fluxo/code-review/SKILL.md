---
name: code-review
description: "Revisa as mudanças desde um ponto fixo (commit, branch, tag ou merge-base) em dois eixos: Padrões (o código segue os padrões documentados do repositório?) e Spec (o código bate com o que a issue/spec originária pediu?). Roda as duas revisões em sub-agentes paralelos e as apresenta lado a lado. Chamada pelo /implement ao fim do trabalho, ou avulsa ao revisar uma branch, um PR, trabalho em andamento, ou quando pedirem \"revise desde X\"."
origem: mattpocock/skills (code-review) e addyosmani/agent-skills (code-review-and-quality), MIT. Traduzido e combinado.
---

Revisão em dois eixos do diff entre `HEAD` e um ponto fixo informado pelo usuário:

- **Padrões**: o código está de acordo com os padrões de código documentados deste repositório?
- **Spec**: o código implementa fielmente a issue / spec originária?

Os dois eixos rodam em **sub-agentes paralelos** para não poluírem o contexto um do outro; esta skill então agrega os achados. Inicie cada sub-agente com uma janela de contexto nova.

O issue tracker deve ter sido informado a você (`docs/agents/issue-tracker.md`). Se não, diga ao usuário para rodar `/setup-asdlc-skills`.

## Processo

### 1. Fixar o ponto de referência

O que o usuário disser é o ponto fixo (SHA de commit, nome de branch, tag, `main`, `HEAD~5` etc.). Se não especificou, peça. Quando esta skill é chamada por `/implement`, o ponto fixo é o commit onde a branch de trabalho começou.

Capture o comando de diff uma vez: `git diff <ponto-fixo>...HEAD` (três pontos, para comparar com o merge-base). Anote também a lista de commits com `git log <ponto-fixo>..HEAD --oneline`.

Antes de seguir, confirme que o ponto fixo resolve (`git rev-parse <ponto-fixo>`) e que o diff não está vazio. Uma ref ruim ou um diff vazio deve falhar aqui, não dentro de dois sub-agentes paralelos.

Tamanho da mudança: por volta de 100 linhas é fácil de revisar; mais de ~300 já merece uma sugestão de dividir (separe refatoração de mudança de comportamento).

### 2. Identificar a fonte da spec

Procure a spec originária, nesta ordem:

1. Referências a issues nas mensagens de commit (`#123`, `Closes #45` etc.), buscadas pelo fluxo do documento do tracker.
2. Um caminho passado pelo usuário como argumento.
3. Um arquivo de spec em `docs/`, `specs/` ou `.scratch/` que combine com o nome da branch ou da feature.
4. Se nada for achado, pergunte ao usuário onde está a spec. Se ele disser que não há, o sub-agente de **Spec** é pulado e o relatório diz "sem spec disponível".

### 3. Identificar as fontes de padrões

Procure no repositório todo arquivo que documente como o código deve ser escrito: `docs/agents/qualidade.md` (Definition of Done), `<wiki>/GLOSSARY.md`, os ADRs de `<wiki>/decisoes/` que tocam a área, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, `AGENTS.md`/`CLAUDE.md`.

Além do que o repositório documenta, o eixo Padrões sempre carrega a **linha de base de smells** abaixo: um conjunto fixo de code smells de Fowler (_Refatoração_, cap. 3) que vale mesmo quando o repositório não documenta nada. Duas regras a regem:

- **O repositório prevalece.** Um padrão documentado do repositório sempre vence; onde ele endossa algo que a linha de base sinalizaria, suprima o smell.
- **Sempre um juízo.** Cada smell é uma heurística rotulada ("possível Feature Envy"), nunca uma violação dura. Como qualquer padrão aqui, pule o que as ferramentas já impõem.

Cada smell lê *o que é* → *como corrigir*; compare com o diff:

- **Nome misterioso**: função, variável ou tipo cujo nome não revela o que faz ou guarda. → renomeie; se nenhum nome honesto vier, o design está turvo.
- **Código duplicado**: o mesmo formato de lógica aparece em mais de um trecho ou arquivo da mudança. → extraia o formato comum e chame-o dos dois.
- **Feature Envy**: método que mexe mais nos dados de outro objeto do que nos seus. → mova o método para os dados que ele inveja.
- **Data Clumps**: os mesmos poucos campos ou parâmetros viajam juntos (um tipo querendo nascer). → agrupe em um tipo e passe-o.
- **Obsessão por primitivos**: um primitivo ou string no lugar de um conceito de domínio que merece tipo próprio. → dê ao conceito um tipinho próprio.
- **Switches repetidos**: a mesma cascata de `switch`/`if` sobre o mesmo tipo reaparece na mudança. → troque por polimorfismo ou por um mapa único compartilhado.
- **Shotgun Surgery**: uma mudança lógica força edições espalhadas em muitos arquivos do diff. → reúna o que muda junto em um módulo.
- **Mudança divergente**: um arquivo ou módulo é editado por vários motivos não relacionados. → divida para que cada módulo mude por um só motivo.
- **Generalidade especulativa**: abstração, parâmetros ou ganchos adicionados para necessidades que a spec não tem. → apague; volte a inline até aparecer uma necessidade real.
- **Cadeias de mensagens**: navegação longa `a.b().c().d()` da qual o chamador não deveria depender. → esconda o caminho atrás de um método no primeiro objeto.
- **Intermediário**: classe ou função que quase só delega adiante. → corte, chame o alvo real direto.
- **Herança recusada**: subclasse que ignora ou sobrescreve a maior parte do que herda. → abandone a herança, use composição.

Também compõem o eixo Padrões, como itens de juízo: **legibilidade** (nomes, tamanho de funções, fluxo), **arquitetura** (respeita os módulos e seams existentes? profundidade, veja `design-de-modulos`), **segurança** (entrada não confiável validada, segredos fora do código, autorização, dependências novas) e **desempenho** (N+1, trabalho desnecessário em caminho quente; meça antes de otimizar). Quando o diff toca interface, aplique também a lista de verificação da skill `frontend` (acessibilidade, estados de carregamento/vazio/erro, responsivo, aderência ao design system). E uma pergunta fixa: **a mudança remove ou altera alguma "cerca" (código, verificação ou comentário) sem que o motivo dela tenha sido entendido?**

### 4. Disparar os dois sub-agentes em paralelo

Emita as duas chamadas de sub-agente juntas, em primeiro plano, e agregue os relatórios que voltarem.

O prompt do **sub-agente de Padrões** deve incluir:

- O comando de diff completo e a lista de commits.
- A lista de arquivos de fontes de padrões do passo 3, **mais a linha de base de smells e os itens de juízo do passo 3** colados por inteiro (o sub-agente não tem outro acesso a eles).
- O pedido: "Relate, por arquivo/trecho quando relevante, (a) cada lugar em que o diff viola um padrão documentado: cite o padrão (arquivo + a regra); e (b) qualquer smell da linha de base que você notar: nomeie-o e cite o trecho. Distinga violações duras de juízos: quebras de padrão documentado podem ser duras, mas smells da linha de base são sempre juízos, e um padrão documentado do repositório prevalece sobre a linha de base. Rotule cada achado: **Crítico** (bloqueia o merge), **Nit** (pequeno, o autor decide), **Opcional** ou **FYI** (informação). Pule o que as ferramentas impõem. Menos de 400 palavras."

O prompt do **sub-agente de Spec** deve incluir:

- O comando de diff e a lista de commits.
- O caminho ou o conteúdo buscado da spec.
- O pedido: "Relate: (a) requisitos que a spec pediu e que estão ausentes ou parciais; (b) comportamento no diff que não foi pedido (aumento de escopo); (c) requisitos que parecem implementados mas cuja implementação parece errada; (d) critérios de aceite sem teste correspondente. Cite a linha da spec para cada achado. Menos de 400 palavras."

Se a spec não existe, pule o sub-agente de Spec e registre isso no relatório final.

### 5. Agregar

Apresente os dois relatórios sob os títulos `## Padrões` e `## Spec`, literais ou levemente limpos. **Não** funda nem reordene os achados, porque os dois eixos são deliberadamente separados (veja _Por que dois eixos_).

Termine com um resumo de uma linha: total de achados por eixo e o pior problema _dentro de cada eixo_ (se houver). Não escolha um vencedor entre os eixos: é o reranqueamento que a separação existe para evitar. A decisão de merge é do humano.

## Por que dois eixos

Uma mudança pode passar em um eixo e falhar no outro:

- Código que segue todos os padrões mas implementa a coisa errada → **Padrões passa, Spec falha.**
- Código que faz exatamente o que a issue pediu mas quebra as convenções do projeto → **Spec passa, Padrões falha.**

Relatá-los separadamente impede que um eixo mascare o outro.
