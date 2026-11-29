---
name: triagem
description: "Move issues pela máquina de estados de triagem: categoriza, verifica a alegação, faz sabatina se preciso e escreve briefs prontos para agente. Use para issues que você não criou (bugs e pedidos que chegam brutos)."
disable-model-invocation: true
origem: mattpocock/skills (triage), MIT. Traduzido; a parte de PRs externos foi retirada e o registro de fora de escopo foi movido para a wiki.
---

# Triagem

Mova as issues do issue tracker do projeto por uma pequena máquina de estados de papéis de triagem. Só triagem issues que **você não criou**: bugs e pedidos que chegam brutos. As tarefas geradas por `/to-tasks` já nascem prontas para agente; não as triagem.

Todo comentário ou issue postado no issue tracker durante a triagem **deve** começar com este aviso:

```
> *Gerado por IA durante a triagem.*
```

## Documentos de referência

- [BRIEF-PARA-AGENTE.md](BRIEF-PARA-AGENTE.md): como escrever briefs duráveis para agentes
- [FORA-DE-ESCOPO.md](FORA-DE-ESCOPO.md): como funciona a base de conhecimento de pedidos rejeitados

## Papéis

Dois papéis de **categoria**:

- `bug`: algo está quebrado
- `enhancement`: funcionalidade nova ou melhoria

Cinco papéis de **estado**:

- `needs-triage`: o mantenedor precisa avaliar
- `needs-info`: aguardando mais informação de quem reportou
- `ready-for-agent`: totalmente especificada, pronta para um agente sem supervisão
- `ready-for-human`: exige implementação humana
- `wontfix`: não será feita

Toda issue triada deve ter exatamente um papel de categoria e um de estado. Se papéis de estado conflitarem, sinalize e pergunte ao mantenedor antes de fazer qualquer outra coisa.

Estes são nomes canônicos de papéis. As strings de label realmente usadas no tracker podem diferir; o mapeamento deve ter sido informado a você (`docs/agents/triage-labels.md`). Se não, diga ao usuário para rodar `/setup-asdlc-skills`.

Transições de estado: uma issue sem label normalmente vai primeiro para `needs-triage`; dali vai para `needs-info`, `ready-for-agent`, `ready-for-human` ou `wontfix`. `needs-info` volta a `needs-triage` quando quem reportou responde. O mantenedor pode sobrescrever a qualquer momento; sinalize transições que pareçam incomuns e pergunte antes de seguir.

## Invocação

O mantenedor invoca `/triagem` e descreve em linguagem natural o que quer. Interprete o pedido e aja. Exemplos:

- "Mostre o que precisa da minha atenção"
- "Vamos olhar a #42"
- "Mova a #42 para ready-for-agent"
- "O que está pronto para os agentes pegarem?"

## Mostrar o que precisa de atenção

Consulte o issue tracker e apresente três grupos, do mais antigo ao mais novo:

1. **Sem label**: nunca triadas.
2. **`needs-triage`**: avaliação em andamento.
3. **`needs-info` com atividade de quem reportou desde as últimas notas de triagem**: precisam de reavaliação.

Mostre contagens e um resumo de uma linha por item. Deixe o mantenedor escolher.

## Triar uma issue específica

1. **Reúna contexto.** Leia a issue inteira (corpo, comentários, labels, autor, datas). Interprete as notas de triagem anteriores para não repetir perguntas já resolvidas. Explore o código usando o glossário do projeto e respeitando as decisões da área. Faça duas conferências no código: (a) **redundância**: procure uma implementação existente do comportamento pedido pelo conceito de domínio (não só pelas palavras do pedido) e relate onde procurou. Se achar, é um `wontfix` de "já implementado" (passo 5). (b) **rejeição anterior**: leia `<wiki>/decisoes/fora-de-escopo/*.md` e traga à tona qualquer uma parecida com este pedido.

2. **Recomende.** Diga ao mantenedor sua recomendação de categoria e estado com o raciocínio, mais um breve resumo do código relevante ao pedido (inclusive se já está implementado). Espere a orientação.

3. **Verifique a alegação.** Antes de qualquer sabatina, confira se a alegação se sustenta. Para um bug, reproduza-o a partir dos passos de quem reportou. Relate o que aconteceu: confirmado (com o caminho no código), falhou ou detalhe insuficiente (um forte sinal de `needs-info`). Uma verificação confirmada torna o brief para agente muito mais forte.

4. **Sabatina (se preciso).** Se o pedido precisa ser desenvolvido, chame a ferramenta Skill duas vezes, para "sabatina" e "modelagem-de-dominio", e leve-o à forma certa uma rodada de perguntas por vez, afinando termos de domínio e atualizando `GLOSSARY.md` e as decisões na hora, conforme elas se firmam.

5. **Aplique o resultado:**
   - `ready-for-agent`: poste um comentário com o brief para agente ([BRIEF-PARA-AGENTE.md](BRIEF-PARA-AGENTE.md)).
   - `ready-for-human`: mesma estrutura de um brief para agente, mas anote por que não pode ser delegada (juízos, acesso externo, decisões de design, testes manuais).
   - `needs-info`: poste notas de triagem (modelo abaixo).
   - Para `wontfix`, feche a issue, com o comentário dependendo do _motivo_:
     - **Já implementado**: a mudança já existe no código. Aponte onde ela vive; **não** escreva em `fora-de-escopo/` (essa base é para pedidos _rejeitados_, não para os já construídos).
     - **Rejeitado (bug)**: dê uma explicação educada e feche.
     - **Rejeitado (enhancement)**: escreva em `<wiki>/decisoes/fora-de-escopo/`, linke de um comentário e feche ([FORA-DE-ESCOPO.md](FORA-DE-ESCOPO.md)).
   - `needs-triage`: aplique o papel. Comentário opcional se houve progresso parcial.

Quando a triagem registrar algo na wiki (um pedido fora de escopo, por exemplo), acrescente a entrada correspondente ao índice e ao log da wiki.

## Troca rápida de estado

Se o mantenedor disser "mova a #42 para ready-for-agent", confie nele e aplique o papel direto. Confirme o que vai fazer (mudanças de papel, comentário, fechamento) e então aja. Pule a sabatina. Se mover para `ready-for-agent` sem sessão de sabatina, pergunte se ele quer escrever um brief para agente.

## Modelo de needs-info

```markdown
## Notas de triagem

**O que estabelecemos até agora:**

- ponto 1
- ponto 2

**O que ainda precisamos de você (@quem-reportou):**

- pergunta 1
- pergunta 2
```

Registre tudo o que foi resolvido na sabatina em "estabelecemos até agora" para o trabalho não se perder. As perguntas precisam ser específicas e acionáveis, nunca "por favor, envie mais informações".

## Retomar uma sessão anterior

Se já existem notas de triagem na issue, leia-as, confira se quem reportou respondeu alguma pergunta pendente e apresente um quadro atualizado antes de continuar. Não repita perguntas já resolvidas.
