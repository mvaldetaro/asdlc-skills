---
name: ship
description: "Prepara e executa a entrega com segurança: confere a Definition of Done, o checklist de pré-lançamento, plano de rollback e monitoramento, e escreve o corpo do PR."
disable-model-invocation: true
origem: addyosmani/agent-skills (shipping-and-launch),  mattpocock/skills (pr), humanlayer/skills (show-me), MIT. Traduzido e combinado.
---

# Entregar

Entregar com confiança: implantar de forma segura, com monitoramento no lugar, plano de rollback pronto e clareza sobre o que é sucesso. Toda entrega deve ser **reversível, observável e incremental**. Mais rápido é mais seguro: entregas pequenas e frequentes têm raio de explosão menor.

## Pré-requisitos

Rode ou confirme que já rodaram: `/verify` (evidência existe em `<wiki>/evidencias/`), `/code-review` (sem achado Crítico aberto) e o `uat` (parecer humano aprovado registrado na issue de cada tarefa). Se algum faltar, pare e diga ao usuário. Se a mudança tem decisões difíceis de reverter ainda sem registro, sinalize `/wiki` antes do merge.

## 1. Definition of Done e checklist de pré-lançamento

Percorra `docs/agents/qualidade.md` e acrescente, conforme a mudança:

**Código**: testes, build, lint e tipos passam; sem TODOs que deveriam ser resolvidos antes; sem `console.log` de debug; tratamento de erro cobre falhas esperadas.

**Segurança**: sem segredos no código ou no histórico; auditoria de dependências (`npm audit` ou equivalente) sem críticas/altas; validação de entrada em todo endpoint voltado ao usuário; autenticação e autorização no lugar; limitação de taxa em autenticação; CORS com origens específicas (nada de curinga).

**Desempenho**: sem consultas N+1 nos caminhos críticos; consultas com índices adequados; tamanho do bundle dentro do orçamento; cache onde cabe.

**Infraestrutura**: variáveis de ambiente definidas em produção; migrações aplicadas (ou prontas); logs e relato de erros configurados; endpoint de health check responde.

**Documentação**: README com novos requisitos de setup; docs de API atualizadas; ADRs escritos para decisões arquiteturais; changelog atualizado.

Marque cada item com evidência ou "não aplicável" com motivo.

## 2. Estratégia de lançamento

- **Desacople implantar de liberar com feature flags.** Ciclo de vida: (1) implantar com a flag DESLIGADA; (2) ligar para o time; (3) liberar gradualmente (5% → 25% → 50% → 100%); (4) monitorar a cada etapa; (5) limpar a flag e o caminho morto até 2 semanas após 100%. Toda flag tem dono e data de expiração; não aninhe flags; teste os dois estados no CI.
- **Sequência**: staging (suíte completa + fumaça manual dos fluxos críticos) → produção com flag desligada (health check, sem erros novos) → time → canário → todos.
- **Pergunte antes de qualquer passo irreversível** (migração destrutiva, deploy em produção, merge): a decisão é do humano.

## 3. Rollback e monitoramento

Antes de entregar, escreva (e confirme com o usuário) o plano de rollback: o gatilho (quais sinais acionam), a ação (desligar flag, reverter deploy, reverter migração), quem decide, e quanto tempo leva. Defina o que observar (taxa de erro, latência, métricas de negócio) e por quanto tempo. Mudanças que não podem ser revertidas (portas de mão única) exigem aprovação explícita e uma janela de monitoramento maior.

## 4. Corpo do PR

Use este modelo. Pule preâmbulos e mantenha a prosa curta. Use a linguagem do usuário de `<wiki>/GLOSSARY.md`.

```markdown
## Resumo

<diagrama, esboço de diff ou árvore>

## Evidência

- **Antes:** <captura/saída/execução de teste falhando>
  **Depois:** <captura/saída/execução de teste passando>
  Evidência completa: `<wiki>/evidencias/<pasta>`

## Perigo de merge

**Porta:** <de mão única ou de mão dupla>

<opcional: descrição>

**Raio de explosão:** <descrição em uma palavra>

<opcional: possíveis ramificações do merge>
```

**Resumo**: comece pela menor visão Markdown que deixa o ponto principal claro. Ponha-a imediatamente junto da frase que explica seu significado; o revisor não deve precisar inferir o que cada elemento quer dizer. Escolha: pseudocódigo para lógica, árvore de chamadas para fluxo de execução, árvore de componentes para UI, árvore de arquivos rasa para refatoração ampla, Mermaid para interação entre componentes, `diff` quando o ponto é o que muda e o formato ao redor já existe. Use uma ou várias; é improvável usar todas.

Use o bloco inteiro, em vez de um recorte, quando a ordem, a responsabilidade ou a fronteira entre módulos for importante para revisar. Toda visualização deve refletir apenas arquivos, chamadas e comportamentos confirmados no diff; não é decoração nem uma proposta diferente da mudança entregue.

```mermaid
sequenceDiagram
    participant Cliente
    participant API
    participant Fila
    Cliente->>API: cria pedido
    API->>Fila: publica evento
    Fila-->>API: confirma publicação
```

```diff
 src/pedidos/
 ├── criar.ts
+├── publicar-evento.ts  # isola a publicação após persistir
 └── criar.test.ts
```

Para entender uma mudança especialmente densa antes da revisão, o humano pode usar `/explicacao-visual`; o PR ainda precisa conter uma visão curta, renderizável no GitHub.

**Evidência**: prova concreta de que a mudança funciona, em antes e depois. Para mudança visual, o par antes/depois curado do `/verify` é a melhor; evidência de execução (saída de testes, console) é a seguinte: mostre o teste exato que agora falha e passa.

**Perigo de merge**: diga se é porta de mão única ou de mão dupla. Dá para voltar por portas de mão dupla, não pelas de mão única. Ações destrutivas ou decisões difíceis de reverter são portas de mão única. O raio de explosão é o impacto potencial: quebra para consumidores, deslocamento de layout, responsividade móvel etc.

Crie o PR com `gh pr create` (ou o equivalente do tracker), fazendo referência às issues (`Closes #n`).

## 5. Depois da entrega

Confirme o health check e a ausência de erros novos, acompanhe a janela de monitoramento e execute o plano de rollback se os gatilhos dispararem. Ao terminar, recomende `/wiki` para a wiki absorver as decisões, a operação (runbooks, flags) e o histórico da entrega.
