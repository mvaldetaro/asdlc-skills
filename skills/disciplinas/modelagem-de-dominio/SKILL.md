---
name: modelagem-de-dominio
description: Construa e afine o modelo de domínio do projeto. Use ao discutir terminologia do código, ao escrever ou editar o GLOSSARY.md, ou ao registrar ou editar uma decisão (ADR) na pasta decisoes/ da wiki.
origem: mattpocock/skills (domain-modeling), MIT. Traduzido e adaptado ao layout da wiki em português; reforço de DDD.
---

# Modelagem de domínio

Construa e afine ativamente o modelo de domínio do projeto enquanto projeta. Esta é a disciplina *ativa*: desafiar termos, inventar cenários de borda e escrever o glossário e as decisões no instante em que cristalizam. (Apenas *ler* o `GLOSSARY.md` para pegar vocabulário não é esta skill: é um hábito de uma linha que qualquer skill pratica. Esta skill é para quando você está mudando o modelo, não só consumindo-o.)

## Estrutura de arquivos

A raiz da wiki (`<wiki>`) está em `docs/agents/wiki.md`. Por padrão há um único contexto:

```
<wiki>/
├── README.md              # índice da wiki
├── LOG.md                 # log cronológico
├── GLOSSARY.md            # linguagem ubíqua
├── decisoes/
│   ├── 0001-pedidos-com-event-sourcing.md
│   └── 0002-postgres-para-o-modelo-de-escrita.md
└── dominios/              # contratos e modelo por assunto ou contexto
```

Quando o sistema tem **vários contextos delimitados** (bounded contexts), cada um ganha uma página em `<wiki>/dominios/<contexto>.md` com a descrição do contexto, o glossário local e as relações com os outros contextos (veja [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md)). O `<wiki>/GLOSSARY.md` fica com a linguagem ubíqua compartilhada. Se a wiki já tem páginas de domínio por assunto, respeite essa convenção. Toda página leva frontmatter (veja os formatos).

Crie arquivos sob demanda: só quando houver algo para escrever. Se não existe `<wiki>/GLOSSARY.md`, crie-o quando o primeiro termo se resolver. Se não existe `<wiki>/decisoes/`, crie-a quando a primeira decisão for necessária. Toda página criada entra no índice `<wiki>/README.md` e gera uma entrada em `<wiki>/LOG.md`.

## Durante a sessão

### Desafie contra o glossário

Quando o usuário usar um termo que conflita com a linguagem existente em `GLOSSARY.md`, aponte na hora. "O glossário define 'cancelamento' como X, mas você parece querer dizer Y. Qual dos dois?"

### Afie a linguagem vaga

Quando o usuário usar termos vagos ou sobrecarregados, proponha um termo canônico preciso. "Você diz 'conta': é o Cliente ou o Usuário? São coisas diferentes."

### Discuta cenários concretos

Quando relações de domínio estiverem em discussão, teste-as com cenários específicos. Invente cenários que sondem casos de borda e forcem o usuário a ser preciso sobre as fronteiras entre conceitos.

### Cruze com o código

Quando o usuário afirmar como algo funciona, verifique se o código concorda. Se achar uma contradição, exponha: "Seu código cancela Pedidos inteiros, mas você acabou de dizer que cancelamento parcial é possível. Qual está certo?"

### Atualize o GLOSSARY.md na hora

Quando um termo se resolve, atualize o `GLOSSARY.md` ali mesmo. Não acumule para depois: registre conforme acontece. Use o formato de [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md).

O `GLOSSARY.md` deve ser totalmente desprovido de detalhes de implementação. Não o trate como spec, rascunho ou depósito de decisões de implementação. É um glossário e nada mais.

### Ofereça decisões (ADRs) com parcimônia

Só ofereça registrar uma decisão quando as três condições valerem:

1. **Difícil de reverter**: o custo de mudar de ideia depois é significativo
2. **Surpreendente sem contexto**: um leitor futuro vai se perguntar "por que fizeram assim?"
3. **Resultado de um trade-off real**: havia alternativas genuínas e você escolheu uma por motivos específicos

Se qualquer uma das três faltar, pule o registro. Use o formato de [ADR-FORMAT.md](./ADR-FORMAT.md). Registrar *por que* decidimos é uma das práticas centrais deste pacote: quando a decisão passa nas três condições, escreva-a na hora.
