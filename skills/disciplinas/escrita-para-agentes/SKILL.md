---
name: escrita-para-agentes
description: Escrita de documentos para agentes. Use ao criar ou editar skills, ou ao modificar AGENTS.md ou CLAUDE.md.
origem: mattpocock/skills (writing-for-agents), MIT. Traduzido.
---

Referência para escrever qualquer documento que um agente consome: uma skill, um `AGENTS.md` / `CLAUDE.md`, um documento alcançado por um ponteiro. A embalagem difere; a escrita não: as mesmas alavancas tornam cada um previsível, já que o agente segue o mesmo _processo_ a cada execução em vez de produzir a mesma saída.

Quando o documento que você escreve é uma skill, leia [`MECANICA-DE-SKILLS.md`](MECANICA-DE-SKILLS.md) para frontmatter, escolha de invocação e skills roteadoras.

## Ponteiros de contexto

Um **ponteiro de contexto** é uma referência mantida no contexto do agente que nomeia algum material fora do contexto e codifica a condição para alcançá-lo. A descrição de uma skill é um; uma linha no `AGENTS.md` que nomeia um documento é o mesmo objeto. A _redação_ do ponteiro, não o alvo, decide quando o agente alcança o material e com que confiabilidade. Um alvo indispensável atrás de um ponteiro mal redigido é um bug de variância: afie primeiro a redação, e só embuta o material se afiar falhar.

Um ponteiro faz dois trabalhos: dizer o que é o material e listar os **ramos** que devem disparar o acesso a ele (um ramo é um caso distinto que o documento trata, de modo que execuções diferentes seguem caminhos diferentes por ele). Cada palavra de um ponteiro sempre carregado custa em todo turno, então ele merece poda ainda mais dura que o corpo:

- **Ponha a palavra-guia na frente**: o ponteiro é onde ela faz o trabalho de disparo.
- **Um gatilho por ramo.** Sinônimos que renomeiam um único ramo são um ramo escrito duas vezes; funda-os e fique só com ramos genuinamente distintos.
- **Corte a identidade que o corpo já carrega.**

## As duas cargas

Todo documento e ponteiro que você acrescenta gasta um de dois orçamentos:

- **Carga de contexto** é o custo do material sempre carregado na janela do agente: uma linha de `AGENTS.md`, uma descrição de skill, qualquer coisa presente no contexto a cada turno, gastando tokens e atenção quer dispare ou não.
- **Carga cognitiva** é o custo para o humano: quais documentos existem e quando recorrer a cada um. O humano é o índice. Não é um custo a minimizar: é o preço da agência humana; gaste-o onde o juízo humano importa e remova-o onde não importa.

O material alcançado só por um ponteiro escapa da carga de contexto ao preço da linha do próprio ponteiro; o material sem ponteiro algum vive inteiramente de carga cognitiva.

## Hierarquia de informação

Um documento é feito de dois tipos de conteúdo: **passos** (as ações ordenadas que o agente executa) e **referência** (definições, regras, fatos consultados sob demanda). Os dois se misturam livremente: só passos (uma receita), só referência (as regras de uma revisão, esta skill) ou ambos. A decisão central é onde cada peça fica na **hierarquia de informação**, uma escada ordenada pela urgência com que o agente precisa do material:

1. **Passo no arquivo** é o nível primário: o que o agente faz, em ordem.
2. **Referência no arquivo** é consultada sob demanda. Muitas vezes um conjunto plano legítimo de pares (todas as regras de uma revisão no mesmo degrau), o que é um bom arranjo, não um mau cheiro.
3. **Referência exposta** é empurrada para um arquivo separado, alcançado por um ponteiro de contexto, carregado só quando o ponteiro dispara. Vai de um arquivo irmão na mesma pasta até referência totalmente externa que vive em qualquer lugar e que qualquer documento pode apontar.

Empurrar pouco para baixo incha o topo; empurrar demais esconde material de que o agente realmente precisa. Essa tensão é a decisão inteira.

