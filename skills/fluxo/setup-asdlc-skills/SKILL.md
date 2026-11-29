---
name: setup-asdlc-skills
description: "Configura este repositório para o pacote asdlc-skills: issue tracker, labels, localização e convenções da wiki e comandos de qualidade. Rode uma vez por repositório antes das demais skills de fluxo."
disable-model-invocation: true
origem: mattpocock/skills (setup-matt-pocock-skills), MIT. Adaptado e traduzido.
---

# Setup do asdlc-skills

Prepara a configuração por repositório que as skills de fluxo assumem:

- **Issue tracker**: onde vivem issues e specs (GitHub por padrão; markdown local também é suportado)
- **Labels de triagem**: as strings usadas para os papéis de categoria e de estado
- **Wiki**: onde fica a raiz da wiki (`<wiki>`), com `README.md`, `LOG.md`, `GLOSSARY.md` e as pastas de conhecimento, e quais convenções ela já segue
- **Qualidade**: os comandos de typecheck, teste, lint e build, e a Definition of Done do projeto

Esta é uma skill guiada por conversa, não um script determinístico. Explore, apresente o que achou, confirme com o usuário e só então escreva.

## Processo

### 1. Explorar

Olhe o repositório atual para entender o ponto de partida. Leia o que existir; não presuma:

- `git remote -v` e `.git/config`: é um repositório GitHub? Qual?
- `gh auth status`: o `gh` está instalado e autenticado?
- `AGENTS.md` e `CLAUDE.md` na raiz: algum existe? Já há uma seção `## Skills de agentes`?
- **Wiki existente**: procure diretórios com `README.md` mais algumas das pastas `decisoes/`, `dominios/`, `evidencias/`, `operacao/`. Leia o `README.md`, uma página de cada pasta e o `LOG.md` (ou o equivalente) para descobrir as **convenções reais**: idioma, nomes de arquivo, se as decisões são numeradas, se há frontmatter, como as fontes são citadas, como evidências são registradas. Sinais de monorepo: pode haver uma wiki por app.
- `GLOSSARY.md` e as convenções legadas (`CONTEXT.md`, `docs/adr/`): se existirem, ofereça migrar com `git mv`.
- `docs/agents/`: já existe saída anterior desta skill?
- `.scratch/`: sinal de que um tracker em markdown local já é usado
- A skill `triagem` está instalada? (é parte deste pacote, então normalmente sim.) Isso decide se a Seção B roda inteira.
- `package.json` (scripts), `Makefile`, `.github/workflows/`: quais comandos de typecheck, teste, lint e build existem?

### 2. Apresentar achados e perguntar

Resuma o que existe e o que falta. Depois percorra as seções em ordem, **uma seção, uma resposta, a próxima**. Comece cada seção pela resposta recomendada, para o usuário aceitar com uma palavra. Dê uma explicação de uma linha só quando a escolha realmente se ramifica; pule a seção quando a exploração já a resolveu.

**Seção A: Issue tracker.** Padrão: GitHub (uso do `gh`). Se o `git remote` aponta para GitHub, proponha isso. Alternativas: markdown local (`.scratch/<feature>/`, bom para projetos solo ou sem remoto) ou "outro" (Jira, Linear etc.: peça ao usuário um parágrafo descrevendo o fluxo e registre como prosa livre). Um tracker GitHub precisa de repositório alcançável: confirme com `gh repo view` dentro do diretório; se falhar, pare e diga o que falta.

**Seção B: Labels de triagem.** Pule esta seção se a `triagem` não está instalada. Senão, pergunte exatamente uma coisa:

> Quer manter as labels padrão? (recomendado: **sim**)

