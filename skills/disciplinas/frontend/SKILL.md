---
name: frontend
description: "Construção de interfaces com qualidade de produção: acessíveis, responsivas e fiéis ao design system. Use ao criar ou modificar telas, páginas e componentes, implementar layouts, gerenciar estado de interface, atender requisitos de acessibilidade (WCAG), ou quando a saída precisa parecer produto real e não \"gerada por IA\"."
origem: addyosmani/agent-skills (frontend-ui-engineering e accessibility-checklist), MIT. Traduzido e adaptado.
---

# Engenharia de interface (frontend)

Construa interfaces com qualidade de produção: acessíveis, performáticas e visualmente cuidadas. O objetivo é uma UI que pareça feita por um engenheiro atento a design em uma boa empresa, não gerada por IA. Isso significa aderência real ao design system, acessibilidade de verdade, padrões de interação pensados e nenhuma "estética genérica de IA".

## Quando usar

- Criar componentes ou páginas novos
- Modificar interfaces existentes
- Implementar layouts responsivos
- Adicionar interatividade ou gerenciamento de estado
- Corrigir problemas visuais ou de UX

## Verifique com o que o projeto tem

Rode os comandos de teste, tipos e lint do próprio projeto (`docs/agents/qualidade.md`). Não instale framework, executor de testes ou verificador de tipos só para conferir seu trabalho; se o projeto não tem nenhum, revise o código pela lista de [Verificação](#verificação) e diga o que você não conseguiu rodar. A prova na coisa real, no navegador, é a etapa `/verify`.

## Arquitetura de componentes

### Estrutura de arquivos

Co-localize tudo que pertence a um componente:

```
src/components/
  ListaDeTarefas/
    ListaDeTarefas.tsx          # Implementação do componente
    ListaDeTarefas.test.tsx     # Testes
    ListaDeTarefas.stories.tsx  # Stories do Storybook (se usar)
    use-lista-de-tarefas.ts     # Hook próprio (se o estado for complexo)
    types.ts                    # Tipos do componente (se necessário)
```

Se o projeto já tem uma convenção de estrutura, siga-a.

### Padrões de componente

**Prefira composição a configuração:**

```tsx
// Bom: composável
<Card>
  <CardHeader>
    <CardTitle>Tarefas</CardTitle>
  </CardHeader>
  <CardBody>
    <ListaDeTarefas tarefas={tarefas} />
  </CardBody>
</Card>

// Evite: configurado demais
<Card
  titulo="Tarefas"
  variantDoCabecalho="grande"
  paddingDoCorpo="md"
  conteudo={<ListaDeTarefas tarefas={tarefas} />}
/>
```

**Mantenha os componentes focados:**

```tsx
// Bom: faz uma coisa só
export function ItemDeTarefa({ tarefa, onAlternar, onExcluir }: ItemDeTarefaProps) {
  return (
    <li className="flex items-center gap-3 p-3">
      <Checkbox checked={tarefa.concluida} onChange={() => onAlternar(tarefa.id)} />
      <span className={tarefa.concluida ? 'line-through text-muted' : ''}>{tarefa.titulo}</span>
      <Button variant="ghost" size="sm" aria-label="Excluir tarefa" onClick={() => onExcluir(tarefa.id)}>
        <TrashIcon />
      </Button>
    </li>
  );
}
```

**Separe a busca de dados da apresentação:**

```tsx
// Contêiner: cuida dos dados
export function ListaDeTarefasContainer() {
  const { tarefas, carregando, erro, recarregar, alternar, excluir } = useTarefas();

  if (carregando) return <ListaDeTarefasSkeleton />;
  if (erro) return <EstadoDeErro mensagem="Falha ao carregar as tarefas" tentarNovamente={recarregar} />;
  if (tarefas.length === 0) return <EstadoVazio mensagem="Nenhuma tarefa ainda" />;

  return <ListaDeTarefas tarefas={tarefas} onAlternar={alternar} onExcluir={excluir} />;
}

// Apresentação: cuida da renderização
export function ListaDeTarefas({ tarefas, onAlternar, onExcluir }: { tarefas: Tarefa[] } & Pick<ItemDeTarefaProps, 'onAlternar' | 'onExcluir'>) {
  return (
    <ul role="list" className="divide-y">
      {tarefas.map(t => <ItemDeTarefa key={t.id} tarefa={t} onAlternar={onAlternar} onExcluir={onExcluir} />)}
    </ul>
  );
}
```

## Gerenciamento de estado

**Escolha a abordagem mais simples que funciona:**

```
Estado local (useState)           → Estado de UI específico do componente
Estado elevado                    → Compartilhado entre 2 ou 3 componentes irmãos
Contexto                          → Tema, autenticação, idioma (muita leitura, pouca escrita)
Estado na URL (searchParams)      → Filtros, paginação, estado de UI compartilhável
Estado de servidor (React Query, SWR) → Dados remotos com cache
Store global (Zustand, Redux)     → Estado complexo de cliente compartilhado pelo app inteiro
```

**Evite prop drilling com mais de 3 níveis.** Se você está passando props por componentes que não as usam, introduza contexto ou reestruture a árvore de componentes.

## Aderência ao design system

### Qualidade de UI guiada por referências

Quando o produto precisa de uma direção visual própria, colete evidências antes de escolher um layout:

1. Procure um catálogo de referências confiável ou use as referências fornecidas pelo time de produto.
2. Estude duas ou três telas relevantes. Registre decisões sobre hierarquia, densidade, navegação, controles, comportamento responsivo e estados de interação.
3. Transforme essas decisões em um pequeno contrato de design antes de implementar: o trabalho da tela, a ação primária, os estados obrigatórios, as regras responsivas e os padrões a rejeitar.
4. Reconstrua a estrutura útil com os componentes, tokens, conteúdo e linguagem visual do próprio produto. Nunca copie a marca, o texto proprietário, as imagens ou o layout exato de outro produto.

Use referências como evidência, não como modelo. Se não houver referências, documente as suposições e verifique o resultado contra o design system existente do produto.

### Evite a estética de IA

A UI gerada por IA tem padrões reconhecíveis. Evite todos:

| Padrão de IA | Por que é um problema | Qualidade de produção |
|---|---|---|
| Roxo/índigo em tudo | Modelos tendem a paletas "seguras", e todo app fica igual | Use a paleta real do projeto |
| Gradientes em excesso | Adicionam ruído visual e destoam da maioria dos design systems | Planos ou gradientes sutis, conforme o design system |
| Tudo arredondado (rounded-2xl) | O arredondamento máximo sinaliza "amigável", mas ignora a hierarquia de raios dos designs reais | Raio de borda consistente do design system |
| Seções hero genéricas | Layout de template sem relação com o conteúdo nem com a necessidade do usuário | Layouts guiados pelo conteúdo |
| Texto estilo lorem ipsum | O texto de enchimento esconde problemas de layout que conteúdo real revela (tamanho, quebra, estouro) | Conteúdo de exemplo realista |
| Padding enorme em todo lugar | Folga uniforme destrói a hierarquia visual e desperdiça tela | Escala de espaçamento consistente |
| Grades de cartões padrão | Grades uniformes são atalho de layout que ignora a prioridade da informação | Layouts guiados pelo propósito |
| Design cheio de sombras | Sombras em camadas competem com o conteúdo e deixam a renderização lenta em dispositivos fracos | Sombras sutis ou nenhuma, salvo se o design system pedir |

### Espaçamento e layout

Use uma escala de espaçamento consistente. Não invente valores:

```css
/* Use a escala: incrementos de 0.25rem (ou a que o projeto usa) */
/* Bom */  padding: 1rem;      /* 16px */
/* Bom */  gap: 0.75rem;       /* 12px */
/* Ruim */ padding: 13px;      /* Fora de qualquer escala */
/* Ruim */ margin-top: 2.3rem; /* Fora de qualquer escala */
```

### Tipografia

Respeite a hierarquia tipográfica:

```
h1 → Título da página (um por página)
h2 → Título de seção
h3 → Título de subseção
corpo → Texto padrão
small → Texto secundário/de apoio
```

Não pule níveis de título. Não use estilos de título para conteúdo que não é título.

### Cor

- Use tokens de cor semânticos (`text-primary`, `bg-surface`, `border-default`), não valores hex crus
- Garanta contraste suficiente (4,5:1 para texto normal, 3:1 para texto grande)
- Não dependa só da cor para transmitir informação (use também ícones, texto ou padrões)

## Acessibilidade (WCAG 2.2 AA)

Todo componente deve atender a estes padrões. A lista completa, com padrões de HTML, ferramentas de teste e anti-padrões, está em [ACESSIBILIDADE.md](ACESSIBILIDADE.md).

Para menus, diálogos, abas, listboxes e comboboxes, siga **exatamente** o [padrão WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/).

### Navegação por teclado

```tsx
// Todo elemento interativo deve ser acessível por teclado
<button onClick={tratarClique}>Clique</button>        // ✓ Focalizável por padrão
<div onClick={tratarClique}>Clique</div>               // ✗ Não focalizável
<div role="button" tabIndex={0} onClick={tratarClique}  // ✓ Mas prefira <button>
     onKeyDown={e => {
       if (e.key === 'Enter') tratarClique();
       if (e.key === ' ') e.preventDefault();
     }}
     onKeyUp={e => {
       if (e.key === ' ') tratarClique();
     }}>
  Clique
</div>
```

### Rótulos ARIA

```tsx
// Rotule elementos interativos sem texto visível
<button aria-label="Fechar diálogo"><XIcon /></button>

// Rotule campos de formulário
<label htmlFor="email">E-mail</label>
<input id="email" type="email" />

// Ou use aria-label quando não há rótulo visível
<input aria-label="Buscar tarefas" type="search" />
```

### Gerenciamento de foco

```tsx
// Mova o foco quando o conteúdo muda
function Dialogo({ aberto, onFechar }: DialogoProps) {
  const fecharRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    if (aberto) fecharRef.current?.focus();
  }, [aberto]);

  // Prenda o foco dentro do diálogo enquanto aberto
  return (
    <dialog open={aberto}>
      <button ref={fecharRef} onClick={onFechar}>Fechar</button>
      {/* conteúdo do diálogo */}
    </dialog>
  );
}
```

### Estados vazios e de erro com significado

```tsx
// Não mostre telas em branco
function ListaDeTarefas({ tarefas, onCriarTarefa }: { tarefas: Tarefa[]; onCriarTarefa: () => void }) {
  if (tarefas.length === 0) {
    return (
      <div role="status" className="text-center py-12">
        <IconeSemTarefas className="mx-auto h-12 w-12 text-muted" />
        <h3 className="mt-2 text-sm font-medium">Nenhuma tarefa</h3>
        <p className="mt-1 text-sm text-muted">Comece criando uma nova tarefa.</p>
        <Button className="mt-4" onClick={onCriarTarefa}>Criar tarefa</Button>
      </div>
    );
  }

  return <ul role="list">...</ul>;
}
```

## Design responsivo

Projete primeiro para o celular e depois expanda:

```tsx
// Tailwind: responsivo mobile-first
<div className="
  grid grid-cols-1      /* Celular: coluna única */
  sm:grid-cols-2        /* Pequeno: 2 colunas */
  lg:grid-cols-3        /* Grande: 3 colunas */
  gap-4
">
```

Teste nestes pontos de quebra: 320px, 768px, 1024px, 1440px.

## Carregamento e transições

```tsx
// Carregamento com skeleton (não spinners para conteúdo)
function ListaDeTarefasSkeleton() {
  return (
    <div className="space-y-3" role="status" aria-busy="true" aria-label="Carregando tarefas">
      {Array.from({ length: 3 }).map((_, i) => (
        <div key={i} className="h-12 bg-muted animate-pulse rounded" />
      ))}
    </div>
  );
}

// Atualizações otimistas para velocidade percebida
function useAlternarTarefa() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: alternarTarefa,
    onMutate: async (tarefaId) => {
      await queryClient.cancelQueries({ queryKey: ['tarefas'] });
      const anterior = queryClient.getQueryData(['tarefas']);

      queryClient.setQueryData(['tarefas'], (antigas: Tarefa[]) =>
        antigas.map(t => t.id === tarefaId ? { ...t, concluida: !t.concluida } : t)
      );

      return { anterior };
    },
    onError: (_erro, _tarefaId, contexto) => {
      queryClient.setQueryData(['tarefas'], contexto?.anterior);
    },
  });
}
```

## Racionalizações comuns

| Racionalização | Realidade |
|---|---|
| "Acessibilidade é um extra" | É exigência legal em muitas jurisdições e um padrão de qualidade de engenharia. |
| "Deixamos responsivo para depois" | Reformar o responsivo depois é 3 vezes mais difícil que construí-lo desde o início. |
| "O design não está final, então pulo o estilo" | Use os padrões do design system. UI sem estilo causa uma primeira impressão quebrada para quem revisa. |
| "É só um protótipo" | Protótipos viram código de produção. Construa a fundação certa. (Para um protótipo descartável de verdade, use a skill `prototipo`.) |
| "A estética de IA serve por enquanto" | Ela sinaliza baixa qualidade. Use o design system real do projeto desde o início. |

## Sinais de alerta

- Componentes com mais de 200 linhas (divida-os)
- Estilos inline ou valores arbitrários em pixels
- Falta de estados de erro, carregamento ou vazio
- Nenhum teste de navegação por teclado
- Cor como único indicador de estado (vermelho/verde sem texto ou ícone)
- Aparência genérica de IA (gradientes roxos, cartões enormes, layouts de estoque)

## Verificação

Depois de construir a UI, confira o que puder com as ferramentas do próprio projeto e revise o resto por esta lista. Não adicione dependências nem instale ferramentas só para verificar; diga quais conferências você não conseguiu rodar.

- [ ] O componente renderiza sem erros no console
- [ ] Todos os elementos interativos são acessíveis por teclado (percorra a página com Tab)
- [ ] Um leitor de tela consegue transmitir o conteúdo e a estrutura da página
- [ ] Responsivo: funciona em 320px, 768px, 1024px e 1440px
- [ ] Estados de carregamento, vazio, erro, sucesso e permissão tratados quando aplicável
- [ ] Segue o design system do projeto (espaçamento, cores, tipografia)
- [ ] O resultado renderizado passa por uma revisão final específica de UI
- [ ] Sem avisos de acessibilidade nas ferramentas de desenvolvedor ou no axe-core
