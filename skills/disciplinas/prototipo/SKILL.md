---
name: prototipo
description: Construa um protótipo descartável para responder a uma pergunta de design. Use quando o usuário quiser conferir se um modelo de estado ou uma lógica parece certo, ou explorar como uma UI deveria ficar.
origem: mattpocock/skills (prototype), MIT. SKILL.md traduzido; LOGICA.md e UI.md copiados sem alteração (em inglês) por ora.
---

# Protótipo

Um protótipo é **código descartável que responde a uma pergunta**. A pergunta decide o formato.

## Escolha um ramo

Identifique qual pergunta está sendo respondida, usando o pedido do usuário, o código ao redor ou perguntando se o usuário estiver por perto:

- **"Esta lógica / modelo de estado parece certo?"** → [LOGICA.md](LOGICA.md). Construa um único arquivo HTML compartilhável (botões de jogo livre mais roteiros guiados em abas) que empurra a máquina de estados por casos difíceis de raciocinar no papel, e que um não desenvolvedor consiga operar.
- **"Como isto deveria ficar?"** → [UI.md](UI.md). Gere várias variações de UI radicalmente diferentes em uma única rota, alternáveis por um parâmetro de busca na URL e uma barra flutuante inferior.

Os dois ramos produzem artefatos muito diferentes, então errar aqui desperdiça o protótipo inteiro. Se a pergunta é genuinamente ambígua e o usuário não está acessível, adote o ramo que melhor combina com o código ao redor (um módulo de backend → lógica; uma página ou componente → UI) e declare a suposição no topo do protótipo.

## Regras que valem para os dois

1. **Descartável desde o primeiro dia, e claramente marcado como tal.** Coloque o código do protótipo perto de onde ele será de fato usado (ao lado do módulo ou da página que está prototipando) para o contexto ficar óbvio, mas dê um nome que deixe claro a um leitor casual que é um protótipo, não produção. Para rotas de UI descartáveis, obedeça a convenção de rotas que o projeto já usa; não invente uma nova estrutura de topo.
2. **Trivial de rodar.** Um protótipo de UI começa com um comando do executor de tarefas do projeto: `pnpm <nome>`, `python <caminho>`, `bun <caminho>` etc. Um demo de lógica é um único arquivo HTML em que o usuário dá duplo clique. Em qualquer caso, nenhum raciocínio necessário para começar.
3. **Sem persistência por padrão.** O estado vive em memória. Persistência é a coisa que o protótipo está _verificando_, não algo de que deva depender. Se a pergunta envolve explicitamente um banco, use um banco de rascunho ou um arquivo local com um nome claro de "PROTÓTIPO, apague-me".
4. **Dispense o polimento.** Sem testes, sem tratamento de erro além do que torna o protótipo _executável_, sem abstrações. O ponto é aprender algo rápido.
5. **Exponha o estado.** Depois de cada ação (lógica) ou a cada troca de variante (UI), imprima ou renderize todo o estado relevante para o usuário ver o que mudou.
6. **Registre ao terminar.** Incorpore qualquer decisão validada ao código real e depois guarde o próprio protótipo como **fonte primária**: faça commit em uma branch descartável, fora da main, e deixe um ponteiro de contexto para essa branch na issue de implementação. Registre também a resposta (o veredito e a pergunta que ele resolveu) na issue ou em um commit; se o resultado merece ficar na wiki, guarde-o como evidência com `/wiki`. A main fica só com a decisão validada.
