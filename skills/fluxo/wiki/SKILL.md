---
name: wiki
description: "Mantém a wiki do projeto: absorve novas fontes (ingest: decisões, evidências, planos encerrados), responde perguntas a partir da wiki (consulta) e verifica a saúde dela (lint). Use depois de /verify ou /ship, ao tomar uma decisão, ou quando pedirem para documentar, atualizar a wiki ou checar a documentação."
disable-model-invocation: true
origem: padrão descrito no gist llm-wiki de Andrej Karpathy (texto próprio), com ADRs e glossário de mattpocock/skills (MIT) e documentação de decisões de addyosmani/agent-skills (MIT).
---

# Wiki

Mantenha a wiki do projeto como um **artefato persistente e cumulativo**, não como documentos que se redescobrem a cada pergunta. Quando uma fonte nova chega, você não só a indexa: você a lê, extrai o que importa e a **integra** à wiki existente, atualizando páginas, apontando contradições e fortalecendo ou desafiando a síntese. O conhecimento é compilado uma vez e mantido atual.

O humano escolhe as fontes, dirige a análise e faz as boas perguntas. Você faz o trabalho de contabilidade: resumir, cruzar referências, arquivar, manter consistência. Escreva em português do Brasil.

A raiz da wiki (`<wiki>`) e as convenções dela estão em `docs/agents/wiki.md`. **Respeite as convenções que a wiki já segue**; não imponha um formato novo sobre páginas existentes.

## As três camadas

1. **Fontes** (planos e anexos encerrados, issues, PRs, commits, specs, saídas de `/verify`). São a fonte da verdade e não são reescritas por você. As que viram prova duradoura ficam em `<wiki>/evidencias/`, datadas, e dali em diante **nunca são editadas**.
2. **A wiki** (`<wiki>/decisoes/`, `dominios/`, `operacao/` e `GLOSSARY.md`). Páginas markdown que **você** cria e mantém. O humano as lê e as revisa.
3. **O schema** (bloco `## Skills de agentes` do `CLAUDE.md`/`AGENTS.md` e `docs/agents/wiki.md`). Diz como a wiki é estruturada e que fluxos seguir. Você e o humano o evoluem juntos.

Dois arquivos na raiz da wiki ajudam a navegar:

- **`<wiki>/README.md`** é o **índice**: catálogo de todas as páginas, cada uma com link e resumo de uma linha, por categoria. Atualize-o em toda operação. Ao responder qualquer pergunta, leia-o primeiro. Isso funciona bem até algumas centenas de páginas; se a wiki crescer além disso, sugira uma busca local sobre os arquivos markdown.
- **`<wiki>/LOG.md`** é o **log cronológico**, só de acréscimo (append-only). Cada entrada começa com um prefixo consistente, para dar `grep`:

  ```
  ## [AAAA-MM-DD] ingest | Título da fonte
  ## [AAAA-MM-DD] consulta | Pergunta
  ## [AAAA-MM-DD] lint | Resumo
  ```

  `grep "^## \[" <wiki>/LOG.md | tail -5` mostra as últimas 5 entradas. O log é cronológico e enxuto: diz só o que aconteceu e quando (ingests, consultas, lints), nada mais.

## Escolha a operação

Pelo argumento do usuário: sem argumento ou com uma fonte → **ingest**; "consulta <pergunta>" ou uma pergunta sobre o projeto → **consulta**; "lint" → **lint**. Se estiver ambíguo, pergunte uma vez.

Se `<wiki>/README.md` ou o bloco de schema não existirem, diga ao usuário para rodar `/setup-asdlc-skills` antes.

## Ingest: absorver uma fonte

Prefira uma fonte por vez e fique envolvido com o usuário: apresente o que extraiu e deixe-o guiar a ênfase.

1. **Oriente-se.** Leia o bloco de schema, `docs/agents/wiki.md`, `<wiki>/README.md` e as últimas entradas do log.
2. **Identifique a fonte.** Tipos mais comuns:
   - uma issue, um PR ou um intervalo de commits (citados, não copiados)
   - uma pasta de evidências de `/verify`
   - um **plano ou TODO encerrado** com seus anexos (veja "Retirada de fontes" abaixo)
   - a conversa atual

   Se a fonte é material bruto de texto ainda não versionado (saída de comando, log, benchmark), salve-o em `<wiki>/evidencias/` com data (segredos ocultos com `<REDACTED>`). Imagem só entra na wiki como par antes/depois curado de mudança visual, como no `/verify`; as demais capturas ficam no diretório temporário do usuário.
3. **Converse sobre os pontos principais** com o usuário antes de escrever.
4. **Decida quais páginas a fonte toca.** Uma fonte pode tocar de 5 a 15 páginas. Atualize páginas existentes em vez de criar duplicatas.
   - **`decisoes/`**: só quando as três condições de `modelagem-de-dominio` valem (difícil de reverter, surpreendente sem contexto, resultado de um trade-off real). Siga o formato de ADR numerado daquela skill. Decisão revista: ADR novo, que substitui o antigo; o antigo é marcado como substituído, nunca reescrito.
   - **`dominios/`** e **`GLOSSARY.md`**: termos novos ou refinados, contratos, relações entre assuntos. O glossário não tem detalhes de implementação.
   - **`operacao/`**: guias, runbooks, flags, ambiente, deploy, incidentes e as **lições aprendidas** (o que não fazer, a armadilha que custou tempo).
