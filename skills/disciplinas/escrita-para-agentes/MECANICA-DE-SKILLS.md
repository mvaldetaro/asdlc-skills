# Mecânica de skills

O ramo específico de skills de [`escrita-para-agentes`](SKILL.md): o que muda quando o documento é uma skill (frontmatter, a escolha de invocação e skills roteadoras). Todo o resto sobre como escrevê-la é a referência universal de `SKILL.md`.

## Invocação

Duas escolhas, trocando as duas cargas:

- Uma skill **invocada pelo modelo** mantém uma `description`, de modo que o agente pode disparar sozinho e outras skills podem alcançá-la. Você ainda pode digitar o nome: a invocação pelo modelo sempre _inclui_ o alcance do usuário; uma descrição só acrescenta descoberta pelo agente, nunca retira a do humano. A descrição é o ponteiro de contexto de nível superior da skill, forçada a ficar sempre carregada: carga de contexto permanente em troca de descobribilidade. Uma skill invocada pelo modelo cujo conteúdo é todo referência também é um lar para referência compartilhada: outra skill pode invocá-la, então a referência necessária a várias skills vive em um lugar. Mecânica: omita `disable-model-invocation` e escreva uma descrição voltada ao modelo carregando os ramos de gatilho (as regras de redação de ponteiros de `SKILL.md` valem por inteiro).
- Uma skill **invocada pelo usuário** tira a descrição do alcance do agente: só o humano digitando o nome pode invocá-la, e nenhuma outra skill pode. Carga de contexto zero, mas gasta carga cognitiva: você é o índice que precisa lembrar que ela existe. Mecânica: defina `disable-model-invocation: true`; a `description` passa a ser voltada ao humano: um resumo de uma linha, sem listas de gatilhos.

Escolha a invocação pelo modelo só quando o agente precisa alcançar a skill por conta própria, ou quando outra skill precisa. Se ela só dispara à mão, torne-a invocada pelo usuário e não pague carga de contexto.

Referência compartilhada de que duas skills invocadas pelo usuário precisam não pode viver em nenhuma das duas: sem descrições, nenhuma pode disparar a outra. Empurre-a para um arquivo simples fora do sistema de skills: referência externa que qualquer skill pode apontar.

## Dividindo por invocação

O corte por invocação da divisão (o corte por sequência vive em `SKILL.md`): separe uma skill invocada pelo modelo quando você tem uma palavra-guia distinta que deve dispará-la sozinha (uma palavra de gatilho que você realmente usa nos prompts), ou quando outra skill precisa alcançá-la. Você paga carga de contexto pela nova descrição sempre carregada, então esse alcance independente precisa valer a pena.

## Skills roteadoras

Quando as skills invocadas pelo usuário se multiplicam além do que você consegue lembrar, essa carga cognitiva acumulada é curada por uma **skill roteadora**: uma skill invocada pelo usuário que nomeia as outras e quando recorrer a cada uma, de modo que o humano tem uma skill para lembrar em vez de muitas. Ela só pode sugerir, nunca disparar as outras: skills invocadas pelo usuário não têm descrição, então nada além do humano pode alcançá-las.
