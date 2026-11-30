---
name: explicacao-visual
description: "Explica um tópico difícil da conversa em um HTML visual e navegável."
disable-model-invocation: true
origem: humanlayer/skills (show-me), MIT. Adaptado e traduzido.
---

# Explicação visual

Transforme um tópico difícil da conversa, do código ou de um diff em **um HTML visual focado**, para que uma pessoa consiga entender a ideia sem percorrer uma explicação longa.

## Processo

1. **Fixe a pergunta.** Identifique o ponto que a visualização deve esclarecer: fluxo, responsabilidades entre módulos, comparação antes/depois, estados ou alternativas. Se houver mais de um ponto e eles não couberem na mesma história visual, pergunte qual importa agora.
2. **Colete apenas os fatos necessários.** Use o código, o diff e a conversa. Nomeie suposições e lacunas; não invente fluxos, dados ou relações para completar o diagrama.
3. **Escreva um HTML único e autocontido** em `${TMPDIR:-/tmp/opencode}/explicacao-visual-<timestamp>.html`. Não grave artefatos no repositório e não use bibliotecas, fontes ou imagens remotas.
4. **Abra o arquivo** para o usuário (`xdg-open` no Linux, `open` no macOS, `start` no Windows) e informe o caminho absoluto.

## Forma do artefato

- A primeira tela responde à pergunta central, com um título curto e uma frase de contexto.
- Dê primazia ao visual: fluxo e sequências com SVG; responsabilidades como blocos; antes/depois lado a lado; estados como transições explícitas. Use texto curto junto de cada diagrama, não parágrafos que repitam o desenho.
- Use rótulos e nomes reais do domínio e do código. Mostre apenas as fronteiras, chamadas, arquivos, estados e decisões necessárias para a explicação.
- Faça o arquivo legível em desktop e celular: largura fluida, contraste alto, texto selecionável e sem depender de hover para conteúdo essencial.
- Quando a conclusão depender de uma suposição ou de algo não verificado, sinalize isso no próprio artefato.

O HTML explica; não altera código, não decide pelo usuário e não substitui a evidência de `/verify` ou a revisão de `/code-review`.