**Divulgação progressiva** é o movimento escada abaixo (para fora do arquivo principal e atrás de um ponteiro) para o topo continuar legível. Não é principalmente otimização de tokens: é como a hierarquia é protegida. A ramificação é o teste de divulgação mais limpo: deixe inline o que todo ramo precisa e empurre atrás de um ponteiro o que só alguns ramos alcançam. Quando um documento tem passos, referência no arquivo que deveria ser exposta os enterra e faz prestar atenção neles virar cara ou coroa: uma alavanca de variância, não só de legibilidade.

**Co-localização** é a companheira dentro do arquivo: onde a escada decide _quão abaixo_ uma peça fica, a co-localização decide _o que fica ao lado dela_ uma vez lá. Mantenha a definição, as regras e as ressalvas de um conceito sob um mesmo título em vez de espalhadas, para que ler uma parte traga as vizinhas. O teste: o documento deve soar como documentação escrita para o agente. Material agrupado soa assim; material espalhado, não. (Distinta de duplicação: esta repete um significado em dois lugares; espalhar fragmenta um significado em muitos.)

**Prolixidade** é o modo de falha aqui: um documento simplesmente longo demais, mesmo quando cada linha é viva e única. A atenção se dilui no excesso, e cada linha extra é mais uma a manter relevante. A cura é a escada: exponha referência atrás de ponteiros e divida por ramo ou sequência para que cada caminho carregue só o que precisa.

## Passos e critérios de conclusão

Todo passo termina em um **critério de conclusão**, a condição que diz ao agente que o trabalho acabou. Duas propriedades o tornam uma alavanca:

- **Clareza**: o agente consegue distinguir feito de não feito? Um limite vago ("entendimento alcançado") convida à **conclusão prematura**: encerrar o passo antes de estar realmente feito, com a atenção escorregando para _estar feito_. Os passos visíveis ainda por vir (os **passos pós-conclusão**) fornecem a atração; a clareza do critério é a resistência. Defenda nesta ordem: **afie o limite primeiro** (local e barato); só se ele for irredutivelmente difuso _e_ você observar a pressa, esconda os passos posteriores dividindo a sequência. Esconder só funciona atravessando uma fronteira real de contexto (uma passagem ou o despacho de um sub-agente; uma chamada inline deixa os passos posteriores no contexto e não limpa nada).
- **Exigência**: quanto ele demanda. "Todo modelo modificado contabilizado" força trabalho minucioso onde "produza uma lista de mudanças" não força. A exigência impulsiona a **trabalheira** (a escavação que o agente faz dentro do trabalho, latente na redação em vez de escrita como passo próprio), e não está presa a passos: "toda regra aplicada" vincula um corpo de referência plana tal como "todo passo feito" vincula uma sequência, que é como um documento só de referência ainda carrega uma barra de exaustividade.

Os critérios mais fortes são verificáveis e exaustivos.

## Quando dividir

Dividir um documento em dois gasta uma das duas cargas, então divida só quando o corte compensar:

- **Por sequência**: divida uma série de passos quando os passos pós-conclusão tentam o agente a apressar o que está à frente. Mantê-los fora da vista gera mais trabalheira na tarefa atual. Cuidado com o inverso: fundir sequências expõe os passos posteriores de cada passo ao que vem depois, convidando à conclusão prematura.
- **Por invocação**, específico de skills: veja [`MECANICA-DE-SKILLS.md`](MECANICA-DE-SKILLS.md).

## Palavras-guia

Uma **palavra-guia** é um conceito compacto que já vive no pré-treinamento do modelo e com que o agente pensa enquanto executa o documento (_lição_, _névoa de guerra_, _tracer bullets_). Repetida como token, nunca como frase, acumula uma definição distribuída e ancora toda uma região de comportamento no menor número de tokens, recrutando conhecimentos prévios que o modelo já tem. Cunhar a sua própria funciona se você a definir com clareza, mas uma palavra inventada não recruta nada: você paga em tokens de definição o que uma palavra pré-treinada dá de graça; procure primeiro uma palavra existente.

