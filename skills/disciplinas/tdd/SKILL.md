---
name: tdd
description: Desenvolvimento guiado por testes. Use quando o usuário quiser construir funcionalidades ou corrigir bugs começando pelo teste, mencionar "red-green-refactor" ou quiser testes de integração.
origem: mattpocock/skills (tdd), MIT; pirâmide de testes e anti-padrões de addyosmani/agent-skills (test-driven-development). Traduzido.
---

# Desenvolvimento guiado por testes

TDD é o laço vermelho → verde. Esta skill é a referência que faz esse laço produzir testes que valem a pena manter: o que é um bom teste, onde os testes ficam, os anti-padrões e as regras do laço. Todas as seções valem em todo ciclo: consulte-as antes e durante o laço, não depois.

Ao explorar o código, leia `<wiki>/GLOSSARY.md` (se existir) para que nomes de testes e vocabulário de interface casem com a linguagem de domínio do projeto, e respeite os ADRs da área que você está tocando.

## O que é um bom teste

Testes verificam comportamento por interfaces públicas, não detalhes de implementação. O código pode mudar inteiro; os testes não deveriam. Um bom teste se lê como uma especificação: "usuário consegue finalizar a compra com carrinho válido" diz exatamente que capacidade existe, e sobrevive a refatorações porque não se importa com a estrutura interna.

Veja [tests.md](tests.md) para exemplos e [mocking.md](mocking.md) para diretrizes de mocks.

## Seams: onde os testes ficam

Um **seam** é a fronteira pública em que você testa: a interface em que se observa comportamento sem entrar por dentro. Testes vivem nos seams, nunca contra internos.

**Teste apenas nos seams combinados previamente.** Antes de escrever qualquer teste, escreva os seams sob teste e confirme-os com o usuário. Nenhum teste é escrito em um seam não confirmado. Não dá para testar tudo; combinar os seams antes é como o esforço de teste cai nos caminhos críticos e na lógica complexa, não em cada caso de borda.

Pergunte: "Qual é a interface pública e em quais seams devemos testar?". Dê a cada seam proposto uma nota de uma linha sobre o que ele pega e o que deixa passar.

Quando a forma da própria interface estiver em questão (quão profundo é o módulo, onde o seam deve ficar, o que a interface deve expor), chame a ferramenta Skill com "design-de-modulos" para o vocabulário. É a fonte compartilhada dos termos módulo, interface, profundidade, seam, adaptador, alavancagem e localidade, e é uma referência a consultar, não uma sessão a conduzir.

## Anti-padrões

- **Acoplado à implementação**: faz mock de colaboradores internos, testa métodos privados ou verifica por um canal lateral (consultar o banco em vez de usar a interface). O sinal: o teste quebra quando você refatora mas o comportamento não mudou.
- **Tautológico**: a asserção recalcula o valor esperado do mesmo jeito que o código (`expect(add(a, b)).toBe(a + b)`, um snapshot derivado à mão do mesmo modo, uma constante comparada a si mesma), então passa por construção e nunca pode discordar do código. Valores esperados precisam vir de uma fonte de verdade independente: um literal conhecido, um exemplo resolvido, a spec.
- **Fatiamento horizontal**: escrever todos os testes primeiro e depois toda a implementação. Testes em lote verificam comportamento _imaginado_: você testa o _formato_ das coisas em vez do comportamento visível ao usuário, os testes ficam insensíveis a mudanças reais e você se compromete com a estrutura dos testes antes de entender a implementação. Trabalhe em **fatias verticais**: um teste → uma implementação → repita, cada teste um **tracer bullet** que responde ao que o último ciclo ensinou.

## Proporção

Muitos testes pequenos e rápidos de lógica, menos testes de integração nos seams, poucos testes ponta a ponta para os fluxos críticos (referência: ~80/15/5). Prefira DAMP a DRY em testes: um teste legível e autocontido vale mais que um teste sem repetição que exige abrir três helpers.

## Regras do laço

- **Vermelho antes do verde.** Escreva primeiro o teste que falha, depois só o código suficiente para passá-lo. Não antecipe testes futuros nem adicione funcionalidade especulativa. Veja o teste falhar pelo motivo certo.
- **Uma fatia por vez.** Um seam, um teste, uma implementação mínima por ciclo.
- **Refatorar não faz parte do laço.** Pertence à etapa de revisão (veja a skill `code-review`), não ao ciclo vermelho → verde da implementação.
- **Prove-It para bugs.** Ao corrigir um bug, o primeiro passo é um teste que reproduz o bug e falha; depois a correção; depois o teste passa. (Para bugs difíceis, a skill `diagnostico-de-bugs` constrói o laço de feedback antes.)
