# asdlc-skills

**ASDLC** (*Agentic Software Development Life Cycle*, ciclo de vida de desenvolvimento de software com agentes): skills de agentes para um ciclo ágil e iterativo. 

## Instalação e setup

### 1. Instale as skills

```bash
npx skills@latest add mvaldetaro/asdlc-skills
```

O CLI lista as skills, detecta os agentes instalados (Claude Code, Codex ou OpenCode) e pergunta onde instalar; por padrão, no projeto atual.

### 2. Configure o repositório

Uma vez por repositório, rode `/setup-asdlc-skills`. Ele pergunta:

- o issue tracker (GitHub por padrão);
- as labels de triagem;
- onde fica a wiki;
- os comandos de qualidade.

E grava a configuração em `docs/agents/` e em um bloco `## Skills de agentes` no seu `CLAUDE.md` ou `AGENTS.md`. Se o repositório já tem uma wiki, as convenções dela são respeitadas onde não conflitam com as do pacote (frontmatter, ADRs numerados e `LOG.md`), e qualquer migração é proposta em lote revisável por diff.

### 3. Crie os padrões de código (opcional)

Ao final do passo 2, o setup oferece criar o `CODING_STANDARDS.md` com `/setup-code-standards` (também dá para rodar depois, quando quiser). A intenção não é documentar o óbvio: o arquivo guarda só os **juízos** do projeto — as regras que nenhuma verificação automática substitui, como consistência entre arquivos, "combina com o estilo ao redor" e quando abstrair. O que é mecânico (sintaxe, formatação, API proibida) não entra no documento: se o linter ou o compilador já cobrem, é redundante; se não cobrem, vira uma lista de verificações a construir (regra de linter, hook de pre-commit ou job de CI).

O resultado é lido pelo agente **revisor** no `/code-review`, não pelo agente de implementação, e fica referenciado só em `docs/agents/qualidade.md`.

### Atualização

Quando quiser trazer as skills para a última versão do pacote:

```bash
npx skills update -p
```

Rode na raiz do repositório onde as skills foram instaladas: com `-p` (`--project`), o CLI atualiza só as skills do projeto (use `-g` para as globais). Ele mexe apenas nos diretórios dos agentes; a configuração gerada pelo `/setup-asdlc-skills` em `docs/agents/` não é tocada. Depois, revise o diff e reinicie o agente, se ele não listar as skills atualizadas.

Mais detalhes em: [INSTALLATION.md](./INSTALLATION.md)

## Fluxo

Uma entrega (recurso novo, refatoração, correção) tem três momentos: preparação, loop de tarefas e fechamento.

```mermaid
flowchart LR
    subgraph prep["Preparação"]
        discovery["/discovery"] --> plan["/plan"] --> toTasks["/to-tasks"]
    end

    subgraph taskLoop["Loop de tarefas"]
        implement["/implement"] --> uat["UAT"] --> wiki["/wiki"] --> close["Fecha a issue"]
    end

    subgraph closing["Fechamento"]
        retro["/retro"] --> ship["/ship"]
    end

    toTasks --> implement
    close --> next{"Sobrou tarefa?"}
    next -- sim --> implement
    next -- não --> retro
```

### Preparação — uma sessão só

1. **`/discovery`** — você explica com o máximo de detalhe o que deve ser feito e qual é a entrega esperada; a sabatina afia o plano e já escreve glossário e decisões.
2. **`/plan`** — na mesma sessão, sintetiza a conversa em uma spec e a publica no tracker (issue do GitHub ou artefato local).
3. **`/to-tasks`** — ainda na mesma sessão, quebra a spec em tarefas tracer-bullet com bloqueios, como issues do GitHub, prontas para o `/implement`.

### Loop de tarefas — uma sessão por tarefa

Para cada tarefa gerada pelo `/to-tasks`, até a spec estar atendida:

1. **`/implement <número da tarefa>`** — em uma **sessão nova** por tarefa. Ele constrói por fatias verticais e já fecha com o seu próprio ciclo: `tdd` (uma fatia por vez), `frontend` (quando o trabalho toca interface), `/verify` (prova na coisa real), `/code-review` (Padrões e Spec, em paralelo) e o `uat` (aceite humano).
2. **UAT** — verificação humana com a skill `uat`: você confere a entrega pelo roteiro de aceitação e registra o parecer antes de fechar.
3. **`/wiki`** — com o UAT aprovado, absorve o que a tarefa gerou (decisão, evidência, plano encerrado).
4. **Fecha a issue** — você mesmo, ou o agente se você pedir. Depois, a próxima tarefa.

