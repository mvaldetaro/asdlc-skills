# Issue tracker: markdown local

Issues e specs vivem como arquivos markdown em `.scratch/` neste repositório.

## Convenções

- Uma feature por diretório: `.scratch/<slug-da-feature>/`
- A spec é `.scratch/<slug-da-feature>/spec.md`
- As tarefas são `.scratch/<slug-da-feature>/issues/<NN>-<slug>.md`, numeradas a partir de `01` em ordem de dependência (bloqueadoras primeiro)
- Cada arquivo de tarefa tem o campo **Bloqueada por:** (números/títulos) e **Status:** (`ready-for-agent`, `ready-for-human`, `em-andamento`, `concluida`)
- Comentários e notas de triagem vão como seções acrescentadas ao fim do arquivo, com data

## Quando uma skill disser "publicar no issue tracker"

Crie o arquivo no caminho acima.

## Quando uma skill disser "buscar a tarefa relevante"

Leia o arquivo cujo número ou slug o usuário indicou.
