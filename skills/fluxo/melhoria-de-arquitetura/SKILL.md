---
name: melhoria-de-arquitetura
description: "Varre a base de código em busca de oportunidades de aprofundamento de módulos, apresenta-as em um relatório HTML visual e faz a sabatina da que você escolher. Manutenção de saúde do código, sem trabalho de feature."
disable-model-invocation: true
origem: mattpocock/skills (improve-codebase-architecture), MIT. Traduzido.
---

# Melhoria de arquitetura

Traga à tona o atrito arquitetural e proponha **oportunidades de aprofundamento**: refatorações que transformam módulos rasos em profundos. O objetivo é testabilidade e navegabilidade para IA.

Este comando é _informado_ pelo modelo de domínio do projeto e construído sobre um vocabulário de design compartilhado:

- Chame a ferramenta Skill com "design-de-modulos" para o vocabulário de arquitetura (**módulo**, **interface**, **profundidade**, **seam**, **adaptador**, **alavancagem**, **localidade**) e seus princípios (o teste da exclusão, "a interface é a superfície de teste", "um adaptador = seam hipotético, dois = real"). Use esses termos exatamente em cada sugestão, sem derivar para "componente", "serviço", "API" ou "fronteira".
- A linguagem de domínio em `<wiki>/GLOSSARY.md` dá nome aos bons seams; as decisões em `<wiki>/decisoes/` registram escolhas que este comando não deve rediscutir.

## Processo

### 1. Explorar

**Delimite antes de varrer: YAGNI.** Aprofundar um módulo compensa por facilitar mudanças futuras nele, então dê peso extra às partes do código que mudaram recentemente. Decida _onde_ olhar antes de olhar:

- Se o usuário nomeou uma direção (um módulo, um subsistema, uma dor), siga-a e pule a inferência abaixo.
- Senão, volte um bom trecho do histórico de commits (`git log --oneline`) para achar os pontos quentes do código, os arquivos e áreas que não param de aparecer, e deixe esses caminhos puxarem sua atenção primeiro. Se as mudanças estiverem espalhadas, sem ponto quente claro, alargue a rede.

Leia primeiro o glossário de domínio do projeto (`<wiki>/GLOSSARY.md`) e as decisões da área que você vai tocar.

Depois dispare um sub-agente com janela de contexto nova para percorrer o código. Não siga heurísticas rígidas; explore organicamente e anote onde sentir atrito:

- Onde entender um conceito exige pular entre muitos módulos pequenos?
- Onde os módulos são **rasos**, com uma interface quase tão complexa quanto a implementação?
- Onde funções puras foram extraídas só por testabilidade, mas os bugs reais se escondem em como são chamadas (sem **localidade**)?
- Onde módulos fortemente acoplados vazam através dos seus seams?
- Quais partes do código não têm testes, ou são difíceis de testar pela interface atual?

Aplique o **teste da exclusão** a tudo que você suspeitar ser raso: apagar concentraria a complexidade ou só a moveria? Um "sim, concentra" é o sinal que você quer.

### 2. Apresentar os candidatos como relatório HTML

Escreva um arquivo HTML autocontido no diretório temporário do usuário, para que nada vá parar no repositório. Resolva o diretório temporário (Linux: `$XDG_RUNTIME_DIR`, senão `$TMPDIR`, senão `/tmp`; macOS: `$TMPDIR`; Windows: `%TEMP%`), e grave em `<tmpdir>/revisao-de-arquitetura-<timestamp>.html` para cada execução gerar um arquivo novo. Abra-o para o usuário (`xdg-open <caminho>` no Linux, `open <caminho>` no macOS, `start <caminho>` no Windows) e informe o caminho absoluto.

O relatório usa **Tailwind via CDN** para layout e estilo e **Mermaid via CDN** para diagramas, onde um grafo/fluxo/sequência comunica a estrutura de forma confiável. Misture Mermaid com visuais feitos à mão em CSS/SVG: use Mermaid quando as relações têm forma de grafo (grafos de chamadas, dependências, sequências) e divs/SVG feitos à mão quando quiser algo mais editorial (diagramas de massa, cortes transversais, animações de colapso). Cada candidato recebe uma **visualização antes/depois**. Seja visual.

Para cada candidato, renderize um cartão com:

- **Arquivos**: quais arquivos/módulos estão envolvidos
- **Problema**: por que a arquitetura atual causa atrito
- **Solução**: descrição em linguagem simples do que mudaria
- **Benefícios**: explicados em termos de localidade e alavancagem, e como os testes melhorariam
- **Diagrama antes / depois**: lado a lado, desenhado sob medida, ilustrando a falta de profundidade e o aprofundamento
- **Força da recomendação**: uma entre `Forte`, `Vale explorar`, `Especulativa`, renderizada como selo

Termine o relatório com uma seção **Principal recomendação**: qual candidato você atacaria primeiro e por quê.

**Use o vocabulário do `GLOSSARY.md` para o domínio e o da skill `design-de-modulos` para a arquitetura.** Se o `GLOSSARY.md` define "Pedido", fale do "módulo de entrada de Pedidos", não do "FooBarHandler", nem do "serviço de Pedidos".

**Conflitos com decisões**: se um candidato contradiz uma decisão registrada, só o traga à tona quando o atrito for real o bastante para justificar rever a decisão. Marque claramente no cartão (por exemplo, um destaque de aviso: _"contradiz a decisão sobre event sourcing, mas vale reabrir porque…"_). Não liste toda refatoração teórica que uma decisão proíbe.

Veja [RELATORIO-HTML.md](RELATORIO-HTML.md) para o esqueleto HTML completo, padrões de diagrama e orientação de estilo.

NÃO proponha interfaces ainda. Depois de escrever o arquivo, pergunte ao usuário: "Qual destes você gostaria de explorar?"

### 3. Laço de sabatina

Quando o usuário escolher um candidato, chame a ferramenta Skill com "sabatina" para percorrer a árvore de decisão com ele: restrições, dependências, a forma do módulo aprofundado, o que fica atrás do seam, que testes sobrevivem.

Os efeitos colaterais acontecem na hora, conforme as decisões se cristalizam; chame a ferramenta Skill com "modelagem-de-dominio" para manter o modelo de domínio atualizado ao longo do caminho:

- **Vai batizar um módulo aprofundado com um conceito que não está no `GLOSSARY.md`?** Adicione o termo ao `GLOSSARY.md`. Crie o arquivo sob demanda se não existir.
- **Está afinando um termo vago durante a conversa?** Atualize o `GLOSSARY.md` ali mesmo.
- **O usuário rejeita o candidato com um motivo estrutural?** Ofereça registrar uma decisão, assim: _"Quer que eu registre isto como decisão, para que as próximas revisões de arquitetura não sugiram de novo?"_ Só ofereça quando o motivo for realmente necessário para um explorador futuro não sugerir a mesma coisa; pule motivos efêmeros ("não vale a pena agora") e os autoevidentes.
- **Quer explorar interfaces alternativas para o módulo aprofundado?** Chame a ferramenta Skill com "design-de-modulos" e use o padrão de sub-agentes em paralelo "projete duas vezes".

Ao fim, o que virou decisão ou termo entra na wiki como de costume (índice e log); a avaliação em si pode virar insumo para `/wiki`.