5. **Escreva as páginas.** Toda página da wiki leva frontmatter:

   ```yaml
   ---
   titulo: Título da página
   tipo: adr | dominio | operacao | glossario | evidencia | fora-de-escopo
   status: rascunho | vigente | substituido | descontinuado
   atualizado: AAAA-MM-DD
   fontes: [#123, PR #130, commit abc123, evidencias/2026-11-28-feature-x.md]
   verificacao: "o que foi conferido e o que não foi (ex.: contratos conferidos no código; nenhuma suíte executada nesta revisão)"
   ---
   ```

   Um ADR substituído ganha também `substituido_por: NNNN`. O corpo descreve o **estado atual** em linguagem atemporal (o histórico da mudança é do log). Use links markdown relativos entre páginas, para funcionarem no GitHub. Todo fato relevante deve ser rastreável a uma fonte; se a informação não existe, escreva "não informado" em vez de adivinhar. Diga com honestidade o que **não** foi verificado, em `verificacao`. Ao tocar uma página antiga sem frontmatter, acrescente-o; para migrar a wiki inteira de uma vez, proponha um lote revisável por diff.
6. **Aponte contradições, não as resolva em silêncio.** Quando a fonte nova discorda de uma página, marque na página com `> ⚠️ Contradição: ...` citando as duas fontes e leve ao usuário.
7. **Atualize o índice** `<wiki>/README.md` (páginas novas e resumos que mudaram) e **acrescente uma entrada ao log**:

   ```
   ## [AAAA-MM-DD] ingest | <título>
   - Fonte: <referência>
   - Páginas criadas: ...
   - Páginas atualizadas: ...
   - Contradições: ... (ou "nenhuma")
   ```
8. **Mostre o resumo ao usuário** (páginas criadas/alteradas, contradições, decisões registradas) e proponha um commit separado, `docs: ...`. Só comite com a aprovação dele: as mudanças na wiki devem ser sempre revisáveis por diff.

### Retirada de fontes (consolidação de planos encerrados)

Quando a fonte é um plano ou TODO encerrado que o usuário quer retirar do repositório depois de absorvido:

1. Absorva primeiro (passos acima). Nada é retirado antes de o conhecimento estar integrado e revisado.
2. Prove a recuperação: compare **byte a byte** cada arquivo original com o conteúdo do commit que o contém e anote o hash do commit.
3. Registre o commit de onde recuperar cada original no `fontes` do frontmatter das páginas que absorveram a fonte (por exemplo, `commit 5eb2166: docs/planos/plano-x.md`), junto com qualquer ressalva ou pendência na `verificacao`. O `<wiki>/LOG.md` ganha só a entrada comum de ingest.
4. Só retire os originais com a autorização explícita do usuário.

## Consulta: responder a partir da wiki

1. Leia `<wiki>/README.md`, depois as páginas relevantes. Só vá ao código ou às fontes quando a wiki não bastar, e diga isso.
2. Responda com citações às páginas (links) e, quando a página citar fonte, à fonte. Se a wiki discorda do código, diga qual parece mais atual e sugira um ingest.
3. **Boas respostas voltam para a wiki.** Se a resposta é uma comparação, análise ou conexão que valeria guardar, ofereça arquivá-la como página nova (com proveniência) e atualize índice e log (`## [data] consulta | pergunta`). Assim as explorações se acumulam, em vez de sumirem no histórico do chat.

## Lint: verificar a saúde da wiki

Rode periodicamente (por exemplo, ao fim de cada feature) e relate achados por categoria, com o caminho da página:

- **Contradições** entre páginas, ou `⚠️ Contradição` ainda sem resolução
- **Afirmações obsoletas**: páginas que o código ou fontes mais novas já superaram (confira o código real, não só outras páginas)
- **Páginas órfãs**: sem links de entrada ou fora do índice; entradas do índice com link quebrado
- **Conceitos citados sem página própria** e termos usados na wiki ausentes do glossário
- **Glossário ↔ código**: termos definidos mas nunca usados no código (glossário morto) e substantivos comuns do código sem definição
- **ADRs**: numeração quebrada ou repetida, e substituídos sem apontar para o sucessor
- **Imutabilidade violada**: arquivos de `<wiki>/evidencias/` modificados ou apagados (`git log --diff-filter=MD -- <wiki>/evidencias`)
- **Frontmatter**: ausente ou incompleto, sem `fontes` ou `verificacao`, `atualizado` muito defasado, ou `status` incoerente com o conteúdo
- **Segredos**: padrões de credenciais, tokens ou chaves em qualquer arquivo da wiki
- **Lacunas** que uma busca ou uma conversa com o usuário poderia preencher, e novas perguntas que valeria investigar

Corrija sem perguntar apenas o mecânico (índice desatualizado, link quebrado óbvio); o resto vai ao usuário como lista. Termine com uma entrada `## [data] lint | resumo` no log.

## Regras

- Nunca edite nem apague nada em `<wiki>/evidencias/`. Uma verificação nova é um arquivo ou pasta novo.
- Nunca apague uma página da wiki: marque como substituída ou descontinuada e mantenha o link para a sucessora.
- Nunca registre segredos, tokens ou dados pessoais. Oculte com `<REDACTED>`.
- Nunca invente. Sem fonte, "não informado". Sem verificação, diga que não foi verificado.
- Toda página nova ou alterada entra no índice e gera entrada no log.
- Detalhes de implementação não vão para o glossário; decisões de implementação só viram decisão registrada se passarem nas três condições.
- A wiki é um repositório git de markdown: use o histórico, as branches e os PRs para revisar o que você escreveu.
