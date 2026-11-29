---
name: diagnostico-de-bugs
description: Laço de diagnóstico para bugs difíceis e regressões de desempenho. Use quando o usuário disser "diagnostique"/"depure isto", ou relatar algo quebrado, lançando erro, falhando ou lento.
origem: mattpocock/skills (diagnosing-bugs), MIT; passos de triagem de addyosmani/agent-skills (debugging-and-error-recovery). Traduzido.
---

# Diagnosticando bugs

Uma disciplina para bugs difíceis. Pule fases apenas com justificativa explícita.

Ao explorar o código, leia `<wiki>/GLOSSARY.md` (se existir) para ter um modelo mental claro dos módulos relevantes, e confira os ADRs da área que você está tocando (`<wiki>/decisoes/`).

## Ocultar segredos

Esta skill faz você mostrar comandos, saídas e artefatos capturados. **Oculte todo segredo antes**: escreva `<REDACTED>` no lugar. Construa os laços em torno de variáveis de ambiente, para que a credencial fique no ambiente e não no que você mostra. Artefatos capturados carregam cabeçalhos de autenticação: cite só as linhas que carregam o sinal.

Se a saída ocultada não basta para diagnosticar o bug, diga isso e pergunte ao usuário.

## Fase 1: Construir um laço de feedback

**Esta é a skill.** Todo o resto é mecânico. Se você tem um sinal de passa/falha **apertado** para o bug (que fica vermelho para _este_ bug), você achará a causa; bisseção, teste de hipóteses e instrumentação só consomem esse sinal. Se não tem, nenhuma quantidade de encarar o código vai te salvar.

Gaste esforço desproporcional aqui. **Seja agressivo. Seja criativo. Recuse-se a desistir.**

### Formas de construí-lo, aproximadamente nesta ordem

1. **Teste que falha** no seam que alcança o bug: unitário, integração, e2e.
2. **Script curl / HTTP** contra um servidor de desenvolvimento rodando.
3. **Invocação de CLI** com uma entrada de fixture, comparando stdout com um snapshot sabidamente bom.
4. **Script de navegador headless** (Playwright / Puppeteer) que conduz a UI e faz asserções sobre DOM/console/rede.
5. **Reexecutar um trace capturado.** Salve em disco uma requisição de rede / payload / log de eventos reais; reexecute-o pelo caminho de código isolado.
6. **Harness descartável.** Suba um subconjunto mínimo do sistema (um serviço, dependências simuladas) que exercite o caminho do bug com uma única chamada de função.
7. **Laço de propriedade / fuzz.** Se o bug é "às vezes sai errado", rode 1000 entradas aleatórias e procure o modo de falha.
8. **Harness de bisseção.** Se o bug apareceu entre dois estados conhecidos (commit, conjunto de dados, versão), automatize "subir no estado X, checar, repetir" para poder usar `git bisect run`.
9. **Laço diferencial.** Rode a mesma entrada na versão antiga e na nova (ou em duas configurações) e compare as saídas.
10. **Script bash com humano no laço (HITL).** Último recurso. Se um humano precisa clicar, conduza-_o_ com `scripts/hitl-loop.template.sh` para o laço continuar estruturado. A saída capturada volta para você.

Construa o laço de feedback certo e o bug está 90% corrigido.

### Aperte o laço

Trate o laço como um produto. Quando tiver _um_ laço, **aperte-o**:

- Dá para torná-lo mais rápido? (Cache de preparação, pular inicializações irrelevantes, estreitar o escopo do teste.)
- Dá para tornar o sinal mais nítido? (Asserte o sintoma específico, não "não quebrou".)
- Dá para torná-lo mais determinístico? (Fixe o tempo, semeie o RNG, isole o sistema de arquivos, congele a rede.)

Um laço instável de 30 segundos é pouco melhor que nenhum laço; um determinístico de 2 segundos é apertado, um superpoder de depuração.

### Bugs não determinísticos

O objetivo não é uma reprodução limpa, mas uma **taxa de reprodução maior**. Repita o gatilho 100×, paralelize, adicione estresse, estreite janelas de tempo, injete pausas. Um bug com 50% de instabilidade é depurável; 1% não é, então continue elevando a taxa até ficar depurável.

### Quando você genuinamente não consegue construir um laço

Pare e diga isso explicitamente. Liste o que tentou. Peça ao usuário: (a) acesso ao ambiente que reproduz o problema, (b) um artefato capturado e ocultado (arquivo HAR, dump de log, core dump, gravação de tela com timestamps) ou (c) permissão para adicionar instrumentação temporária em produção. **Não** prossiga para hipóteses sem um laço.

### Critério de conclusão: um laço apertado que fica vermelho

A Fase 1 termina quando o laço é **apertado** e **capaz de ficar vermelho**: você consegue nomear **um comando** (caminho de script, invocação de teste, curl) que **já rodou pelo menos uma vez** (mostre a invocação e a saída, ocultada), e que é:

