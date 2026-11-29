# Instalação do asdlc-skills

Formas de instalar o `asdlc-skills` em **Claude Code**, **Codex** e **OpenCode**.

## Requisitos

- Node.js 22.20 ou superior (para rodar o `npx skills`)
- Git (e, para repositórios privados, credenciais de Git, SSH ou o GitHub CLI autenticado)
- O agente que você vai usar (Claude Code, Codex ou OpenCode)

## Instalação interativa

```bash
npx skills@latest add mvaldetaro/asdlc-skills
```

O CLI lista as skills, detecta os agentes instalados e pergunta onde instalar. Por padrão a instalação é **no projeto atual**; com `-g` ela vale para todos os projetos.

## Instalar para um agente só

Use `-a` (`--agent`) para escolher o agente e `--skill '*'` para instalar todas as skills do pacote. O `-y` pula as confirmações.

> Evite `--all`: ele instala todas as skills em **todos** os agentes.

### Claude Code

```bash
# No projeto atual (.claude/skills/)
npx skills add mvaldetaro/asdlc-skills --skill '*' -a claude-code -y

# Global, para todos os projetos (~/.claude/skills/)
npx skills add mvaldetaro/asdlc-skills --skill '*' -a claude-code -g -y
```

### Codex

```bash
# No projeto atual (.agents/skills/)
npx skills add mvaldetaro/asdlc-skills --skill '*' -a codex -y

# Global, para todos os projetos (~/.agents/skills/)
npx skills add mvaldetaro/asdlc-skills --skill '*' -a codex -g -y
```

### OpenCode

```bash
# No projeto atual (.agents/skills/)
npx skills add mvaldetaro/asdlc-skills --skill '*' -a opencode -y

# Global, para todos os projetos (~/.config/opencode/skills/)
npx skills add mvaldetaro/asdlc-skills --skill '*' -a opencode -g -y
```

### Mais de um agente

```bash
npx skills add mvaldetaro/asdlc-skills --skill '*' -a claude-code -a codex -a opencode -y
```

No escopo de projeto, Codex e OpenCode usam a mesma pasta (`.agents/skills/`), então instalar para os dois não duplica arquivos.

| Agente | `-a` | Pasta no projeto | Pasta global (`-g`) |
|---|---|---|---|
| Claude Code | `claude-code` | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `codex` | `.agents/skills/` | `~/.agents/skills/` |
| OpenCode | `opencode` | `.agents/skills/` | `~/.config/opencode/skills/` |

## Instalar só algumas skills

```bash
# Ver o que o pacote contém, sem instalar
npx skills add mvaldetaro/asdlc-skills --list

# Escolher skills por nome
npx skills add mvaldetaro/asdlc-skills -a claude-code \
  --skill setup-asdlc-skills --skill discovery --skill plan
```

As skills de fluxo chamam skills de disciplina. Se instalar só um subconjunto, mantenha ao menos este **núcleo**, para o fluxo principal funcionar:

```bash
npx skills add mvaldetaro/asdlc-skills -a claude-code \
  --skill setup-asdlc-skills --skill discovery --skill plan --skill to-tasks \
  --skill implement --skill verify --skill code-review --skill ship --skill wiki \
  --skill sabatina --skill modelagem-de-dominio --skill tdd \
  --skill design-de-modulos --skill diagnostico-de-bugs
```

Acrescente conforme precisar: `frontend` (trabalho com interface), `triagem`, `melhoria-de-arquitetura`, `retro`, `setup-code-standards`, `prototipo`, `passagem-de-contexto`, `escrita-para-agentes` e `asdlc-help`.

## Fontes alternativas

```bash
# Fixar uma versão (tag ou commit)
npx skills add mvaldetaro/asdlc-skills@v0.1.0 --skill '*' -a claude-code -y

# URL completa do GitHub
npx skills add https://github.com/mvaldetaro/asdlc-skills --skill '*' -a codex -y

# SSH (qualquer host Git, inclusive repositório privado)
npx skills add git@github.com:mvaldetaro/asdlc-skills.git --skill '*' -a opencode -y

# GitLab
npx skills add https://gitlab.com/<org>/asdlc-skills --skill '*' -a claude-code -y

# Cópia local (clone ou zip descompactado)
npx skills add ./asdlc-skills --skill '*' -a claude-code -y
```

Repositórios privados usam a mesma sintaxe: o CLI aproveita as credenciais de Git, o GitHub CLI autenticado ou o SSH que você já tem.

## Experimentar sem instalar

```bash
# Imprime o prompt da skill, para colar no agente
npx skills use mvaldetaro/asdlc-skills@discovery

# Abre o agente já com a skill
npx skills use mvaldetaro/asdlc-skills@discovery --agent claude-code
```

## Cópia em vez de symlink

Por padrão o CLI guarda uma cópia canônica e cria symlinks para cada agente (uma só fonte da verdade, atualização simples). Se o seu ambiente não suporta symlinks, use `--copy`:

```bash
npx skills add mvaldetaro/asdlc-skills --skill '*' -a claude-code --copy -y
```

## Instalação manual (sem o CLI)

Cada skill é uma pasta com um `SKILL.md`. No repositório elas ficam agrupadas em `skills/fluxo/` e `skills/disciplinas/`; para instalar à mão, copie **cada pasta de skill** (achatada) para a pasta do agente:

```bash
git clone https://github.com/mvaldetaro/asdlc-skills.git
cd asdlc-skills

# Escolha o destino:
DEST=.claude/skills                  # Claude Code, projeto
# DEST=~/.claude/skills              # Claude Code, global
# DEST=.agents/skills                # Codex ou OpenCode, projeto
# DEST=~/.agents/skills              # Codex, global
# DEST=~/.config/opencode/skills     # OpenCode, global

mkdir -p "$DEST"
for d in skills/*/*/; do cp -R "${d%/}" "$DEST/"; done
```

Rode a partir do diretório do clone; `DEST` relativo (`.claude/skills`) vale para o projeto em que você executar o comando, então ajuste o caminho se estiver fora dele.

## Depois de instalar

1. Reinicie o agente, se ele não listar as skills novas.
2. Confira o que foi instalado: `npx skills list` (use `-g` para as globais e `-a <agente>` para filtrar).
3. Em cada repositório, rode o setup uma vez: `/setup-asdlc-skills` no Claude Code. Em Codex e OpenCode, invoque a skill pelo nome, conforme a documentação do agente.

## Atualizar e remover

```bash
npx skills check                              # há atualizações?
npx skills update                             # atualizar tudo
npx skills update discovery plan              # atualizar só algumas

npx skills remove discovery -a claude-code    # remover uma skill de um agente
npx skills remove --skill '*' -a codex        # remover todas de um agente
npx skills remove --global discovery          # remover do escopo global
```

## Conflito de nomes

Se outro pacote já instalado tem uma skill com o mesmo nome (por exemplo `plan` ou `implement`), instalar a segunda sobrescreve a primeira. Instale a nossa sob outro nome com `--rename` (funciona com **uma** skill por vez):

```bash
npx skills add mvaldetaro/asdlc-skills --skill plan --rename asdlc-plan -a claude-code
```

Atenção: as skills do pacote chamam umas às outras pelo nome original (o `implement`, por exemplo, chama `tdd`, `verify` e `code-review`). Renomear uma skill que as outras chamam quebra essa referência. Prefira renomear a skill de **outro** pacote, ou renomear aqui só skills que ninguém chama (como `asdlc-help`).

## Telemetria

O CLI coleta dados de uso anônimos. Para desligar:

```bash
export DISABLE_TELEMETRY=1   # ou DO_NOT_TRACK=1
```