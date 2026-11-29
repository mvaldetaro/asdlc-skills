---
name: setup-code-standards
description: "Cria o CODING_STANDARDS.md inicial do projeto: explora o código, pergunta ao usuário quais são os padrões e escreve só os juízos que nenhuma verificação automática substitui. Etapa opcional depois do /setup-asdlc-skills."
disable-model-invocation: true
origem: ideia própria, apoiada na categoria "padrões de código" da retro de mattpocock/skills (MIT) e no eixo Padrões do code-review.
---

# Setup dos padrões de código

Cria o `CODING_STANDARDS.md` inicial. O arquivo é lido pelo agente revisor (`/code-review`), **não** pelo agente de implementação: o revisor recebe um diff e tem a menor pressão de contexto, então é ele quem impõe os padrões. Por isso o documento tem um só trabalho: guardar os **juízos** do projeto, as regras que nenhuma verificação automática substitui.

Esta é uma skill guiada por conversa. Explore, proponha, confirme e só então escreva.

## O que entra e o que não entra

Classifique cada candidato a regra antes de escrevê-la:

- **Mecânica** (padrão sintático fixo, API proibida, formato de import, regra de localização de arquivo, formatação): **não entra no documento**. Se o linter, o formatador ou o compilador já impõem, é redundante. Se ainda não impõem, o certo é uma verificação determinística (regra no linter do repositório, hook de pre-commit ou job de CI). Anote-a numa lista de "verificações a construir" para o usuário.
- **Juízo** (consistência entre arquivos, "combina com o estilo ao redor", escolhas de design, quando abstrair, como tratar erros nas fronteiras): **entra**.
- **Já coberto pelo `/code-review`**: a linha de base de code smells (nome misterioso, código duplicado, Feature Envy e assim por diante) vive na skill `code-review`. Não a repita aqui.

## Processo

### 1. Explorar

Leia o que o repositório já diz, para não perguntar o que dá para descobrir:

- `CODING_STANDARDS.md`, `CONTRIBUTING.md`, `README`, `AGENTS.md`/`CLAUDE.md` e `docs/agents/qualidade.md`
- Configuração de linter, formatador, tipos e editor (`eslint`, `biome`, `prettier`, `tsconfig`, `.editorconfig` e equivalentes) e o CI: isso é o que já é **mecânico**
- Estrutura de pastas, nomes, padrões de componente/módulo, tratamento de erros, estilo dos testes, estado e acesso a dados: amostre arquivos recentes e variados para achar o padrão **dominante**
- `git log` para a convenção de commits
- `<wiki>/GLOSSARY.md` e as decisões em `<wiki>/decisoes/`, quando existirem: a linguagem de domínio e as escolhas já registradas orientam nomes e estrutura

Se já existe um `CODING_STANDARDS.md`, ofereça **revisá-lo** (podar o que virou mecânico, esclarecer o ambíguo, acrescentar o que falta) em vez de recomeçar.

### 2. Sabatina por áreas

Chame a ferramenta Skill com "sabatina" e percorra as áreas abaixo em rodadas, **só as que a exploração não resolveu e que importam a este projeto**. Cada pergunta traz o que você observou no código e a sua resposta recomendada, para o usuário aceitar com uma palavra:

- **Estrutura e organização**: onde cada tipo de código vive, como se agrupam arquivos, quando dividir um módulo
- **Nomes e linguagem de domínio**: convenções de nomes, uso dos termos do glossário
- **Fronteiras e erros**: onde validar entrada, como propagar e tratar erros, o que nunca engolir em silêncio
- **Tipos e contratos**: rigor de tipagem, onde ficam os contratos entre módulos e serviços
- **Testes**: o que testar e em quais seams, quando usar mocks, como nomear
- **Estado e dados** (interfaces): onde cada tipo de estado vive, como buscar dados
- **Interfaces públicas**: como desenhar e versionar APIs e módulos
- **Segurança e dados sensíveis**: segredos, autorização, entrada não confiável
- **Comentários e documentação**: quando comentar (o porquê, não o quê), o que documentar
- **Dependências**: quando adicionar uma biblioteca nova e como avaliá-la
- **Git**: tamanho de commits e PRs, mensagens

Pergunte também se o usuário quer uma seção de **princípios** (O Programador Pragmático: não se repetir, ortogonalidade, sem janelas quebradas, tracer bullets, fazer a mudança fácil). Se sim, escreva cada princípio como uma regra verificável na revisão, não como slogan.

Quando uma resposta do usuário for uma regra **mecânica**, diga isso e mande-a para a lista de verificações a construir.

### 3. Rascunhar

Escreva o rascunho. Princípios de escrita (veja a skill `escrita-para-agentes`):

- Uma regra por item, em frase positiva e imperativa ("Valide a entrada na borda do módulo"), seguida de uma linha **Por quê**. Exemplos curtos só onde a regra é ambígua sem eles.
- Cada regra deve poder ser conferida lendo um diff.
- Agrupe por área, com título por área. Sem preâmbulo, sem regras que o modelo já cumpre por padrão.
- Curto: o documento é lido a cada revisão. Passando de ~1.000 linhas, divida por área e deixe ponteiros de navegação.

Estrutura:

```markdown
# Padrões de código

Lido na revisão (`/code-review`). O que o linter, o formatador e o compilador já impõem não está aqui.

## <Área>

- **<Regra imperativa>.** Por quê: <uma linha>.
```

Mostre o rascunho e a lista de verificações a construir ao usuário, e deixe-o editar.

### 4. Escrever

Grave o `CODING_STANDARDS.md` na raiz do repositório (ou onde o usuário preferir).

**Referências:**

- Registre o caminho em `docs/agents/qualidade.md`, numa linha "Padrões de código", para o `/code-review` achá-lo.
- **Não** referencie o documento no `AGENTS.md`/`CLAUDE.md` por padrão: o implementador não precisa dele e esses arquivos devem guardar só ponteiros essenciais. Se o usuário quiser que o implementador também o consulte, ofereça uma única linha de ponteiro.

### 5. Concluir

Entregue ao usuário: o caminho do arquivo, a lista de verificações a construir (candidatas a regra de linter, hook ou job de CI) e a sugestão de rodar `/retro` depois de algumas sessões para podar e afinar os padrões com base em erros reais.
