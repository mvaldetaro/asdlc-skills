---
name: verify
description: "Prova que o trabalho funciona de verdade, na coisa real: roda os portões automáticos, exercita cada critério de aceite em execução e guarda a evidência na wiki. Rodada pelo /implement ao fim do trabalho ou avulsa. Os testes em si nascem do tdd."
origem: addyosmani/agent-skills (test-driven-development, prova-que-funciona) e mattpocock/skills (diagnosing-bugs, pr/evidência), MIT. Escrita nova em pt-BR combinando as duas.
---

# Verificar

Testes são prova, mas só prova do que eles cobrem. Esta skill fecha a lacuna entre "os testes passam" e "funciona de verdade": prove na coisa real. Não declare nada pronto com "deve funcionar"; ou há evidência, ou está **não verificado**.

Escreva o testemunho em português do Brasil. Oculte segredos (`<REDACTED>`) em tudo que for registrado.

## Processo

### 1. Identificar o alvo

Se foi chamada pelo `/implement`, o alvo é o trabalho que acabou de ser feito. Senão, descubra o que está sendo verificado: uma tarefa, uma spec inteira ou a branch atual. Busque os **critérios de aceite** no issue tracker (ou em `.scratch/`) e liste-os. Leia `docs/agents/qualidade.md` para os comandos e a Definition of Done.

### 2. Portões automáticos

Rode, de verdade, e mostre as saídas (não resuma de memória): typecheck, lint, suíte completa de testes e build. Se algum falhar:

- falha de comportamento que você não entende → chame a ferramenta Skill com "diagnostico-de-bugs"
- comportamento sem teste → chame a ferramenta Skill com "tdd" e escreva o teste que falha primeiro (Prove-It: teste vermelho, correção, teste verde)

Um teste que você mesmo acabou de escrever e nunca viu falhar não conta como prova.

### 3. Provar na coisa real

Para **cada critério de aceite**, exercite o sistema em execução, pelo mesmo caminho que um usuário ou chamador real usaria, sem mocks onde der para evitar:

- **UI**: suba o app e use um navegador (Playwright, Chrome DevTools MCP ou equivalente); verifique DOM, console e rede; tire capturas de tela (a melhor evidência para mudança visual; onde elas ficam, veja o passo 4) e percorra a página só pelo teclado. Confira a lista de verificação da skill `frontend` (estados, responsivo, acessibilidade) e, se o projeto permitir, rode uma auditoria de acessibilidade.
- **API**: chame o servidor em execução (curl ou script) e confira status, corpo e efeitos observáveis pela própria interface.
- **CLI ou job**: rode o comando com entrada realista e compare a saída com o esperado.
- **Dado ou migração**: rode em uma cópia ou ambiente descartável e confira contagens e invariantes antes e depois.

Cubra também um caso de erro e um caso de borda por critério, não só o caminho feliz. Se o ambiente real não está acessível (sem credenciais, sem serviço), diga **exatamente o que não pôde ser verificado** e por quê; não substitua por mock em silêncio.

### 4. Guardar a evidência

A evidência duradoura é **texto** mais, quando a mudança é visual, **um par antes/depois curado**. As outras capturas e os artefatos volumosos (HAR, vídeos, traces) são material de trabalho: ficam no diretório temporário do usuário e somem quando o sistema limpa o temporário — o que tiver de durar não pode depender deles.

**Diretório temporário do usuário** (nunca o repositório; informe sempre o caminho absoluto):

- Linux: `$XDG_RUNTIME_DIR`, senão `$TMPDIR`, senão `/tmp`
- macOS: `$TMPDIR` (ex.: `/var/folders/<xx>/<hash>/T/`)
- Windows: `%TEMP%` (ex.: `C:\Users\<usuário>\AppData\Local\Temp`)

Grave em `<tmpdir>/verify-<assunto>-AAAA-MM-DD/`. Para cada mudança visual, recorte a captura ao que mudou e copie só o par antes/depois para a evidência — conferindo antes que nenhum segredo ou dado pessoal aparece, porque pixel não aceita `<REDACTED>`. Do que ficou no temporário, registre o caminho absoluto para quem quiser conferir enquanto ele existir.

Grave a evidência em `<wiki>/evidencias/<assunto>/validacoes-AAAA-MM-DD.md` (e, se houver mais de um par antes/depois, uma pasta `AAAA-MM-DD-<slug>/` ao lado), com frontmatter (`tipo: evidencia`, `fontes`, `verificacao`) e no corpo:

- o que foi verificado e como (comandos exatos), em que ambiente e commit
- o resultado por critério de aceite
- o que ficou **não verificado**, com o motivo
- os artefatos brutos de texto: saídas de comandos, respostas HTTP, logs (segredos ocultos com `<REDACTED>`)
- não nomear pastas com palavras que façam parte da estrutura da wiki, por exemplo "operacoes", pois já existe /operacoes/

`<wiki>/evidencias/` é a camada de provas datadas da wiki: crie arquivos novos; nunca edite nem apague os antigos. Uma verificação nova é um arquivo novo. Isso mantém cada prova fiel à versão que ela descreve.

### 5. Relatar

Apresente uma tabela: critério de aceite → resultado (passou / falhou / não verificado) → link da evidência. Depois confira a Definition of Done item a item e diga quais itens estão cumpridos e quais não. Comente o link da evidência na issue (`gh issue comment` ou o equivalente do tracker).

Termine recomendando `/code-review` se ainda não foi feito, e o UAT (aceite humano) antes do `/wiki`, que absorve as evidências, decisões e lições depois de aprovado.

## Sinais de alerta

- "Está pronto, só não rodei ainda."
- "Os testes passam" usado como sinônimo de funciona, sem rodar o sistema.
- Evidência descrita em prosa sem comando, saída ou, em mudança visual, par antes/depois.
- Captura crua parando em `<wiki>/evidencias/`: imagem na wiki só como par antes/depois curado; o resto vive no diretório temporário.
- Um critério de aceite sem prova e sem a marca "não verificado".