Os padrões são dois papéis de **categoria** (`bug`, `enhancement`) e cinco de **estado** (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`), cada string igual ao nome do papel. Com **sim**, escreva-os como estão. Só se o usuário disser não (em geral porque o tracker já usa outros nomes, por exemplo `bug:triage` para `needs-triage`), colete as substituições para que a `triagem` aplique as labels existentes em vez de criar duplicatas.

**Seção C: Wiki.** Duas decisões:

1. **Raiz da wiki (`<wiki>`)**. Se a exploração achou uma wiki, é ela (em monorepo com várias, registre uma por app e diga qual vale para qual pasta). Se não achou, proponha `docs/wiki/`.
2. **Convenções**. Se há wiki existente, **respeite as convenções dela** onde não conflitam com as deste pacote e registre-as em `docs/agents/wiki.md`. O pacote exige três coisas, e o setup propõe a migração de uma wiki existente que ainda não as segue (sempre em lote revisável por diff, nunca em silêncio): **frontmatter** em toda página, **ADRs numerados** (`0001-slug.md`) e **`LOG.md`** na raiz. O log segue o padrão de Karpathy: só o que aconteceu e quando, nunca o registro de consolidação. Uma pasta `historico/` existente deixa de existir nesse layout: proponha redistribuir o conteúdo (o commit de onde recuperar cada fonte retirada vai no `fontes` das páginas que a absorveram; o restante, para `operacao/` ou descarte) e só aja com a aprovação do usuário.

O layout padrão (o padrão LLM-wiki: o LLM mantém as páginas, o humano revisa), escrito sem perguntar quando a wiki ainda não existe:

```
<wiki>/
├── README.md        # índice e ponto de entrada (catálogo de todas as páginas)
├── LOG.md           # log cronológico, só de acréscimo (ingest, consulta, lint)
├── GLOSSARY.md      # linguagem ubíqua do projeto
├── decisoes/        # ADRs numerados: por que decidimos
├── dominios/        # contratos e modelo por assunto/contexto (DDD)
├── evidencias/      # provas datadas e fontes brutas: nunca editadas
└── operacao/        # guias, runbooks, ambiente, lições aprendidas
```

**Seção D: Qualidade.** Proponha, a partir do que a exploração achou, os comandos de typecheck, teste de um arquivo, suíte completa, lint e build. Proponha a Definition of Done padrão (modelo `qualidade.md`) e deixe o usuário ajustar uma vez; depois ela é usada sem renegociação.

**Seção E: Idioma.** Padrão: português do Brasil para toda documentação, issues e mensagens de PR geradas pelas skills. Identificadores de código seguem a convenção do projeto.

**Seção F: Padrões de código (opcional).** Se não existe `CODING_STANDARDS.md`, pergunte exatamente uma coisa: "Quer criar o `CODING_STANDARDS.md` inicial agora? (recomendado: **sim**)". Em caso positivo, termine o setup e diga ao usuário para rodar `/setup-code-standards` (uma skill que só o usuário invoca não chama outra). Esse arquivo é lido na revisão, então **não** o referencie no `AGENTS.md`/`CLAUDE.md`; o caminho dele vai em `docs/agents/qualidade.md`.

### 3. Confirmar e editar

Mostre ao usuário o rascunho de:

- O bloco `## Skills de agentes` para `CLAUDE.md` ou `AGENTS.md` (regra de seleção no passo 4)
- O conteúdo de `docs/agents/issue-tracker.md`, `triage-labels.md`, `wiki.md` e `qualidade.md`

Deixe-o editar antes de escrever.

### 4. Escrever

**Escolha o arquivo:**

- Se `CLAUDE.md` existe, edite-o.
- Senão, se `AGENTS.md` existe, edite-o.
- Se nenhum existe, pergunte qual criar; não decida pelo usuário.
- Nunca crie `AGENTS.md` se `CLAUDE.md` já existe (nem o inverso).

Se já houver um bloco `## Skills de agentes`, atualize-o no lugar em vez de duplicar. Não sobrescreva edições do usuário no restante do arquivo. Este arquivo é o **schema** da wiki: é o que transforma o agente em mantenedor disciplinado em vez de um chatbot genérico. Mantenha-o curto: só ponteiros.

```markdown
## Skills de agentes

### Issue tracker

[resumo de uma linha de onde as issues vivem]. Ver `docs/agents/issue-tracker.md`.

### Labels de triagem

[resumo de uma linha do vocabulário de labels]. Ver `docs/agents/triage-labels.md`.

### Wiki

Wiki em `<wiki>/` (índice em `<wiki>/README.md`, linguagem em `<wiki>/GLOSSARY.md`). Ver `docs/agents/wiki.md`.

### Qualidade

[resumo dos comandos e da Definition of Done]. Ver `docs/agents/qualidade.md`.
```

Depois escreva os arquivos usando os modelos desta pasta como ponto de partida:

- [modelos/issue-tracker-github.md](./modelos/issue-tracker-github.md)
- [modelos/issue-tracker-local.md](./modelos/issue-tracker-local.md)
- [modelos/triage-labels.md](./modelos/triage-labels.md)
- [modelos/wiki.md](./modelos/wiki.md)
- [modelos/qualidade.md](./modelos/qualidade.md)
- [modelos/wiki-readme.md](./modelos/wiki-readme.md) (só se a wiki ainda não tem `README.md`)

Se a wiki ainda não existe, crie `<wiki>/README.md` (modelo `wiki-readme.md`) e `<wiki>/LOG.md` com o cabeçalho. Com tracker GitHub, crie as labels que faltarem (`gh label create`). Para "outro" tracker, escreva `issue-tracker.md` do zero com a descrição do usuário.

### 5. Concluir

Diga ao usuário que o setup terminou e quais skills passam a ler esses arquivos. Lembre que ele pode editar `docs/agents/*.md` à mão depois; rodar esta skill de novo só é necessário para trocar de tracker ou recomeçar.
