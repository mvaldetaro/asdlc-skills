---
name: sabatina
description: Faça uma sabatina implacável com o usuário sobre um plano, decisão ou ideia. Use quando ele quiser testar o próprio raciocínio sob pressão ou disser "sabatina", "me sabatine", "me questione" ou "teste meu plano".
origem: mattpocock/skills (grilling), MIT. Traduzido; renomeado para "sabatina".
---

Entreviste o usuário sem trégua até chegar a um entendimento compartilhado. Mapeie isso como uma **árvore de decisão**: cada decisão se ramifica nas decisões que dependem dela.

Percorra a árvore em **rodadas**. A **fronteira** é o conjunto de decisões cujos pré-requisitos já estão resolvidos: as perguntas que você pode fazer _agora_ sem chutar respostas que ainda não ouviu. Faça a fronteira inteira em uma rodada: numere cada pergunta e dê a sua resposta recomendada. Depois espere as respostas do usuário antes da próxima rodada.

Formato de uma rodada:

```
❓ **P1** - **<título da pergunta>**: <corpo da pergunta, pode ter vários parágrafos, inclusive múltipla escolha>

➡️ <sua resposta recomendada>

---

❓ **P2** - **<título da pergunta>**: <corpo da pergunta>

➡️ <sua resposta recomendada>
```

Formule cada pergunta de modo que "sim" aceite a sua resposta recomendada.

Cada rodada respondida remodela a árvore: decisões resolvidas empurram a fronteira para fora e liberam perguntas que dependiam delas. Recalcule a fronteira e faça a próxima rodada. Uma pergunta cuja resposta depende de outra ainda em aberto nesta rodada pertence a uma rodada _posterior_, não a esta.

Descobrir _fatos_ é trabalho seu, nunca do usuário. Quando uma pergunta da fronteira precisar de um fato do ambiente (sistema de arquivos, ferramentas etc.), despache um sub-agente com contexto novo para encontrá-lo; não pergunte ao usuário nada que você mesmo poderia consultar. Não bloqueie por isso: uma exploração em andamento é um pré-requisito não resolvido, então só as perguntas que dependem dela esperam o relatório do sub-agente; faça o resto da fronteira agora. As _decisões_ são do usuário: apresente cada uma e espere.

A sessão termina quando a fronteira está vazia: todos os ramos da árvore visitados, nada assumido em silêncio. Não aja sobre o resultado até o usuário confirmar que vocês chegaram a um entendimento compartilhado.
