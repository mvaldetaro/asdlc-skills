---
name: explicacao-visual
description: "Ajuda o usuário a entender o tópico atual visualmente com diagramas concisos, esboços de código e artefatos HTML focados."
disable-model-invocation: true
origem: humanlayer/skills (show-me), MIT. Traduzido e adaptado.
---

Ajude o usuário a entender o tópico atual da conversa visualmente. Pule o preâmbulo e mantenha a prosa breve. Escolha a menor visão que deixa o ponto principal claro.

- Mostre uma lógica ou algoritmo como pseudocódigo:

```text
ao(salvar)
  se conteúdo não mudou
    retorna resultado em cache
  grava novo conteúdo
  retorna resultado novo
```

- Mostre fluxo de controle em tempo de execução como árvore de chamadas:

```text
enviarFormulario
  criarSessao
    persistirPrompt
    iniciarAgente
  navegarParaSessao
```

- Mostre estrutura de UI como árvore de componentes, incluindo estado e fronteiras de módulo que importam:

```tsx
<PaginaSessao> (apps/exemplo/src/routes/sessao.tsx)
  useEventosSessao()
  <BarraSessao>
    <BotaoExecutarSkill> (packages/ui)
```

- Mostre responsabilidade de arquivos ou uma refatoração ampla como árvore de arquivos rasa:

```text
src/
├── comandos/       # interpreta ações do usuário
├── sessoes/        # dona do estado da sessão
└── transporte/     # envia requisições à API
```

- Mostre interação entre componentes, fluxo de controle ou fluxo de dados com Mermaid:

```mermaid
sequenceDiagram
    participant Usuario
    participant UI
    participant Daemon
    Usuario->>UI: escolhe comando
    UI->>Daemon: envia prompt expandido
    Daemon-->>UI: transmite resultado
```

- Use `diff` quando o ponto é o que muda e o formato ao redor já existe. Case o formato do diff com o tópico.

Para uma mudança de componente:

```diff
 <PaginaSessao>
   useEventosSessao()
   <BarraSessao>
+    <BotaoExecutarSkill />
   <LinhaTempoSessao>
+    <CartaoResultadoSkill />
```

Para uma mudança de estrutura de arquivos:

```diff
 src/
 ├── comandos/
+│   └── explicacao-visual.ts  # expande o comando slash
 ├── sessoes/
-└── transporte.ts
+└── transporte/
+    ├── cliente.ts
+    └── stream.ts
```

Para uma mudança em árvore ou pilha de chamadas:

```diff
 enviarFormulario
   criarSessao
     persistirPrompt
+    expandirMencaoSkill
     iniciarAgente
-  navegarParaSessao
+  navegarParaSessao
+    assinarEventos
```

Para uma mudança de estado ou fluxo de controle:

```diff
 ao(salvar)
-  grava conteúdo
+  se conteúdo não mudou
+    retorna resultado em cache
+  grava novo conteúdo
+  invalida cache
```

- Mostre o bloco inteiro quando a maior parte dele for nova, quando omitir contexto esconderia dono ou ordem, ou quando o usuário precisar de um formato-alvo copiável:

```ts
function expandirSkill(comando: string): string {
  const nomeSkill = comando.slice(1)
  return `use a skill ${nomeSkill}`
}
```

- Para uma UI visual, layout, comparação de estados ou conceito denso demais para Mermaid, escreva um único arquivo HTML focado — um diagrama, um infográfico ou uma apresentação curta de slides, o que servir melhor ao ponto. Combine com as cores, tipografia, espaçamento e componentes do produto; use rótulos e dados reais; suporte desktop e mobile. Grave no diretório temporário do usuário (Linux: `$XDG_RUNTIME_DIR`, senão `$TMPDIR`, senão `/tmp`; macOS: `$TMPDIR`; Windows: `%TEMP%`) em `<tmpdir>/explicacao-visual-<descricao>.html` para não sujar o repositório, e abra-o para o usuário (`xdg-open` no Linux, `open` no macOS, `start` no Windows), informando o caminho absoluto.

### Orientações

Coloque cada visual ao lado do texto curto que ele apoia. Mantenha apenas as chamadas, arquivos, props, estados e fronteiras necessários para responder à pergunta atual do usuário ou às opções para resolver o ponto em discussão. Baseie-se apenas no código, no diff e na conversa confirmados, sinalizando qualquer suposição ou lacuna.

Você pode usar uma dessas visões ou várias; é improvável usar todas. Use seu julgamento para não sobrecarregar o usuário.