Ela ancora duas vezes. No corpo, a _execução_: o agente recorre ao mesmo comportamento sempre que a palavra aparece e, dentro de referência plana, focaliza a atenção em uma classe de coisa a procurar. Em um ponteiro, a _invocação_: quando a mesma palavra vive nos seus prompts, nos seus documentos e no seu código, o agente liga essa linguagem compartilhada ao material e o alcança com mais confiabilidade.

Procure oportunidades de refatorar com palavras-guia. Uma tríade soletrada em três lugares, um ponteiro gastando uma frase para acenar a uma ideia. Cada um é uma passagem pedindo para colapsar em um único token:

- "rápido, determinístico, de baixa sobrecarga" → _apertado_ (um laço _apertado_).
- "um laço em que você acredita" → _vermelho_, transformando um portão difuso em um estado binário observável (o laço fica _vermelho_ no bug, ou não).

Você ganha duas vezes: menos tokens e um gancho mais afiado para o agente pendurar o pensamento. Presuma que todo documento carrega reformulações que palavras-guia aposentam. Vá achá-las.

A **negação** é o modo de falha ao lado desta alavanca: orientar por proibição arrasta o comportamento proibido para o contexto e o torna _mais_ disponível, não menos. _Não pense em um elefante_, e o elefante é tudo o que existe; a negação é um modificador fraco que o conceito fortemente ativado atropela, então a proibição lê-se pela metade como uma instrução de fazer a coisa. Peça o **positivo**: declare o comportamento-alvo ("escreva comentários de uma linha") para que o banido nunca seja pronunciado. Uma proibição só merece lugar como proteção rígida que você não consegue formular de modo positivo; mesmo então, emparelhe-a com o alvo positivo para a atenção cair no que fazer.

## Poda

- Mantenha cada significado em uma **única fonte da verdade**: um lugar autoritativo, para que mudar o comportamento seja uma edição em um lugar. A **duplicação** (o mesmo significado em mais de um lugar) custa manutenção e tokens e infla a proeminência de um significado na escada além do seu verdadeiro degrau. (O inverso acidental de uma palavra-guia, que repete um token de propósito, nunca o significado.)
- O **ambiente** também é fonte da verdade (scripts do `package.json`, arquivos de configuração, a estrutura de diretórios, a saída de `--help`), e um documento que o reafirma é um **cache**: uma cópia de uma consulta, que só merece a carga quando a consulta é cara. Faça cache do que o agente não consegue achar olhando: a convenção não escrita, o motivo por trás de uma escolha, a armadilha que nenhuma configuração confessa. Deixe as consultas de um arquivo e um comando para o ambiente, onde não ficam desatualizadas.
- Confira cada linha quanto à **relevância**: ela ainda pesa no que o documento faz? Uma linha perde relevância por nunca pesar na tarefa (mera exposição, ou um ramo que deveria ser exposto) ou por ficar obsoleta quando o comportamento ou o mundo que ela descreve muda. Documentos mais curtos são mais fáceis de manter relevantes. Sem uma disciplina de poda, o destino padrão é o **sedimento**: camadas obsoletas que se assentam porque acrescentar parece seguro e remover parece arriscado, até você ter de perfurar através delas para achar o que ainda está vivo.
- Cace **no-ops** frase por frase: uma instrução que o modelo já obedece por padrão paga carga para não dizer nada. O teste (muda o comportamento em relação ao padrão?) é relativo ao modelo, não ao leitor: duas pessoas discordando sobre um no-op discordam sobre o padrão, e resolvem rodando o documento, não debatendo. Quando uma frase falha, apague a frase inteira em vez de aparar palavras. O teste também avalia palavras-guia: uma palavra fraca demais para vencer o padrão (_seja minucioso_ quando o agente já é mais ou menos minucioso) é um no-op, e a correção é uma palavra mais forte (_implacável_), não uma técnica diferente.
