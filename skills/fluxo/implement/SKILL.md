---
name: implement
description: "Implementa um trabalho descrito por uma spec ou por um conjunto de tarefas, em fatias verticais pequenas, e fecha com /verify, /code-review e o UAT."
disable-model-invocation: true
origem: mattpocock/skills (implement) e addyosmani/agent-skills (incremental-implementation, code-simplification), MIT. Traduzido e combinado.
---

Implemente o trabalho descrito pelo usuário na spec ou nas tarefas.

Se o usuário passar uma referência de tarefa, busque-a no issue tracker e diga o título antes de começar. Se a referência for ambígua, pergunte. Leia `<wiki>/README.md` e as páginas que tocam a área, e use o vocabulário de `<wiki>/GLOSSARY.md`.

## O que o /implement executa

O `/implement` conduz o trabalho inteiro, em quatro etapas:

1. **Construir** com a skill `tdd`, uma fatia vertical por vez, nos seams combinados previamente (chame a ferramenta Skill com "tdd" sempre que possível).
2. **Verificar** ao fim, chamando a ferramenta Skill com "verify": portões automáticos, prova na coisa real e evidência guardada na wiki.
3. **Revisar** em seguida, chamando a ferramenta Skill com "code-review": revisão em dois eixos (Padrões e Spec) do diff da branch.
4. **Aceitar** por último, chamando a ferramenta Skill com "uat": o roteiro do que o usuário deve conferir na entrega e o parecer dele registrado na issue.

`/verify`, `/code-review` e o `uat` continuam disponíveis avulsos (por exemplo, para reverificar antes do `/ship`, revisar o PR de outra pessoa ou aceitar uma entrega antiga); aqui o `/implement` só os chama no fim do trabalho, não a cada fatia.

Se o trabalho toca interface (telas, páginas, componentes), chame também a ferramenta Skill com "frontend" antes de construir.

## Ciclo de cada fatia

Uma fatia vertical por vez: **implementar → testar → conferir → commitar → próxima fatia** ("conferir" é o olhar rápido da fatia: testes passam e o comportamento aparece; a prova completa é o `/verify` do fim). Cada incremento deixa o sistema funcionando e testável. Se você está prestes a escrever mais de ~100 linhas sem rodar nada, a fatia está grande demais.

## Regras

- **Simplicidade primeiro.** Pergunte "qual é a coisa mais simples que poderia funcionar?". Três linhas parecidas valem mais que uma abstração prematura. Não construa para requisitos hipotéticos.
- **Disciplina de escopo.** Toque só no que a tarefa exige. Não "limpe" código vizinho, não refatore imports de arquivos que você não está modificando, não adicione funcionalidade que não está na spec porque "parece útil".
- **Conheça a cerca.** Antes de remover ou alterar código, comentário ou verificação cujo motivo você não entende, descubra por que ele está lá (git blame, ADRs, issues). Se não conseguir descobrir, deixe como está e registre a dúvida na tarefa.
- **Prove no real.** Passar no typecheck e nos testes não basta para dizer que funciona; a verificação em execução é a etapa `/verify`.
- Se algo inesperado aparecer (requisito ambíguo, conflito com um ADR, spec insuficiente), pare e diga em vez de adivinhar.

## Execução

Rode o typecheck com frequência, testes de um arquivo com frequência e a suíte completa uma vez no fim (comandos em `docs/agents/qualidade.md`).

Quando todas as fatias estiverem prontas, siga para as etapas 2 a 4 acima. Se a verificação, a revisão ou o UAT achar problemas, corrija com o mesmo ciclo (teste que falha, correção, teste verde) e repita só a etapa que falhou.

Commite o trabalho na branch atual, em commits atômicos (um commit por fatia, mensagem dizendo o que e por quê). Se uma decisão difícil de reverter e surpreendente foi tomada no caminho, avise o usuário para registrá-la com `/wiki`.
