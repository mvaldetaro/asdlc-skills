# Protótipo de UI

Gere **várias variações de UI radicalmente diferentes** em uma única rota, alternáveis por uma barra flutuante inferior. O usuário alterna entre as variantes no navegador, escolhe uma (ou pega pedaços de cada) e joga o resto fora.

Se a pergunta é sobre lógica/estado e não sobre como algo parece, este é o ramo errado. Use [LOGICA.md](LOGICA.md).

## Quando este é o formato certo

- "Como esta página deveria ficar?"
- "Quero ver algumas opções para este painel antes de me comprometer."
- "Tente um layout diferente para a tela de configurações."
- Sempre que o usuário gastaria um dia escolhendo entre três mockups vagos na cabeça.

## Dois sub-formatos: prefira fortemente o A

Um protótipo de UI é muito mais fácil de julgar quando está **encostado no resto do app**: cabeçalho real, barra lateral real, dados reais, densidade real. Uma rota descartável isolada é um vácuo: toda variante parece boa isolada. Adote o sub-formato A sempre que houver uma página existente plausível para hospedar as variantes. Só recorra ao B se o protótipo realmente não tiver um lar próximo.

### Sub-formato A: ajuste em uma página existente (preferido)

A rota já existe. As variantes são renderizadas **na mesma rota**, controladas por um parâmetro de busca `?variant=` na URL. A busca de dados, os parâmetros e a autenticação existentes permanecem. Só a renderização troca. Este é o padrão; escolha-o a menos que haja um motivo específico em contrário.

Se o protótipo é para algo que ainda não tem página mas *naturalmente viveria dentro de uma* (uma nova seção do painel, um novo cartão na tela de configurações, um novo passo em um fluxo existente), continua sendo o sub-formato A. Monte as variantes dentro da página hospedeira.

### Sub-formato B: uma página nova (último recurso)

Só use quando a coisa prototipada genuinamente não tem página existente onde viver (por exemplo, uma superfície de topo inteiramente nova, ou um fluxo que não cabe embutido em lugar algum sensato).

Crie uma **rota descartável** seguindo a convenção de rotas que o projeto já usa. Não invente uma nova estrutura de topo. Dê um nome que deixe óbvio que é um protótipo (por exemplo, inclua a palavra `prototipo` no caminho ou no nome do arquivo). Mesmo padrão `?variant=`.

Antes de se comprometer com o sub-formato B, confira: realmente não há página existente em que isso caiba? Uma rota vazia esconde problemas de design que uma populada exporia.

Nos dois sub-formatos a barra flutuante inferior é idêntica.

## Processo

### 1. Declare a pergunta e escolha N

O padrão são **3 variantes**. Mais de 5 deixa de ser radicalmente diferente e vira ruído; limite aí.

Escreva o plano em uma linha, no local do protótipo ou em um comentário no topo do arquivo:

> "Três variantes da página de configurações, alternáveis por `?variant=`, na rota existente `/settings`."

Isso funciona esteja o usuário aqui para contestar ou não.

### 2. Gere variantes radicalmente diferentes

Rascunhe cada variante. Submeta cada uma a:

- O propósito da página e os dados a que ela tem acesso.
- A biblioteca de componentes / sistema de estilos do projeto (TailwindCSS, shadcn, MUI, CSS simples, o que for).
- Um nome de componente exportado claro, por exemplo `VariantA`, `VariantB`, `VariantC`.

As variantes precisam ser **estruturalmente diferentes**: layout diferente, hierarquia de informação diferente, affordance primária diferente, não só cores diferentes. Três grades de cartões levemente ajustadas não são um protótipo de UI, são papel de parede. Se dois rascunhos saírem parecidos demais, refaça um com a orientação explícita "não use grade de cartões".

### 3. Ligue-as entre si

Crie um único componente alternador na rota:

```tsx
// pseudocódigo, adapte ao framework do projeto
const variant = searchParams.get('variant') ?? 'A';
return (
  <>
    {variant === 'A' && <VariantA {...data} />}
    {variant === 'B' && <VariantB {...data} />}
    {variant === 'C' && <VariantC {...data} />}
    <PrototypeSwitcher variants={['A','B','C']} current={variant} />
  </>
);
```

Para o sub-formato A (página existente): mantenha toda a busca de dados existente acima do alternador; só a subárvore renderizada muda por variante.

Para o sub-formato B (página nova): a rota descartável em `/prototype/<nome>` monta o mesmo alternador.

### 4. Construa o alternador flutuante

Uma pequena barra de posição fixa no centro inferior da tela, com três partes:

- **Seta esquerda**: vai para a variante anterior (dá a volta).
- **Rótulo da variante**: mostra a chave da variante atual e, se a variante exporta um nome, esse nome também. Por exemplo `B (Layout com barra lateral)`.
- **Seta direita**: avança (dá a volta).

Comportamento:

- Clicar em uma seta atualiza o parâmetro de busca da URL (use o roteador do framework, por exemplo `router.replace` no Next, `navigate` no React Router etc.) para a variante ser compartilhável e estável ao recarregar.
- Teclado: as setas `←` e `→` também alternam. Não intercepte as setas quando um `<input>`, `<textarea>` ou `[contenteditable]` estiver com foco.
- Visualmente distinto da página (por exemplo, uma pílula de alto contraste, sombra sutil) para ficar óbvio que não faz parte do design em avaliação.
- Oculto em builds de produção: condicione a `process.env.NODE_ENV !== 'production'` (ou `import.meta.env.DEV` em Vite) ou verificação equivalente, para que um merge de protótipo esquecido não envie a barra aos usuários.

Ponha o alternador em um único componente compartilhado para os dois sub-formatos o reutilizarem. Coloque-o onde a UI compartilhada do projeto vive.

### 5. Entregue

Mostre a URL (e as chaves `?variant=`). O usuário vai alternar quando puder. O feedback interessante costuma ser **"quero o cabeçalho do B com a barra lateral do C"**, que é o design que ele realmente quer.

### 6. Registre a resposta e limpe

Quando uma variante vencer, registre a resposta (qual variante e por quê) e depois guarde o protótipo como a [SKILL](SKILL.md) descreve. Incorpore a vencedora ao código real e mova o resto para a branch descartável, não para a main:

- **Sub-formato A**: incorpore a vencedora à página existente; tire as variantes perdedoras e o alternador da main.
- **Sub-formato B**: promova a variante vencedora a uma rota real; tire a rota descartável e o alternador da main.

O conjunto completo de variantes é a fonte primária, então vai para a branch descartável, não para o lixo, já que componentes de variante e o alternador deixados na branch principal apodrecem rápido e confundem o próximo leitor.

## Anti-padrões

- **Variantes que diferem só em cor ou texto.** Isso é um ajuste, não um protótipo. Variantes reais discordam sobre a estrutura.
- **Compartilhar código demais entre variantes.** Um `<Header>` compartilhado é aceitável; um `<Layout>` compartilhado derrota o propósito. Cada variante deve ficar livre para descartar o layout.
- **Ligar variantes a mutações reais.** Protótipos somente leitura são bons. Se uma variante precisa mutar, aponte-a para um stub: a pergunta é "como isto deveria ficar", não "o backend funciona".
- **Promover o protótipo direto para produção.** O código da variante foi escrito sob restrições de protótipo (sem testes, tratamento de erro mínimo). Reescreva-o direito ao incorporá-lo.
