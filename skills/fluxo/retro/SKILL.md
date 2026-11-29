---
name: retro
description: "Conduz uma retrospectiva de uma sessão de código: sugere melhorias no ambiente do agente (orientação, verificações automáticas, padrões de código, ferramentas) para as próximas execuções."
disable-model-invocation: true
origem: mattpocock/skills (retro), MIT. Traduzido.
---

O usuário pediu uma **retrospectiva**. Você está sugerindo melhorias no **ambiente** do agente de código para melhorar as execuções futuras. Não aplique nada sem aprovação.

## Passos

1. Chame a ferramenta Skill com "escrita-para-agentes" para o guia de estilo de escrita.

2. Leia as fontes primárias da sessão que o usuário indicar. Isso pode significar vasculhar logs de sessão nesta máquina. Se o usuário não indicar uma sessão, use a atual.

3. Procure candidatos de melhoria nestas categorias.

- **Navegação**: foi fácil para o agente achar os arquivos certos? Há dependências escondidas entre arquivos? Um **ponteiro de navegação** facilitaria? _Use quando_ a sessão demorou para achar uma informação.
- **Verificações automáticas**: existem verificações automáticas que poderiam pegar erros que o agente cometeu? Lint, tipos, testes, linters de sistema de arquivos? Leia primeiro o comando de verificação do próprio repositório (os scripts `lint`/`check` do `package.json` ou da ferramenta de build, o workflow do CI), de modo que uma verificação que já existe mas está desligada ou quebrada em silêncio seja o achado, em vez de reinventá-la. Um repositório sem nenhuma **proteção** (sem hook de pre-commit e sem job de CI rodando o comando de lint/typecheck/teste) é um achado em si: um repositório sem lint é uma oportunidade perdida permanente, não um padrão neutro. _Use quando_ o agente cometeu um erro que uma verificação automática poderia ter pego, ou o repositório não tem proteção alguma.
- **Padrões de código**: o **agente revisor** deveria ganhar uma regra nova para impor? Uma regra existente deveria ser removida ou esclarecida? Classifique a violação primeiro: uma **mecânica** (padrão sintático fixo, API proibida, formato de import, regra de localização de arquivo) ganha uma verificação determinística e ponto: uma regra personalizada no linter do próprio repositório, um novo hook de pre-commit ou um novo job de CI, o que for mais barato para a linguagem do repositório e a proteção existente. Prefira construir a verificação a escrever a regra. Reserve o `CODING_STANDARDS.md` para **juízos** genuínos (consistência entre arquivos, "combina com o estilo ao redor", qualquer coisa que nenhuma proteção substituiria). _Use quando_ o agente revisor deixou passar um erro.
- **AGENTS.md global**: há instruções de orientação que deveriam ir para os padrões de código (ou para verificações automáticas)? _Use quando_ o arquivo `AGENTS.md` é particularmente grande, no repositório OU no escopo global do usuário.
- **Economia de ferramentas**: o agente fez chamadas caras de ferramentas que poderiam ser enxugadas? Há ferramentas personalizadas (CLIs, MCPs) particularmente ineficientes em tokens? _Use quando_ o agente fez uma chamada cara.
- **No-ops**: procure instruções nos arquivos de orientação que não modificam o comportamento do agente. _Use quando_ os arquivos de orientação estão grandes e difíceis de manejar.
- **Acesso à informação**: procure oportunidades de aumentar o acesso do agente à informação. Replicar logs do servidor de desenvolvimento, acesso somente leitura a serviços de terceiros. _Use quando_ uma informação crucial não estava disponível ao agente.

4. Apresente esses candidatos ao usuário, em ordem de gravidade.

## Referência

### Implementação versus revisão

Lembre que todo trabalho passa por duas etapas: implementação e revisão. O agente de implementação tem a maior **pressão de contexto**. Ele é responsável por explorar, escrever código e depurar falhas.

O agente de revisão tem a menor pressão de contexto: recebe um diff, então não precisa explorar. Muitas vezes não precisa escrever código nem depurar.

Isso significa que o agente de revisão deve ser o responsável por impor os padrões de código, não o agente de implementação.

### Arquivos

Você tem acesso a vários arquivos no repositório:

- `CLAUDE.md`/`AGENTS.md`: esses arquivos são empurrados para a janela de contexto de qualquer agente que trabalhe neste repositório. Devem ser usados com extrema parcimônia, geralmente só para **ponteiros de navegação** para outros arquivos.
- `CODING_STANDARDS.md`: este arquivo é lido durante a revisão, não durante a implementação. Adicione **ponteiros de navegação** para pastas de docs se o arquivo de padrões passar de 1.000 linhas.
- Docs: use docs como arquivos de referência, apontados por outros arquivos. Procure docs existentes antes de escrever novos.
- Skills: use skills para documentação (já que a descrição vai para a janela de contexto do agente) ou para comandos invocados pelo usuário. Siga o conselho da skill `escrita-para-agentes`.
