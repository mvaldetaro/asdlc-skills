# Formato do GLOSSARY.md

## Estrutura

```md
---
titulo: Glossário
tipo: glossario
status: vigente
atualizado: AAAA-MM-DD
fontes: []
verificacao: "{o que foi conferido}"
---

# {Nome do contexto}

{Uma ou duas frases dizendo o que é este contexto e por que ele existe.}

## Linguagem

**Pedido**:
{Descrição de um ou dois períodos do termo}
_Evitar_: Compra, transação

**Fatura**:
Uma solicitação de pagamento de um **Pedido**, enviada ao seu **Cliente** após a entrega.
_Evitar_: Boleto, cobrança

**Cliente**:
Pessoa ou organização que faz um **Pedido**.
_Evitar_: Comprador, conta
```

## Regras

- **Seja opinativo.** Quando há várias palavras para o mesmo conceito, escolha a melhor e liste as outras em `_Evitar_`.
- **Definições enxutas.** Uma ou duas frases no máximo. Defina o que a coisa É, não o que ela faz.
- **Negrito para outros termos do glossário dentro de uma definição.** Quando uma definição menciona outro termo, escreva `**Pedido**` e deixe a frase em volta dizer como os dois se relacionam.
- **Só termos específicos do contexto deste projeto.** Conceitos gerais de programação (timeouts, tipos de erro, padrões utilitários) não entram, mesmo que o projeto os use muito. Antes de adicionar um termo, pergunte: é um conceito único deste contexto ou um conceito geral de programação? Só o primeiro entra.
- **Agrupe termos sob subtítulos** quando agrupamentos naturais surgirem. Se todos os termos pertencem a uma área coesa, uma lista plana basta.

## Um contexto versus vários

**Um contexto (a maioria dos repositórios):** um único `<wiki>/GLOSSARY.md`.

**Vários contextos:** o `<wiki>/GLOSSARY.md` guarda a linguagem compartilhada e um mapa dos contextos; cada contexto tem sua página em `<wiki>/dominios/<contexto>.md` com o mesmo formato (descrição, `## Linguagem`) mais `## Relações`:

```md
# Mapa de contextos

## Contextos

- [Pedidos](./dominios/pedidos.md): recebe e acompanha pedidos de clientes
- [Faturamento](./dominios/faturamento.md): gera faturas e processa pagamentos
- [Expedição](./dominios/expedicao.md): separa e envia mercadorias

## Relações

- **Pedidos → Expedição**: Pedidos emite eventos `PedidoRealizado`; Expedição os consome para iniciar a separação
- **Expedição → Faturamento**: Expedição emite `RemessaDespachada`; Faturamento consome para gerar faturas
- **Pedidos ↔ Faturamento**: tipos compartilhados `ClienteId` e `Dinheiro`
```

A skill infere a estrutura:

- Se existe `<wiki>/dominios/`, leia as páginas para achar os contextos
- Se existe só `<wiki>/GLOSSARY.md`, é um contexto único
- Se nenhum existe, crie `<wiki>/GLOSSARY.md` sob demanda quando o primeiro termo se resolver

Com vários contextos, infira a qual deles o tema atual pertence. Se não estiver claro, pergunte.
