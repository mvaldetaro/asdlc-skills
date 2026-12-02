---
name: scopes
description: "Quebra uma ideia inicial ampla e vaga em escopos menores para sessões independentes de discovery."
disable-model-invocation: true
origem: Escrita nova para este pacote.
---

# Definir escopos iniciais

Use esta skill no início de um projeto ou iniciativa quando o pedido ainda é amplo e vago demais para caber em uma única `/discovery`. O objetivo é alinhar o mínimo necessário para repartir a ideia em escopos menores de valor, prontos para serem aprofundados um a um com `/discovery-scope`.

## 1. Entender o terreno e alinhar o mínimo

Inspecione o repositório antes de perguntar: veja se é um projeto do zero ou um sistema existente, leia `<wiki>/README.md` se houver, e confira se já existem mapas em `.scratch/escopos/`.

Se o pedido estiver vago a ponto de permitir divisões incompatíveis, faça **uma rodada enxuta** (2 a 4 perguntas objetivas) focada apenas no que define o recorte:

- **Quem usa**: quais são os atores ou perfis principais?
- **Marco inicial**: qual problema ou jornada precisa funcionar primeiro para o projeto gerar valor?
- **Fora de cogitação agora**: o que fica explicitamente fora desta iniciativa ou da v1?
- **Ponto de partida**: se o workspace não deixar claro, parte do zero ou sobre algo existente?

Declare em seguida a síntese do pedido em uma frase, as suposições assumidas e o diagnóstico:

- **Cabe em um único escopo** (um único ator/jornada principal com decisões acopladas) → dispense o mapa e oriente o usuário a iniciar direto com `/discovery`.
- **Pede múltiplos escopos** (atores distintos, capacidades verificáveis em separado, ondas de entrega ou decisões que competem pela mesma conversa) → siga para o passo 2.

**Critério de conclusão:** atores, objetivo global, premissas de contorno e decisão de dividir confirmados com o usuário.

## 2. Propor o mapa de escopos

Fatie por **capacidades coesas ou jornadas de ponta a ponta** com resultado observável para quem usa — sempre recortes que caibam em uma única sessão de discovery, mantendo decisões técnicas e detalhamento de spec para `/discovery-scope` e `/plan`.

Se houver escopos demais para o início do projeto, organize em **ondas** (ex.: *Núcleo v1* e *Expansões futuras*) e detalhe primeiro a onda inicial. Indique explicitamente qual escopo deve ser o **ponto de partida recomendado** (a menor fatia que valida o núcleo do projeto ou destrava as demais).

Para cada escopo, informe:

- **ID** estável em kebab-case;
- **Nome** curto;
- **Resultado** observável para quem usa;
- **Limite**: o que entra e o que fica explicitamente fora deste recorte;
- **Depende de**: outros IDs, se houver;
- **Principais incertezas**: 1 a 3 perguntas ou riscos que a sabatina de discovery precisa resolver.

Registre lacunas como incertezas em aberto em vez de preenchê-las com suposições.

**Critério de conclusão:** usuário aprovou o recorte, os limites, as dependências e o ponto de partida.

## 3. Salvar o mapa temporário

Quando houver divisão em múltiplos escopos, proponha salvar o mapa em `.scratch/escopos/<slug-do-projeto>.md` para guiar as sessões seguintes de discovery (caso o usuário prefira, entregue apenas na conversa e encerre).

Com confirmação, grave o arquivo neste formato:

```markdown
# Mapa de escopos: <nome>

> Artefato temporário criado por `/scopes`. `/discovery-scope` marca o recorte em discovery e `/plan` o marca como planejado. O mapa é removido após todos os recortes virarem specs.

## Contexto do projeto

- **Objetivo global:** <2–3 linhas resumindo o projeto e para quem é>
- **Premissas e fora de escopo global:** <restrições combinadas e o que fica fora da iniciativa inteira>
- **Ponto de partida recomendado:** <id> — <por quê>

| ID | Nome | Status | Depende de |
|---|---|---|---|
| <id> | <nome> | pendente | <ids ou —> |

## <id>: <nome>

**Resultado:** <resultado observável>

**Limite:** <dentro e fora>

**Principais incertezas:**
- <incerteza 1>
- <incerteza 2>
```

Mantenha este arquivo apenas em `.scratch/escopos/` como memória de trabalho temporária (fora da `<wiki>` e fora do git). Ao encerrar:

1. Informe o caminho salvo e recomende iniciar o primeiro escopo em uma sessão limpa com `/discovery-scope .scratch/escopos/<slug-do-projeto>.md <id-inicial>`.
2. Se `docs/agents/` ainda não existir no repositório, lembre o usuário de rodar `/setup-asdlc-skills` antes de começar a discovery e o planejamento.
