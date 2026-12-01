---
name: no-comments
description: "Audita comentários no diff com um sub-agente implacável, elimina contornos e propõe codificar restrições reais em tipos, testes ou lint."
disable-model-invocation: true
origem: pstack/skills/no-comments e pstack/agents/comment-sicko.md (cursor/plugins), MIT. Traduzido e adaptado.
---

# No comments

Audite os comentários com um sub-agente em perspectiva limpa e aja sobre os achados aceitos.

## Escopo

Use os arquivos ou o diff informados pelo chamador. Caso contrário, use o diff atual contra a branch base (padrão `main`, ou a branch padrão do repositório), incluindo alterações na árvore de trabalho.

## Passos

1. **Auditar em contexto isolado**: Dispare um sub-agente com janela de contexto nova usando o roteiro de [`AUDITOR-DE-COMENTARIOS.md`](AUDITOR-DE-COMENTARIOS.md) e passe o escopo. Passe o conteúdo (ou caminho) do roteiro diretamente, sem reescrever suas regras.
2. **Revisar o relatório e o diff do sub-agente**:
   - Rejeite edições de código de aplicação, fugas de escopo, exclusões protegidas pelas exceções do roteiro, justificativas de `REMODELAR` mal fundamentadas e apontamentos que tratam código intencional mantido como culpado.
   - Apontamentos de remodelagem sobre surpresas no nosso próprio código continuam acionáveis; não restaure esses comentários. Um comentário só sobrevive com prova de que trata de algo externo que não podemos alterar.
   - Audite supressões de lint e TypeScript com escopo que tenham escapado; supressões que escondem falhas de corretude ou segurança seguem acionáveis.
   - Só restaure remoções com exceção exata e prova no escopo. Antes de aceitar remoções ou manutenções baseadas em alegações rasas (`IMPORTANT`, `não remover`), rastreie o símbolo no código e no histórico (`git log` / PRs). Se a remoção for ambígua, não restaure; se a manutenção for refutada ou continuar ambígua, apague o comentário.
   - Se rejeitar o relatório, reverta as edições do sub-agente e reexecute uma vez apontando a falha. Se falhar uma segunda vez, relate o que ficou aberto e encerre a execução de `/no-comments` como falha.
3. **Tratar alvos simples e desenhar os estruturais**:
   - Corrija diretamente os alvos simples aceitos (ex.: apagar caminho morto, remover parâmetro sem uso, chamar a API real).
   - Se alguma correção pedir mudança estrutural, trace os sistemas afetados, esboce duas formas possíveis (tipos, assinaturas, fronteiras de módulo) e escolha a que dá um único dono a cada estado e expõe menos aos chamadores. Pare no esboço; a implementação fica para o passo 4.
4. **Implementar a menor correção pela causa raiz**:
   - Corrija no ponto em que o estado inválido ou contorno nasce, dentro do escopo, removendo cada contorno nomeado; nunca adicione guardas para esconder sintomas. Se a causa raiz estiver fora do escopo, aplique a menor correção no escopo e relate o restante como aberto.
5. **Codificar restrições reais**:
   - Comentários de restrição (`não remover`, `não alterar texto`, `falar com X antes de mudar`) sobre algo externo que não podemos alterar continuam mantidos. Para os demais, ofereça a codificação mais barata no escopo (tipo, validação em runtime, teste ou regra de lint no CI) e aguarde aprovação interativa (ou pré-aprovação explícita em modo não assistido).
   - Se aprovado, codifique a restrição e apague o comentário. Caso contrário, apague o comentário, relate a restrição como aberta e esboce o trabalho se ficar fora do escopo.
6. **Relatar**: Informe contagem de remoções, comentários restaurados, reexecuções, esboço estrutural, correções feitas, ofertas de codificação, codificações aplicadas, restrições não automatizadas e pendências abertas.
