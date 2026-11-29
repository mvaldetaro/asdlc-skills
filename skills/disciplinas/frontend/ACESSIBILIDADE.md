# Checklist de acessibilidade

Referência rápida para conformidade WCAG 2.2 AA. Use a skill `frontend` ao construir interfaces; ao auditar e corrigir interfaces existentes, percorra esta lista e priorize pelo impacto no usuário.

## Verificações essenciais

### Navegação por teclado
- [ ] Todos os elementos interativos são focalizáveis pela tecla Tab
- [ ] A ordem de foco segue a ordem visual/lógica
- [ ] O foco é visível (contorno/anel nos elementos focados)
- [ ] Widgets personalizados têm suporte a teclado (Enter para ativar, Escape para fechar)
- [ ] Sem armadilhas de teclado (o usuário sempre consegue sair de um componente com Tab)
- [ ] Link "pular para o conteúdo" no topo da página, visível (ao menos) com foco de teclado
- [ ] Modais prendem o foco enquanto abertos e devolvem o foco ao fechar

### Leitores de tela
- [ ] Todas as imagens têm texto `alt` (ou `alt=""` para imagens decorativas)
- [ ] Todos os campos de formulário têm rótulos associados (`<label>` ou `aria-label`)
- [ ] Botões e links têm texto descritivo (não "Clique aqui")
- [ ] Botões só com ícone têm `aria-label`
- [ ] A página tem um único `<h1>` e os títulos não pulam níveis
- [ ] Mudanças dinâmicas de conteúdo são anunciadas (regiões `aria-live`)
- [ ] Tabelas têm cabeçalhos `<th>` com `scope`

### Visual
- [ ] Contraste de texto ≥ 4,5:1 para texto normal ou ≥ 3:1 para texto grande (ao menos 18pt / 24px CSS, ou 14pt / cerca de 18,67px CSS em negrito). Não arredonde para cima uma razão de contraste que falha o limite.
- [ ] Contraste de componentes de UI ≥ 3:1 contra o fundo
- [ ] A cor não é a única forma de transmitir informação
- [ ] O texto pode ser ampliado a 200% sem quebrar o layout
- [ ] Nenhum conteúdo pisca mais de 3 vezes por segundo

### Formulários
- [ ] Todo campo tem rótulo visível
- [ ] Campos obrigatórios indicados (não só por cor)
- [ ] Mensagens de erro específicas e associadas ao campo
- [ ] O estado de erro é visível por mais que a cor (ícone, texto, borda)
- [ ] Erros de envio resumidos e focalizáveis
- [ ] Campos conhecidos usam autocomplete (por exemplo `type="email" autocomplete="email"`)

### Conteúdo
- [ ] Idioma declarado (`<html lang="pt-BR">`)
- [ ] A página tem um `<title>` descritivo
- [ ] Links se distinguem do texto ao redor (não só por cor)
- [ ] Alvos de toque atendem 24x24 px CSS (SC 2.5.8, AA), incluindo suas regras de espaçamento e exceção; 44x44 px CSS é o alvo AAA reforçado (SC 2.5.5)
- [ ] Estados vazios com significado (não telas em branco)

## Padrões comuns de HTML

### Botões versus links

```html
<!-- Use <button> para ações -->
<button onClick={excluir}>Excluir tarefa</button>

<!-- Use <a> para navegação -->
<a href="/tarefas/123">Ver tarefa</a>

<!-- NUNCA use div/span como botões -->
<div onClick={excluir}>Excluir</div>  <!-- RUIM -->
```

### Rótulos de formulário

```html
<!-- Associação explícita de rótulo -->
<label for="email">Endereço de e-mail</label>
<input id="email" type="email" required />

<!-- Envolvimento implícito -->
<label>
  Endereço de e-mail
  <input type="email" required />
</label>

<!-- Rótulo oculto (prefira o visível) -->
<input type="search" aria-label="Buscar tarefas" />
```

### Papéis ARIA

```html
<!-- Navegação -->
<nav aria-label="Navegação principal">...</nav>
<nav aria-label="Links do rodapé">...</nav>

<!-- Mensagens de status -->
<div role="status" aria-live="polite">Tarefa salva</div>

<!-- Mensagens de alerta -->
<div role="alert">Erro: o título é obrigatório</div>

<!-- Diálogos modais -->
<dialog aria-modal="true" aria-labelledby="titulo-dialogo">
  <h2 id="titulo-dialogo">Confirmar exclusão</h2>
  ...
</dialog>

<!-- Estados de carregamento -->
<div role="status" aria-busy="true" aria-label="Carregando tarefas">
  <Spinner />
</div>
```

### Listas acessíveis

```html
<ul role="list" aria-label="Tarefas">
  <li>
    <input type="checkbox" id="tarefa-1" aria-label="Concluir: Comprar mantimentos" />
    <label for="tarefa-1">Comprar mantimentos</label>
  </li>
</ul>
```

## Ferramentas de teste

```bash
# Auditoria automatizada (versões fixadas para comportamento repetível)
npx --yes @axe-core/cli@4.13.0 http://localhost:3000 --exit
npx --yes pa11y@9.1.1 http://localhost:3000

# No navegador
# Chrome DevTools → Lighthouse → Accessibility
# Chrome DevTools → Elements → Accessibility tree

# Teste com leitor de tela
# macOS: VoiceOver (Cmd + F5)
# Windows: NVDA (gratuito) ou JAWS
# Linux: Orca
```

## Referência rápida: regiões ARIA live

| Valor | Comportamento | Use para |
|-------|---------------|----------|
| `aria-live="polite"` | Anunciado na próxima pausa | Atualizações de status, confirmações de salvamento |
| `aria-live="assertive"` | Anunciado imediatamente | Erros, alertas sensíveis ao tempo |
| `role="status"` | Igual a `polite` | Mensagens de status |
| `role="alert"` | Igual a `assertive` | Mensagens de erro |

## Anti-padrões comuns

| Anti-padrão | Problema | Correção |
|---|---|---|
| `div` como botão | Não focalizável, sem suporte a teclado | Use `<button>` |
| Texto `alt` ausente | Imagens invisíveis para leitores de tela | Adicione `alt` descritivo |
| Estados só por cor | Invisíveis para daltônicos | Adicione ícones, texto ou padrões |
| Mídia com reprodução automática | Desorienta e não dá para parar | Adicione controles, não reproduza sozinha |
| Dropdown personalizado sem ARIA | Inutilizável por teclado/leitor de tela | Use `<select>` nativo ou um listbox ARIA correto |
| Remover contornos de foco | O usuário não vê onde está | Estilize os contornos, não os remova |
| Links/botões vazios | Anunciado "link" sem descrição | Adicione texto ou `aria-label` |
| `tabindex > 0` | Quebra a ordem natural de tabulação | Use só `tabindex="0"` ou `-1` |
