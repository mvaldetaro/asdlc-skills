---
name: discovery-scope
description: "Seleciona um recorte de um mapa temporário e conduz a discovery somente para ele."
disable-model-invocation: true
origem: Escrita nova para este pacote.
---

# Discovery de um recorte

Esta é a porta de entrada para uma sabatina contida. Ela não chama `/discovery`: como ambas são skills invocadas pelo usuário, conduza aqui o mesmo início chamando as disciplinas necessárias.

## Escolher o recorte

Se o usuário informou um ID e um caminho de mapa, leia `.scratch/escopos/<slug>.md` (incluindo o **Contexto do projeto** no topo), encontre o ID e confirme em uma frase o resultado, as premissas globais aplicáveis e os limites que vai trabalhar.

Se ele informou apenas o caminho, liste os recortes com status `pendente` ou `em discovery`, incluindo ID, nome e dependências, e peça que escolha um. Se informou apenas uma descrição, use-a diretamente, sem criar nem exigir mapa.

Recortes `planejado` não são candidatos. Se o recorte escolhido depende de outro ainda `pendente`, alerte e peça confirmação antes de continuar; a dependência pode ser necessária ou apenas uma ordem recomendada.

Quando houver mapa, altere o status do recorte escolhido para `em discovery`. Preserve o restante do arquivo.

## Conduzir a discovery

Chame a ferramenta Skill para `sabatina` e para `modelagem-de-dominio`. Use as **Principais incertezas** do recorte (quando listadas no mapa) como ponto de partida e conduza a sabatina sobre **somente** o resultado e os limites confirmados.

Trate qualquer pedido que extrapole o limite como uma de três coisas: uma dependência já mapeada, um novo recorte proposto ou algo fora do trabalho atual. Registre a decisão na conversa e prossiga sem expandir a sessão.

Ao encerrar, confirme o entendimento compartilhado. Se veio de um mapa, informe o caminho e o ID exatos que devem acompanhar o próximo `/plan`, por exemplo:

```text
/plan .scratch/escopos/<slug>.md <id>
```

O `/plan` publica a spec, marca o recorte como `planejado` e remove o mapa quando nenhum recorte restar.
