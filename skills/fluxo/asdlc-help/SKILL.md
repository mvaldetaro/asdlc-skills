---
name: asdlc-help
description: "Pergunte qual skill ou fluxo serve à sua situação. Roteador sobre as skills deste pacote."
disable-model-invocation: true
origem: ideia do ask-matt (mattpocock/skills, MIT). Escrita nova para este pacote.
---

# asdlc-help: qual skill uso agora?

Você não lembra de todas as skills, então pergunte. Antes de afirmar o que uma skill faz ou recomendar pular um passo, leia o `SKILL.md` dela: os resumos daqui servem só de orientação.

Um **fluxo** é um caminho pelas skills. A maior parte do trabalho viaja por um **fluxo principal**; o resto são portas de entrada, manutenção da saúde do código e um vocabulário que roda por baixo.

## O fluxo principal: da ideia à entrega

```
/discovery → /plan → /to-tasks → /implement → /wiki → /retro → /ship
                                   │
                                   ├─ tdd (fatia por fatia)
                                   ├─ /verify
                                   ├─ /code-review
                                   └─ uat (aceite humano)
```

1. **`/discovery`**: sabatina para afiar a ideia, deixando glossário e decisões escritos na wiki. Comece aqui sempre que trabalhar dentro de um repositório.
2. **Desvio: dá para resolver toda dúvida conversando?** Se uma pergunta precisa de resposta executável (estado, lógica de negócio, uma UI que precisa ser vista), faça um desvio pelo **`prototipo`**, ligado por **`handoff`** nos dois sentidos.
3. **Ramo: é uma construção de várias sessões?**
   - **Sim** → **`/plan`** (transforma a conversa em spec) e depois **`/to-tasks`** (quebra em tarefas tracer-bullet com arestas de bloqueio, como issues). Trabalhe cada tarefa com **`/implement`**, limpando o contexto entre elas.
   - **Não** → **`/implement`** direto, na mesma janela de contexto.
4. **`/implement`** constrói com **`tdd`**, uma fatia vertical por vez, e fecha chamando **`/verify`** (prova na coisa real, evidência na wiki), **`/code-review`** (dois eixos: Padrões e Spec) e **`uat`** (roteiro de aceitação humana, parecer registrado na issue). Os três também existem avulsos.
5. **`/wiki`**: com o UAT aprovado, a wiki absorve as decisões e evidências de cada tarefa, e a issue fecha.
6. **`/retro`**: olha para trás e sugere melhorias no ambiente do agente (orientação, verificações automáticas, padrões de código, ferramentas).
7. **`/ship`**: fecha a entrega com Definition of Done, rollout, rollback e o corpo do PR.

### Higiene de contexto

Mantenha os passos 1 a 3 em **uma janela de contexto ininterrupta** (não compacte nem limpe até depois de `/to-tasks`) para a sabatina, a spec e as tarefas se construírem sobre o mesmo raciocínio. Cada `/implement` começa então do zero, trabalhando a partir da tarefa. Rode `/retro` na sessão sobre a qual ela olha, antes de limpar; depois de limpar, aponte-a para o log daquela sessão.

Nas **fronteiras de fase**, escolha entre: continuar (não custa nada), limpar o contexto (quando nada ali importa ao que vem), `handoff` (só para nova ferramenta, novo diretório, colega ou tarefa lateral no meio da fase), sub-agente (tarefa bem delimitada que devolve um relatório) ou compactar (o padrão, ao pé da árvore).

## Portas de entrada

- **Início de projeto ou pedido amplo e vago antes da sabatina** → **`/scopes`**. Alinha o mínimo, divide a ideia em escopos menores de valor e guarda o mapa temporário; escolha depois um recorte com **`/discovery-scope`**, que conduz a discovery só para ele.
- **Bugs e pedidos se acumulando** → **`/triagem`**. Move issues pelos papéis de triagem e produz issues prontas para agente, que o `/implement` pega depois. Só para issues que você não criou; as de `/to-tasks` já nascem prontas.
- **Algo quebrou** → **`diagnostico-de-bugs`**. Para os difíceis: recusa-se a teorizar antes de ter um laço de feedback apertado (um comando que já fica vermelho neste bug), depois corrige com teste de regressão. Terminada a correção, rode `/retro` na mesma sessão para perguntar o que teria evitado o bug; quando o achado é a falta de um bom seam, o trabalho é de `/melhoria-de-arquitetura`.

## Saúde do código

- **`/melhoria-de-arquitetura`**: rode sempre que tiver um tempo livre para manter o código bom de operar por agentes. Mostra oportunidades de aprofundamento; escolher uma gera uma ideia que entra no fluxo principal em `/discovery`. Ela é o levantamento; **`design-de-modulos`** é a bancada em que você projeta a escolhida.

## Vocabulário por baixo

Duas referências invocadas pelo modelo que rodam _por baixo_ das outras, cada uma a única fonte da verdade do seu vocabulário. Recorra a elas direto quando as **palavras**, não o processo, são o problema.

- **`modelagem-de-dominio`**: afia a linguagem de domínio do projeto: desafia um termo vago, resolve uma palavra sobrecarregada ("conta" fazendo três trabalhos), registra uma decisão difícil de reverter. É a disciplina ativa que `/discovery` conduz para manter o `GLOSSARY.md` limpo.
- **`design-de-modulos`**: o vocabulário de módulo profundo (módulo, interface, profundidade, seam, adaptador, alavancagem, localidade) para projetar a _forma_ de um módulo. `tdd` e `/melhoria-de-arquitetura` falam essa língua.

## Outras

- **`/setup-asdlc-skills`**: uma vez por repositório.
- **`/setup-code-standards`**: cria o `CODING_STANDARDS.md` inicial, lido na revisão (opcional, depois do setup).
- **`frontend`**: construção de interfaces acessíveis e responsivas; o `/implement` a chama quando o trabalho toca UI.
- **`/how`**: explica como um subsistema funciona, o fluxo em tempo de execução e onde uma mudança deve morar na arquitetura.
- **`/why`**: investiga por que algo é como é (decisões, trade-offs, regressões) a partir de commits, PRs e registros, com citações.
- **`code-slop`**: remove code slop gerado por IA nas alterações da branch e alinha o código ao estilo do repositório.
- **`/no-comments`**: audita comentários no diff com um sub-agente, elimina contornos pela causa raiz e propõe codificar restrições reais em tipos, testes ou lint.
- **`/explicacao-visual`**: explica o tópico atual visualmente com diagramas concisos, esboços de código e, quando denso demais para Mermaid ou visual de UI, um HTML focado.
- **`sabatina`**: a entrevista implacável avulsa, sem rastro em docs (o `/discovery` é a versão que deixa rastro).
- **`escrita-para-agentes`**: ao criar ou editar skills, `AGENTS.md` ou `CLAUDE.md`.
