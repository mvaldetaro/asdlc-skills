---
name: uat
description: "UAT (aceitação humana) ao fim de uma tarefa: monta, a partir dos critérios de aceite, o roteiro do que o usuário deve conferir na entrega real — lista ou tabela com como verificar e o que esperar —, colhe o parecer dele e o registra na issue. Use ao fim do /implement, depois de /verify e /code-review, ou quando o usuário pedir para conferir, testar ou aceitar a entrega antes de fechar a tarefa."
origem: Escrita nova para este pacote; formaliza o passo UAT do fluxo descrito no README.
---

# UAT: aceitação humana

O `/verify` prova que o trabalho funciona; o UAT responde "é isto que o usuário queria?". Quem decide é o humano. O seu trabalho é montar o roteiro, orientar a conferência e colher o parecer — a tarefa só está aceita com a palavra do usuário.

Fronteiras, para o UAT não duplicar o que já existe:

- As **provas** (portões automáticos, execução, evidência em `<wiki>/evidencias/`) são do `/verify`; aqui elas são insumo: aponte para a evidência em vez de repetir a prova.
- Os **critérios** vêm da spec ou da issue (critérios de aceite, riscos que impuseram comportamento); cada linha do roteiro tem origem rastreável em um deles.
- O **parecer humano** mora na issue; `<wiki>/evidencias/` continua sendo a camada de provas datadas do `/verify`.

## Processo

### 1. Reunir o alvo

Se foi chamada pelo `/implement`, o alvo é a tarefa que acabou de ser feita. Senão, descubra o que está sendo aceito (uma tarefa, uma spec inteira ou a branch atual). Busque no issue tracker (ou em `.scratch/`) os **critérios de aceite**, os riscos que impuseram comportamento e o campo "comportamento observável em execução". Leia a evidência do `/verify` (link comentado na issue) para saber o que já está provado e onde olhar.

**Pronto quando:** todo critério de aceite da tarefa está listado, e cada item do alvo tem origem em um deles.

### 2. Montar o roteiro

Transforme cada critério em uma linha do roteiro, na linguagem do usuário — o que ele vê e faz, não as camadas de implementação. Apresente como tabela (ou lista numerada, quando couber):

| # | O que conferir | Como verificar | O que esperar | Parecer |
|---|---|---|---|---|
| 1 | <comportamento à vista do usuário> | <passo a passo executável> | <resultado observável> | <vazio; o usuário preenche> |

- **O que conferir**: o comportamento ponta a ponta do ponto de vista de quem usa.
- **Como verificar**: a orientação completa para executar a conferência — comando para subir o app, URL, tela a abrir, dados a preencher, caminho a percorrer. Quem lê deve conseguir fazer sem perguntar mais nada.
- **O que esperar**: o resultado observável ao fim do passo.
- **Parecer**: fica vazio até o passo 3.

Cubra: cada critério de aceite; cada risco que impôs comportamento; o caminho feliz e, quando fizer sentido para o usuário, um caso de erro e um de borda; e o que mudou visualmente (o par antes/depois curado do `/verify` serve de referência). Ordene pelo fluxo que o usuário percorre, não pela ordem da spec. Um item cuja prova o `/verify` já gravou entra como "já provado — conferir só o resultado", com o link da evidência: o roteiro cobre o que falta o humano ver.

**Pronto quando:** todo critério de aceite virou ao menos uma linha e todo "como verificar" é executável sem esforço extra.

### 3. Colher o parecer

Apresente o roteiro e convide o usuário a executá-lo (ou ofereça executar sob o olhar dele, se preferir). Espere o parecer item a item: **aprovado**, **reprovado** (com o motivo) ou **não deu para verificar** (com o motivo). Pergunte e aguarde; a palavra do usuário é a única que aprova.

**Pronto quando:** todo item tem parecer do usuário.

### 4. Registrar o parecer

Comente na issue (`gh issue comment` ou o equivalente do tracker): o parecer por item, o veredito (aprovado / reprovado, com as pendências) e a data.

### 5. Fechar

- **Aprovado** → recomende `/wiki` para a wiki absorver o que a tarefa gerou (decisões, evidências, plano encerrado) e fechar a issue.
- **Reprovado** → devolva as pendências ao ciclo de correção (chame a ferramenta Skill com "tdd" para a correção com teste vermelho, ou volte ao `/implement`), e repita o UAT só do que reprovou. "Não deu para verificar" também é pendência até ficar verificado.

## Sinais de alerta

- Roteiro escrito em termos de implementação ("o endpoint retorna 201") em vez do que o usuário vê.
- "Aprovado" presumido sem o usuário ter dito.
- Repetir no UAT a prova que o `/verify` já gravou, sem abrir o link da evidência.
- Um critério de aceite da tarefa fora do roteiro.
