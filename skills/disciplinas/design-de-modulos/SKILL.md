---
name: design-de-modulos
description: Vocabulário compartilhado para projetar módulos profundos. Use quando o usuário quiser projetar ou melhorar a interface de um módulo, achar oportunidades de aprofundamento, decidir onde um seam fica, tornar o código mais testável ou navegável por IA, ou quando outra skill precisar do vocabulário de módulo profundo.
origem: mattpocock/skills (codebase-design), MIT. Traduzido.
---

# Design de código

Projete **módulos profundos**: muito comportamento atrás de uma interface pequena, posicionado em um seam limpo, testável por essa interface. Use esta linguagem e estes princípios sempre que código estiver sendo projetado ou reestruturado. O objetivo é alavancagem para quem chama, localidade para quem mantém e testabilidade para todos.

## Glossário

Use estes termos exatamente: não substitua por "componente", "serviço", "API" ou "fronteira". Linguagem consistente é o ponto principal.

**Módulo**: qualquer coisa com uma interface e uma implementação. Deliberadamente agnóstico de escala: uma função, classe, pacote ou fatia que atravessa camadas. _Evitar_: unidade, componente, serviço.

**Interface**: tudo que quem chama precisa saber para usar o módulo corretamente: a assinatura de tipos, mas também invariantes, restrições de ordem, modos de erro, configuração exigida e características de desempenho. _Evitar_: API, assinatura (estreitas demais, referem-se só à superfície de tipos).

**Implementação**: o que está dentro de um módulo, seu corpo de código. Distinta de **Adaptador**: algo pode ser um adaptador pequeno com implementação grande (um repositório Postgres) ou um adaptador grande com implementação pequena (um fake em memória). Use "adaptador" quando o seam é o assunto; "implementação" nos demais casos.

**Profundidade**: alavancagem na interface. A quantidade de comportamento que quem chama (ou um teste) consegue exercitar por unidade de interface que precisa aprender. Um módulo é **profundo** quando muito comportamento fica atrás de uma interface pequena, **raso** quando a interface é quase tão complexa quanto a implementação.

**Seam** _(Michael Feathers)_: um lugar onde você pode alterar comportamento sem editar naquele lugar; a *localização* em que a interface de um módulo vive. Onde pôr o seam é uma decisão de design própria, distinta do que fica atrás dele. _Evitar_: fronteira (sobrecarregado com o bounded context do DDD).

**Adaptador**: uma coisa concreta que satisfaz uma interface em um seam. Descreve o *papel* (que vaga ocupa), não a substância (o que tem dentro).

**Alavancagem**: o que quem chama ganha com a profundidade. Mais capacidade por unidade de interface aprendida. Uma implementação se paga em N pontos de chamada e M testes.

**Localidade**: o que quem mantém ganha com a profundidade. Mudança, bugs, conhecimento e verificação se concentram em um lugar em vez de se espalhar pelos chamadores. Corrige-se uma vez, corrigido em todo lugar.

## Profundo versus raso

**Módulo profundo** = interface pequena + muita implementação:

```
┌─────────────────────┐
│  Interface pequena  │  ← Poucos métodos, parâmetros simples
├─────────────────────┤
│                     │
│ Implementação funda │  ← Lógica complexa escondida
│                     │
└─────────────────────┘
```

**Módulo raso** = interface grande + pouca implementação (evite):

```
┌─────────────────────────────────┐
│        Interface grande         │  ← Muitos métodos, parâmetros complexos
├─────────────────────────────────┤
│  Implementação fina             │  ← Só repassa
└─────────────────────────────────┘
```

Ao projetar uma interface, pergunte:

- Consigo reduzir o número de métodos?
- Consigo simplificar os parâmetros?
- Consigo esconder mais complexidade por dentro?

## Princípios

- **Profundidade é uma propriedade da interface, não da implementação.** Um módulo profundo pode ser composto por dentro de partes pequenas, mockáveis e trocáveis; elas só não fazem parte da interface. Um módulo pode ter **seams internos** (privados à implementação, usados pelos próprios testes) além do **seam externo** em sua interface.
- **O teste da exclusão.** Imagine apagar o módulo. Se a complexidade some, ele era só repasse. Se a complexidade reaparece espalhada em N chamadores, ele estava se pagando.
- **A interface é a superfície de teste.** Chamadores e testes cruzam o mesmo seam. Se você quer testar *além* da interface, o módulo provavelmente tem a forma errada.
- **Um adaptador significa um seam hipotético. Dois adaptadores significam um real.** Não introduza um seam a menos que algo realmente varie através dele.

## Projetando para testabilidade

Boas interfaces tornam o teste natural:

1. **Aceite dependências, não as crie.**

   ```typescript
   // Testável
   function processarPedido(pedido, gatewayPagamento) {}

   // Difícil de testar
   function processarPedido(pedido) {
     const gateway = new GatewayStripe();
   }
   ```

2. **Devolva resultados, não produza efeitos colaterais.**

   ```typescript
   // Testável
   function calcularDesconto(carrinho): Desconto {}

   // Difícil de testar
   function aplicarDesconto(carrinho): void {
     carrinho.total -= desconto;
   }
   ```

3. **Superfície pequena.** Menos métodos = menos testes necessários. Menos parâmetros = preparação de teste mais simples.

## Relações

- Um **Módulo** tem exatamente uma **Interface** (a superfície que apresenta a chamadores e testes).
- **Profundidade** é uma propriedade de um **Módulo**, medida contra sua **Interface**.
- Um **Seam** é onde a **Interface** de um **Módulo** vive.
- Um **Adaptador** fica em um **Seam** e satisfaz a **Interface**.
- **Profundidade** produz **Alavancagem** para chamadores e **Localidade** para mantenedores.

## Enquadramentos rejeitados

- **Profundidade como razão de linhas de implementação por linhas de interface** (Ousterhout): premia encher a implementação. Usamos profundidade-como-alavancagem.
- **"Interface" como a palavra-chave `interface` do TypeScript ou os métodos públicos de uma classe**: estreito demais; aqui a interface inclui todo fato que quem chama precisa saber.
- **"Fronteira"**: sobrecarregada com o bounded context do DDD. Diga **seam** ou **interface**.

## Indo além

- **Aprofundar um agrupamento dadas as suas dependências**: veja [APROFUNDAMENTO.md](APROFUNDAMENTO.md): categorias de dependência, disciplina de seams e testes que substituem em vez de empilhar.
- **Explorar interfaces alternativas**: veja [PROJETAR-DUAS-VEZES.md](PROJETAR-DUAS-VEZES.md): dispare sub-agentes em paralelo para projetar a interface de vários jeitos radicalmente diferentes e compare por profundidade, localidade e posição do seam.
