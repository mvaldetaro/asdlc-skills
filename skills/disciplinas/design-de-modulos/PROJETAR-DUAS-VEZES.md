# Projete duas vezes

Quando o usuário quiser explorar interfaces alternativas para um candidato a aprofundamento escolhido, use este padrão de sub-agentes em paralelo. Baseado em "Design It Twice" (Ousterhout): sua primeira ideia dificilmente é a melhor.

Usa o vocabulário de [SKILL.md](SKILL.md): **módulo**, **interface**, **seam**, **adaptador**, **alavancagem**.

## Processo

### 1. Enquadre o espaço do problema

Antes de disparar sub-agentes, escreva para o usuário uma explicação do espaço do problema do candidato escolhido:

- As restrições que qualquer interface nova precisaria satisfazer
- As dependências em que ela se apoiaria e a que categoria pertencem (veja [APROFUNDAMENTO.md](APROFUNDAMENTO.md))
- Um esboço ilustrativo de código para fixar as restrições: não é uma proposta, só um jeito de tornar as restrições concretas

Mostre isso ao usuário e passe imediatamente ao Passo 2. O usuário lê e pensa enquanto os sub-agentes trabalham em paralelo.

### 2. Dispare sub-agentes

Dispare 3 ou mais sub-agentes em paralelo, cada um com janela de contexto nova. Cada um deve produzir uma interface **radicalmente diferente** para o módulo aprofundado.

Dê a cada sub-agente um briefing técnico separado (caminhos de arquivo, detalhes de acoplamento, categoria de dependência de [APROFUNDAMENTO.md](APROFUNDAMENTO.md), o que fica atrás do seam). O briefing é independente da explicação do espaço do problema do Passo 1. Dê a cada agente uma restrição de design diferente:

- Agente 1: "Minimize a interface: mire em 1 a 3 pontos de entrada no máximo. Maximize a alavancagem por ponto de entrada."
- Agente 2: "Maximize a flexibilidade: suporte muitos casos de uso e extensão."
- Agente 3: "Otimize para o chamador mais comum: torne o caso padrão trivial."
- Agente 4 (se couber): "Projete em torno de portas e adaptadores para as dependências que cruzam o seam."

Inclua no briefing tanto o vocabulário de [SKILL.md](SKILL.md) quanto o do `GLOSSARY.md`, para que cada sub-agente nomeie as coisas de forma consistente com a linguagem de arquitetura e com a linguagem de domínio do projeto.

Cada sub-agente entrega:

1. Interface (tipos, métodos, parâmetros, mais invariantes, ordem, modos de erro)
2. Exemplo de uso mostrando como os chamadores a usam
3. O que a implementação esconde atrás do seam
4. Estratégia de dependências e adaptadores (veja [APROFUNDAMENTO.md](APROFUNDAMENTO.md))
5. Trade-offs: onde a alavancagem é alta, onde é fraca

### 3. Apresente e compare

Apresente os designs em sequência para o usuário absorver cada um e depois compare-os em prosa. Contraste por **profundidade** (alavancagem na interface), **localidade** (onde a mudança se concentra) e **posição do seam**.

Depois de comparar, dê a sua recomendação: qual design você acha o mais forte e por quê. Se elementos de designs diferentes combinarem bem, proponha um híbrido. Seja opinativo: o usuário quer uma leitura firme, não um cardápio.
