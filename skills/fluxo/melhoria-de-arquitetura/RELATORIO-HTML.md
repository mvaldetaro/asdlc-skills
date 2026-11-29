# Formato do relatório HTML

A revisão arquitetural é renderizada como um único arquivo HTML autocontido no diretório temporário do sistema operacional. Tailwind e Mermaid vêm de CDNs. O Mermaid cuida bem dos diagramas em forma de grafo; divs feitas à mão e SVG embutido cuidam dos visuais mais editoriais (diagramas de massa, cortes transversais). Misture os dois: não dependa do Mermaid para tudo, ou tudo vai parecer genérico.

## Esqueleto

```html
<!doctype html>
<html lang="pt-BR">
  <head>
    <meta charset="utf-8" />
    <title>Revisão de arquitetura de {{nome do repositório}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="module">
      import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
      mermaid.initialize({ startOnLoad: true, theme: "neutral", securityLevel: "loose" });
    </script>
    <style>
      /* pequena camada própria para o que o Tailwind não cobre bem:
         linhas tracejadas de seam, pontas de seta, etc. */
      .seam { stroke-dasharray: 4 4; }
      .leak { stroke: #dc2626; }
      .deep { background: linear-gradient(135deg, #0f172a, #1e293b); }
    </style>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>...</header>
      <section id="candidatos" class="space-y-10">...</section>
      <section id="principal-recomendacao">...</section>
    </main>
  </body>
</html>
```

## Cabeçalho

Nome do repositório, data e uma legenda compacta: caixa contínua = módulo, linha tracejada = seam, seta vermelha = vazamento, caixa grossa e escura = módulo profundo. Sem parágrafo de introdução. Direto aos candidatos.

## Cartão de candidato

Os diagramas carregam o peso. A prosa é esparsa, simples, e usa os termos do glossário (da skill `design-de-modulos`) sem cerimônia.

Cada candidato é um `<article>`:

- **Título**: curto, nomeia o aprofundamento (por exemplo, "Colapsar o pipeline de entrada de Pedidos").
- **Linha de selos**: força da recomendação (`Forte` = esmeralda, `Vale explorar` = âmbar, `Especulativa` = ardósia), mais uma etiqueta da categoria de dependência (`em processo`, `substituível localmente`, `portas e adaptadores`, `mock`).
- **Arquivos**: lista em monoespaçada, `font-mono text-sm`.
- **Diagrama antes / depois**: a peça central. Duas colunas lado a lado. Veja os padrões abaixo.
- **Problema**: uma frase. O que dói.
- **Solução**: uma frase. O que muda.
- **Ganhos**: marcadores de até 6 palavras. Por exemplo "Testes batem em uma interface", "A lógica de preço para de vazar", "Apagar 4 wrappers rasos".
- **Destaque de decisão** (se aplicável): uma linha em caixa de tom âmbar.

Nada de parágrafos de explicação. Se o diagrama precisa de um parágrafo para ser entendido, redesenhe o diagrama.

## Padrões de diagrama

Escolha o padrão que serve ao candidato. Misture-os. Não faça todos os diagramas parecerem iguais. A variedade faz parte do ponto.

### Grafo Mermaid (o burro de carga para dependências / fluxo de chamadas)

Use um `flowchart` ou `graph` do Mermaid quando o ponto é "X chama Y chama Z, e olhe a bagunça". Envolva-o em um cartão com estilo Tailwind para não parecer um corpo estranho. Estilize com classDef para colorir de vermelho as arestas de vazamento e de escuro o módulo profundo. Diagramas de sequência funcionam bem para "antes: 6 idas e vindas; depois: 1".

```html
<div class="rounded-lg border border-slate-200 bg-white p-4">
  <pre class="mermaid">
    flowchart LR
      A[OrderHandler] --> B[OrderValidator]
      B --> C[OrderRepo]
      C -.vazamento.-> D[PricingClient]
      classDef leak stroke:#dc2626,stroke-width:2px;
      class C,D leak
  </pre>
</div>
```

### Caixas e setas feitas à mão (quando o layout do Mermaid atrapalha)

Módulos como `<div>` com bordas e rótulos. Setas como elementos `<line>` ou `<path>` de SVG embutido, posicionados de forma absoluta sobre um contêiner relativo. Use quando quiser que o diagrama "depois" pareça um único módulo profundo de borda grossa com internos esmaecidos, já que o Mermaid não renderiza isso com o peso certo.

### Corte transversal (bom para rasidão em camadas)

Empilhe faixas horizontais (`h-12 border-l-4`) para mostrar as camadas que uma chamada atravessa. Antes: 6 camadas finas sem fazer nada. Depois: 1 faixa grossa rotulada com a responsabilidade consolidada.

### Diagrama de massa (bom para "interface tão larga quanto a implementação")

Dois retângulos por módulo: um para a área de superfície da interface, outro para a implementação. Antes: o retângulo da interface é quase tão alto quanto o da implementação (raso). Depois: o retângulo da interface é baixo e o da implementação é alto (profundo).

### Colapso do grafo de chamadas

Antes: uma árvore de chamadas de função renderizada como caixas aninhadas. Depois: a mesma árvore colapsada em uma caixa, com as chamadas agora internas mostradas esmaecidas dentro dela.

## Orientação de estilo

- Incline-se ao editorial, não ao painel corporativo. Espaço em branco generoso. Serifa opcional para títulos (`font-serif` funciona bem com stone/slate).
- Cor com parcimônia: um destaque (esmeralda ou índigo) mais vermelho para vazamento e âmbar para avisos.
- Mantenha os diagramas com ~320px de altura para o antes/depois ficar confortável lado a lado, sem rolagem.
- Use `text-xs uppercase tracking-wider` nos rótulos de módulo dentro dos diagramas, para soarem esquemáticos, não como UI.
- Os únicos scripts são o CDN do Tailwind e o import ESM do Mermaid. O relatório é estático: sem código de app, sem interatividade além da renderização do próprio Mermaid.

## Seção de principal recomendação

Um cartão maior. Nome do candidato, uma frase de por quê, link âncora para o cartão dele. Só isso.

## Tom

Português simples e conciso, mas os substantivos e verbos arquiteturais vêm direto da skill `design-de-modulos`. Concisão não é desculpa para derivar.

**Use exatamente:** módulo, interface, implementação, profundidade, profundo, raso, seam, adaptador, alavancagem, localidade.

**Nunca substitua:** componente, serviço, unidade (por módulo) · API, assinatura (por interface) · fronteira (por seam) · camada, wrapper (por módulo, quando você quer dizer módulo).

**Frases que servem ao estilo:**

- "O módulo de entrada de Pedidos é raso: a interface quase iguala a implementação."
- "O preço vaza através do seam."
- "Aprofundar: uma interface, um lugar para testar."
- "Dois adaptadores justificam o seam: HTTP em produção, em memória nos testes."

**Os marcadores de ganhos** nomeiam o benefício em termos do glossário: *"localidade: os bugs se concentram em um módulo"*, *"alavancagem: uma interface, N pontos de chamada"*, *"a interface encolhe; a implementação absorve os wrappers"*. Não escreva *"mais fácil de manter"* nem *"código mais limpo"*, porque esses termos não estão no glossário e não merecem lugar.

Sem rodeios, sem aquecimento, sem "vale notar que…". Se uma frase pode ser um marcador, faça-a marcador. Se um marcador pode ser cortado, corte. Se um termo não está no glossário de `design-de-modulos`, procure um que esteja antes de inventar um novo.