- [ ] **Capaz de ficar vermelho**: percorre o caminho real do bug e asserta o sintoma exato do usuário, então pode ficar vermelho neste bug e verde quando corrigido. Não "roda sem erro"; precisa ser capaz de pegar _este bug específico_.
- [ ] **Determinístico**: mesmo veredito a cada execução (bugs instáveis: uma taxa de reprodução fixada e alta, como acima).
- [ ] **Rápido**: segundos, não minutos.
- [ ] **Executável por agente**: você consegue rodar sem supervisão; humano no laço só via `scripts/hitl-loop.template.sh`.

Se você se pegar lendo código para montar uma teoria antes de esse comando existir, **pare: pular direto para uma hipótese é exatamente a falha que esta skill previne.** Sem comando capaz de ficar vermelho, sem Fase 2.

## Fase 2: Reproduzir + minimizar

Rode o laço. Veja-o ficar vermelho quando o bug aparece.

Confirme:

- [ ] O laço produz o modo de falha que o **usuário** descreveu, não uma falha diferente que por acaso está por perto. Bug errado = correção errada.
- [ ] A falha é reproduzível em várias execuções (ou, para bugs não determinísticos, reproduzível a uma taxa alta o bastante para depurar).
- [ ] Você capturou o sintoma exato (mensagem de erro, saída errada, tempo lento) para que as fases seguintes verifiquem se a correção realmente o ataca.

### Minimizar

Quando ficar vermelho, reduza a reprodução ao **menor cenário que ainda fica vermelho**. Corte entradas, chamadores, configuração, dados e passos **um por vez**, rodando o laço depois de cada corte, e mantenha só o que é essencial para a falha.

Por que se dar ao trabalho: uma reprodução mínima encolhe o espaço de hipóteses na Fase 3 (menos partes móveis a suspeitar) e vira o teste de regressão limpo na Fase 5.

Pronto quando **todo elemento restante é essencial**: remover qualquer um faz o laço ficar verde.

Não prossiga até ter reproduzido **e** minimizado.

## Fase 3: Hipóteses

Gere **3 a 5 hipóteses ranqueadas** antes de testar qualquer uma. Gerar uma só hipótese ancora na primeira ideia plausível.

Cada hipótese precisa ser **falseável**: declare a previsão que ela faz.

> Formato: "Se <X> é a causa, então <mudar Y> fará o bug desaparecer / <mudar Z> o piorará."

Se você não consegue declarar a previsão, a hipótese é um palpite: descarte ou afie.

**Mostre a lista ranqueada ao usuário antes de testar.** Ele costuma ter conhecimento de domínio que reordena na hora ("acabamos de fazer deploy de uma mudança em #3") ou conhece hipóteses que já descartou. Ponto de controle barato, grande economia de tempo. Não bloqueie por isso; prossiga com o seu ranking se o usuário estiver ausente.

## Fase 4: Instrumentar

Cada sonda deve mapear para uma previsão específica da Fase 3. **Mude uma variável por vez.**

Preferência de ferramenta:

1. **Depurador / inspeção em REPL** se o ambiente suportar. Um breakpoint vale mais que dez logs.
2. **Logs direcionados** nas fronteiras que distinguem as hipóteses.
3. Nunca "logar tudo e dar grep".

**Marque todo log de debug** com um prefixo único, por exemplo `[DEBUG-a4f2]`. A limpeza no fim vira um único grep. Logs sem marca sobrevivem; logs marcados morrem.

**Ramo de desempenho.** Em regressões de desempenho, logs costumam estar errados. Em vez disso: estabeleça uma medição de base (harness de tempo, `performance.now()`, profiler, plano de consulta) e depois bisseque. Meça primeiro, corrija depois.

## Fase 5: Correção + teste de regressão

Escreva o teste de regressão **antes da correção**, mas só se houver um **seam correto** para ele.

Um seam correto é aquele em que o teste exercita o **padrão real do bug** como ocorre no ponto de chamada. Se o único seam disponível é raso demais (teste de um só chamador quando o bug exige vários chamadores, teste unitário que não consegue reproduzir a cadeia que disparou o bug), um teste de regressão ali dá falsa confiança.

**Se não existe seam correto, isso em si é o achado.** Anote. A arquitetura do código está impedindo que o bug seja travado. Sinalize para a fase seguinte.

Se existe um seam correto:

1. Transforme a reprodução minimizada em um teste que falha nesse seam.
2. Veja-o falhar. Se você forçou o vermelho mutando código ou uma fixture, faça `diff` contra uma cópia intacta para provar que a mutação aconteceu antes de confiar nela.
3. Aplique a correção.
4. Veja-o passar.
5. Rode de novo o laço de feedback da Fase 1 contra o cenário original (não minimizado).

## Fase 6: Limpeza

Obrigatório antes de declarar pronto:

- [ ] A reprodução original não reproduz mais (rode de novo o laço da Fase 1)
- [ ] O teste de regressão passa (ou a ausência de seam está documentada)
- [ ] Toda instrumentação `[DEBUG-...]` foi removida (`grep` no prefixo)
- [ ] Protótipos descartáveis apagados (ou movidos para um local de debug claramente marcado)
- [ ] A hipótese que se mostrou correta está dita na mensagem de commit / PR, para o próximo depurador aprender
- [ ] Se o bug revelou uma lição duradoura (causa raiz, armadilha, runbook), sinalize para registrar com `/wiki` (em `<wiki>/operacao/` ou `<wiki>/decisoes/`)
