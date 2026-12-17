---
name: handoff
description: Compacta a conversa atual em um documento de passagem de contexto para outro agente continuar o trabalho. Use ao trocar de ferramenta, de diretório, ao passar o trabalho a um colega ou ao dividir uma tarefa lateral no meio de uma fase.
argument-hint: "Para que a próxima sessão será usada?"
disable-model-invocation: true
origem: mattpocock/skills (handoff), MIT. Traduzido.
---

Escreva um documento de passagem de contexto resumindo a conversa atual para que um agente novo continue o trabalho. Salve no diretório temporário do usuário (Linux: `$XDG_RUNTIME_DIR`, senão `$TMPDIR`, senão `/tmp`; macOS: `$TMPDIR`; Windows: `%TEMP%`), não no espaço de trabalho atual, e informe o caminho absoluto.

Inclua no documento uma seção de "skills sugeridas", nomeando para quais skills o próximo agente deve chamar a ferramenta Skill.

Não duplique conteúdo já registrado em outros artefatos (specs, planos, decisões, issues, commits, diffs). Referencie-os por caminho ou URL.

Oculte qualquer informação sensível, como chaves de API, senhas ou dados pessoais identificáveis.

Se o usuário passou argumentos, trate-os como a descrição do foco da próxima sessão e adapte o documento a isso.
