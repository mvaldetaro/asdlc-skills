# Protótipo de lógica

Um único arquivo HTML autocontido (uma **demo compartilhável**) que permite a qualquer pessoa conduzir um modelo de estado clicando em botões. Use quando a pergunta é sobre **lógica de negócio, transições de estado ou formato dos dados**: o tipo de coisa que parece razoável no papel mas só parece errada quando você a empurra por casos reais.

Como é um arquivo só, sem nada para instalar, dá para entregá-lo a um não desenvolvedor (designer, PM, especialista de domínio) e deixar que sinta o modelo por conta própria. Por isso ele fala a língua dessa pessoa, não a do código.

## Quando este é o formato certo

- "Não tenho certeza se esta máquina de estados trata o caso de borda em que X acontece e depois Y."
- "Este modelo de dados realmente me deixa representar o caso em que..."
- "Quero sentir como a API deveria ser antes de escrevê-la."
- Qualquer situação em que alguém quer **apertar botões e ver o estado mudar**.

Se a pergunta é "como isto deveria ficar", este é o ramo errado. Use [UI.md](UI.md).

## Processo

### 1. Declare a pergunta

Antes de escrever código, escreva qual modelo de estado e qual pergunta você está prototipando. Um parágrafo, no topo da demo (em uma introdução visível, não só em um comentário). Um protótipo de lógica que responde à pergunta errada é puro desperdício; então deixe a pergunta explícita para poder conferi-la depois, esteja o usuário assistindo agora ou voltando a ela mais tarde.

### 2. Isole a lógica em um módulo portável

Ponha a lógica de verdade (a parte que responde à pergunta) em um único bloco `<script>`, escrita como um módulo pequeno e puro que poderia ser extraído e levado ao código real depois. A página ao redor é descartável; este módulo não.

O formato certo depende da pergunta:

- **Um reducer puro**: `(estado, ação) => estado`. Bom quando as ações são eventos discretos e o estado é um valor único.
- **Uma máquina de estados**: estados e transições explícitos. Bom quando "quais ações são sequer legais agora" faz parte da pergunta.
- **Um pequeno conjunto de funções puras** sobre um tipo de dado simples. Bom quando não há estado atual implícito, só transformações.
- **Uma classe ou módulo com uma superfície de métodos clara** quando a lógica genuinamente possui estado interno contínuo.

Escolha o formato que melhor serve à pergunta, e _não_ o mais fácil de ligar a uma página. Mantenha-o puro: sem DOM, sem `document`, sem manipuladores de botão alcançando o interior. A página chama o módulo; nada flui no sentido contrário. É isso que torna o protótipo útil além da própria vida: respondida a pergunta, o reducer / máquina / conjunto de funções validado sobe para o módulo real por conta própria.

### 3. Construa o arquivo HTML compartilhável

Um arquivo, HTML/CSS/JS simples: sem framework, sem bundler, sem servidor, tudo embutido para abrir com duplo clique e sobreviver a ser enviado por e-mail. Qualquer pessoa deve conseguir rodá-lo abrindo-o.

Escreva-o para um não desenvolvedor. Todo rótulo em **linguagem de domínio**, não de código: botões e estado se leem como o negócio, não como o reducer. Explique em palavras simples o que está acontecendo.

Organize com uma hierarquia limpa, de cima para baixo:

1. **Título e explicação de uma linha** do que esta demo permite explorar (a pergunta do passo 1).
2. **Estado atual**: todo o estado relevante, renderizado como um painel legível (campos rotulados, não um dump de JSON cru), re-renderizado a cada clique para a mudança ficar visível. Quando ajudar um não desenvolvedor a acompanhar, destaque o que acabou de mudar.
3. **Botões de jogo livre**: um botão por ação, sempre disponível, para que qualquer um cutuque o modelo em qualquer ordem. Cada clique despacha a ação e re-renderiza o estado.
4. **Roteiros guiados**: um conjunto de **cenários**, um por aba. Cada aba traz uma descrição curta em linguagem simples do cenário (a situação que monta e o que observar) e, abaixo, os **botões a apertar** em ordem para esse cenário. Cada passo é um botão de verdade: clicar executa a ação e avança para o próximo passo. Iniciar um roteiro volta a um estado inicial conhecido, para que o cenário rode do mesmo jeito sempre.

Escolha cenários que mostrem os casos incômodos, os difíceis de raciocinar no papel: o caminho feliz, um caso de borda complicado, uma tentativa de fazer algo que deveria ser ilegal.

Mantenha-o bonito, mas contido: tipografia limpa, espaçamento generoso, uma cor de destaque. Sem animações, sem firulas: nada que compita com o estado e os botões.

### 4. Entregue

Envie o arquivo ou abra-o para a pessoa. Ela vai clicar pelos roteiros e pelo jogo livre quando puder; os momentos interessantes são quando diz "peraí, isso não deveria ser possível" ou "hm, eu achava que X seria diferente": esses são os bugs da _ideia_, que é justamente o ponto. Se quiserem novas ações ou um novo cenário, adicione. Protótipos evoluem.

### 5. Registre a resposta e o protótipo

Quando o protótipo tiver respondido à pergunta, registre a resposta e depois guarde o protótipo como a [SKILL](SKILL.md) descreve. O mapeamento específico de lógica: o reducer / máquina / conjunto de funções validado sobe para o módulo real (a decisão, absorvida); a casca HTML vai junto para a branch descartável que guarda o protótipo como fonte primária e, por ser um arquivo autocontido, continua trivialmente reexecutável ali.

## Anti-padrões

- **Não adicione testes.** Um protótipo que precisa de testes deixou de ser protótipo.
- **Não ligue ao banco de dados real.** Use estado em memória, a menos que a pergunta seja especificamente sobre persistência.
- **Não generalize.** Nada de "e se quiséssemos suportar X no futuro". O protótipo responde a uma pergunta.
- **Não misture a lógica com a página.** Se o módulo puro referencia o DOM, `document` ou manipuladores de botão, ele deixa de ser extraível. Mantenha a página como uma casca fina sobre um módulo puro.
- **Não recorra a framework, bundler ou servidor.** Um arquivo em que o destinatário dá duplo clique; um app React ou um servidor de desenvolvimento derrota o "compartilhável".
- **Não leve a casca HTML para produção.** A página é otimizada para ser percorrida clicando à mão. O módulo de lógica por trás dela é o que vale guardar.