### Fechamento

1. **`/retro`** — com todas as tarefas concluídas e a spec atendida, retrospectiva para melhorar o ambiente do agente (orientação, verificações automáticas, padrões de código).
2. **`/ship`** — por fim, se o ambiente estiver configurado: Definition of Done, rollout, rollback e o corpo do PR único da entrega.

`/verify` e `/code-review` continuam disponíveis como comandos avulsos (reverificar antes de entregar, revisar o PR de outra pessoa). A dúvida "qual skill uso agora?" é do `/asdlc-help`.

### Skills de fluxo

| Skill | O que faz |
|---|---|
| `/setup-asdlc-skills` | Configura tracker, labels, wiki e qualidade (uma vez por repo) |
| `/setup-code-standards` | Cria o `CODING_STANDARDS.md` inicial, só com juízos (opcional) |
| `/discovery` | Sabatina implacável; afia o plano e escreve glossário e decisões na hora |
| `/plan` | Sintetiza a conversa em uma spec e publica no tracker |
| `/to-tasks` | Quebra em tarefas tracer-bullet com bloqueios, como issues do GitHub |
| `/implement` | Fatias verticais com TDD; fecha com `/verify` e `/code-review` |
| `/verify` | Prova na coisa real; guarda a evidência em `evidencias/` |
| `/code-review` | Dois eixos em sub-agentes paralelos: Padrões e Spec |
| `/ship` | Definition of Done, rollout, rollback, corpo do PR |
| `/wiki` | Ingest, consulta e lint da wiki |
| `/retro` | Retrospectiva: melhorias no ambiente do agente (orientação, verificações automáticas, padrões de código) |

### Fora do fluxo principal

| Skill | O que faz |
|---|---|
| `/triagem` | Triagem de issues que chegam brutas (bugs e pedidos que você não criou) |
| `/melhoria-de-arquitetura` | Oportunidades de aprofundamento de módulos, em relatório HTML |
| `/asdlc-help` | Roteador: qual skill uso agora? |
| `/scopes` | Quebra uma ideia inicial ampla e vaga em escopos menores para discovery; guarda o mapa temporário |
| `/discovery-scope` | Escolhe um recorte e conduz a discovery somente para ele |

### Disciplinas

Acionadas por você ou pelo próprio agente; as skills de fluxo as chamam quando preciso.

| Skill | O que faz |
|---|---|
| `sabatina` | Entrevista implacável sobre um plano, rodada a rodada |
| `modelagem-de-dominio` | Afina o vocabulário do domínio, escreve `GLOSSARY.md` e ADRs |
| `tdd` | Ciclo vermelho → verde nos seams combinados |
| `frontend` | Interfaces acessíveis, responsivas e fiéis ao design system |
| `uat` | UAT: roteiro do que o usuário deve conferir na entrega e parecer registrado na issue |
| `prototipo` | Protótipo descartável de lógica (HTML) ou de UI (variantes) |
| `diagnostico-de-bugs` | Laço de feedback apertado antes de qualquer hipótese |
| `design-de-modulos` | Vocabulário de módulo profundo, seam, adaptador |
| `/how` | Explica como um subsistema funciona, fluxo de execução e onde cada peça deve morar |
| `/why` | Investiga por que algo funciona assim a partir de commits, PRs e decisões |
| `code-slop` | Remove code slop gerado por IA e alinha ao estilo do repositório |
| `/no-comments` | Audita comentários no diff, elimina contornos e propõe codificar restrições |
| `/explicacao-visual` | Explica um tópico visualmente com diagramas, esboços de código e HTML |
| `handoff` | Documento para outro agente continuar o trabalho |
| `escrita-para-agentes` | Como escrever skills, `AGENTS.md` e `CLAUDE.md` |

Regra herdada do Matt: uma skill que só o usuário invoca pode chamar skills de disciplina, mas nunca outra skill que só o usuário invoca. Por isso `/verify` e `/code-review` são chamáveis também pelo agente: é o que permite ao `/implement` rodá-las.

## Sobre traduções das referências e termos técnicos

Termos técnicos consagrados foram mantidos de propósito:

