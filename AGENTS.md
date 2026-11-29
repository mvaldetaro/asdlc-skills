# Manutenção do asdlc-skills

Instruções para quem (humano ou agente) edita este repositório.

- Cada skill é uma pasta com um `SKILL.md` e, se necessário, arquivos de apoio **dentro da própria pasta**. A instalação por skill do skills.sh copia só `skills/<grupo>/<nome>/`, então nunca referencie arquivos fora da pasta da skill.
- O frontmatter de todo `SKILL.md` tem `name` (igual ao nome da pasta) e `description` (em português, dizendo **quando usar**).
- Skills de fluxo (`skills/fluxo/`) têm, em geral, `disable-model-invocation: true`: só o usuário as invoca. Exceções deliberadas: `verify` e `code-review`, chamáveis também pelo agente para o `/implement` poder executá-las. Skills de disciplina (`skills/disciplinas/`) podem ser chamadas pelo modelo. Uma skill que só o usuário invoca nunca chama outra que só o usuário invoca.
- Use sempre `<wiki>` para a raiz da wiki (definida em `docs/agents/wiki.md`) e `docs/agents/` para a configuração. Respeite as convenções de uma wiki existente em vez de impor um formato.
- Escreva em português do Brasil. Mantenha termos técnicos consagrados (seam, tracer bullet, ADR) e os nomes de comandos. Prefira nomes que digam o que a skill faz; evite jargão próprio de um autor. Siga `escrita-para-agentes` ao editar skills.
- Cite a origem no frontmatter (`origem:`) e mantenha `THIRD_PARTY_NOTICES.md` em dia ao derivar de outro trabalho.
- Mantenha as skills curtas. Se uma skill passou de ~250 linhas, divida ou mova detalhes para um arquivo de apoio.