- **seam** — ponto onde o comportamento pode ser trocado ou testado, de Michael Feathers.
- **tracer bullet** — abordagem que consiste em construir uma fatia fina e funcional, de ponta a ponta do sistema, logo no início, popularizada em O Programador Pragmático.
- **ADR** (*Architecture Decision Record*, registro de decisão de arquitetura) — documento curto que diz o que foi decidido e por quê, numerado em `decisoes/`.

## A wiki

A raiz (`<wiki>`) é configurada no setup; o layout padrão é:

```
<wiki>/
├── README.md        # índice e ponto de entrada
├── LOG.md           # log cronológico, só de acréscimo (ingest, consulta, lint)
├── GLOSSARY.md      # linguagem ubíqua (humanos e agentes falam a mesma língua)
├── decisoes/        # ADRs numerados: por que decidimos (inclui decisoes/fora-de-escopo/)
├── dominios/        # contratos e modelo por assunto ou contexto (DDD)
├── evidencias/      # provas datadas, nunca editadas
└── operacao/        # guias, runbooks, ambiente, lições aprendidas
```

Toda página leva frontmatter (`titulo`, `tipo`, `status`, `atualizado`, `fontes`, `verificacao`). O commit de onde recuperar uma fonte retirada vai no `fontes` da página que a absorveu, não no log.

A configuração das skills fica em `docs/agents/`: `issue-tracker.md`, `triage-labels.md`, `wiki.md` e `qualidade.md`. O `CODING_STANDARDS.md`, quando existe, é lido na revisão e referenciado só em `qualidade.md`, não no `AGENTS.md`.

### Como usar a wiki

Para ler, comece sempre pelo `README.md` da wiki (índice), depois o `GLOSSARY.md` e as últimas entradas do `LOG.md` (`grep "^## \[" LOG.md | tail -5`). Para escrever, deixe as skills fazerem; você revisa o diff:

| Quero | Comando |
|---|---|
| Criar a wiki e a configuração do repositório | `/setup-asdlc-skills` |
| Alinhar um plano e já registrar termos e decisões | `/discovery` (escreve `GLOSSARY.md` e ADRs na hora) |
| Guardar a prova de que algo funciona | `/verify` (grava em `evidencias/`; roda também ao fim do `/implement`) |
| Absorver uma fonte nova: decisão, evidência, plano encerrado | `/wiki` (ingest) |
| Perguntar algo sobre o projeto a partir da wiki | `/wiki consulta <pergunta>` |
| Checar a saúde: contradições, páginas órfãs, frontmatter, segredos | `/wiki lint` |
| Registrar um pedido rejeitado | `/triagem` (grava em `decisoes/fora-de-escopo/`) |

Rotina sugerida: rode `/wiki` após o UAT de cada tarefa e `/wiki lint` ao fim de cada feature. Cada operação acrescenta uma entrada ao `LOG.md` (`## [AAAA-MM-DD] ingest | título`) e atualiza o índice. As mudanças na wiki devem ir em commit separado (`docs: ...`), revisável por diff. `evidencias/` nunca é editada.

## Labels de triagem

Usadas pela `/triagem` e pelo `/to-tasks`; as strings podem ser trocadas no setup (`docs/agents/triage-labels.md`). Toda issue triada leva uma label de categoria e uma de estado.

| Tipo | Label | Significado |
|---|---|---|
| Categoria | `bug` | Algo está quebrado |
| Categoria | `enhancement` | Funcionalidade nova ou melhoria |
| Estado | `needs-triage` | O mantenedor precisa avaliar |
| Estado | `needs-info` | Aguardando mais informação de quem reportou |
| Estado | `ready-for-agent` | Totalmente especificada; um agente pode fazer sem supervisão |
| Estado | `ready-for-human` | Exige implementação humana |
| Estado | `wontfix` | Não será feita (se for um enhancement rejeitado, o motivo fica em `decisoes/fora-de-escopo/`) |

As tarefas geradas por `/to-tasks` já nascem com `ready-for-agent`.

## Boas práticas embutidas

| Prática | Onde mora |
|---|---|
| Alinhar os requisitos primeiro | `/discovery`, `/plan` |
| Domain driven design | `modelagem-de-dominio`, `GLOSSARY.md`, `dominios/` |
| TDD e fatias verticais pequenas | `tdd`, `/to-tasks`, `/implement` |
| Registrar por que decidiu | ADRs numerados em `decisoes/` |
| Saber por que a cerca está lá | `/plan`, `/implement`, `/code-review` |
| Provar na coisa real | `/verify` e `evidencias/` |
| Aprendizado contínuo | `/retro`, a cada ciclo |
| O Programador Pragmático | tracer bullets, passos pequenos, "faça a mudança fácil", sem janelas quebradas (verificações automáticas sugeridas pela `/retro`) |

## Fora do pacote, de propósito

`wayfinder`, `implement-spec`, `wizard`, `teach`, `to-questionnaire`, `research` e, do Addy, as skills de acessibilidade (auditoria), desempenho, observabilidade, CI/CD e API: pesadas, dependentes de stack ou pouco usadas. A acessibilidade e o desempenho essenciais já aparecem como listas em `frontend`, `/code-review` e `/ship`. Podem entrar depois.

## MCPs que complementam o pacote

Opcionais: nenhuma skill depende deles, mas duas fontes de informação que o agente não tem sozinho aumentam a qualidade do `/implement`, do `/verify` e da `frontend`.

### Context7: documentação atualizada das bibliotecas

[Context7](https://context7.com) entrega ao agente a documentação e os exemplos de código **da versão** da biblioteca que o projeto usa, em vez do que o modelo lembra do treinamento. O servidor expõe duas ferramentas: `resolve-library-id` (nome da biblioteca para um ID, como `/vercel/next.js`) e `query-docs` (documentação para uma pergunta, com `version` e `language` opcionais).

Onde ajuda:

- `/plan` e `/implement`: confirmar a API certa antes de decidir ou escrever, sem inventar função que não existe ou que mudou de assinatura.
- `frontend` e `diagnostico-de-bugs`: conferir o comportamento documentado de um componente ou de uma biblioteca.
- `/code-review`: checar se o diff usa a biblioteca como a versão instalada espera.

Instalação (exemplo para Claude Code, servidor local com chave criada no dashboard do Context7):

```bash
claude mcp add --scope user context7 -- npx -y @upstash/context7-mcp --api-key SUA_CHAVE
```

Há também conexão remota com OAuth (endpoint `https://mcp.context7.com/mcp/oauth`) e o atalho `npx ctx7 setup`. Para os demais clientes (Cursor, VS Code, Codex, Gemini CLI, Claude Desktop e outros), veja [a lista de clientes](https://context7.com/docs/resources/all-clients).

### Chrome DevTools MCP: o navegador real ao alcance do agente

O [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) permite ao agente controlar e inspecionar um Chrome em execução: gravar traces de desempenho, analisar requisições de rede, ler o console (com stack traces mapeados para o código-fonte), tirar capturas de tela e automatizar ações via Puppeteer. Também traz skills próprias (acessibilidade, LCP, vazamento de memória, cookies e sessão).

Onde ajuda:

- `/verify`: a prova na coisa real para interface, com console, rede e — quando a mudança é visual — o par antes/depois curado como evidência em `evidencias/`; as demais capturas ficam no diretório temporário do usuário.
- `frontend`: percorrer a página, conferir os breakpoints (320, 768, 1024 e 1440 px) e auditar acessibilidade.
- `diagnostico-de-bugs`: montar o laço de feedback de um bug de UI (reproduzir, capturar o erro, repetir).
- `/ship`: checar desempenho antes da entrega.

Configuração mínima no cliente MCP:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

No Claude Code, também dá para instalar como plugin: `/plugin marketplace add ChromeDevTools/chrome-devtools-mcp` e depois `/plugin install chrome-devtools-mcp@chrome-devtools-plugins`. Requer Node.js (LTS) e Chrome estável.

Cuidados:

- O servidor expõe o conteúdo do navegador ao agente: não abra nele páginas com dados pessoais ou sensíveis que você não queira compartilhar.
- A coleta de estatísticas de uso vem **ativada por padrão** (desligue com `--no-usage-statistics`), e as ferramentas de desempenho podem enviar URLs à API CrUX do Google (desligue com `--no-performance-crux`).
- O suporte oficial é apenas para Google Chrome e Chrome for Testing.

## Licença

MIT. Veja [LICENSE](LICENSE) e [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) para as atribuições obrigatórias de Matt Pocock, Addy Osmani, Dex Horthy, Cursor e Lauren Tan.
