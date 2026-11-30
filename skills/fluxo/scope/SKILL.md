---
name: scope
description: "Avalia um pedido amplo, propõe recortes independentes para discovery e, se o usuário quiser, guarda um mapa temporário deles."
disable-model-invocation: true
origem: Escrita nova para este pacote.
---

# Recortar o pedido

Use esta skill antes da `/discovery` quando o pedido inicial parece grande o bastante para diluir a sabatina. O objetivo é obter recortes que caibam em uma sessão de discovery; não produzir uma spec, tarefas ou decisões de implementação.

## 1. Avaliar

Reescreva o pedido em uma frase e diga se ele precisa ser recortado. Recomende recortar quando combinar capacidades com resultados verificáveis separadamente, atores distintos, dependências ordenáveis ou decisões que competem pela mesma conversa. Mantenha um único escopo quando há um único resultado do usuário e as decisões são inseparáveis.

Declare o diagnóstico e as suposições que o sustentam. Se faltar uma informação que muda materialmente a divisão, faça apenas essa pergunta antes de propor os recortes.

## 2. Propor o mapa

Quando recomendar recortar, proponha poucos recortes claros; se houver muitos, agrupe-os em capacidades de nível mais alto ou faça uma divisão em duas etapas — nunca camadas técnicas, componentes ou tarefas. Para cada um, informe:

- **ID** estável em kebab-case;
- **Nome** curto;
- **Resultado** observável para quem usa;
- **Limite**: o que pertence e o que fica explicitamente fora;
- **Depende de**: outros IDs, se houver;
- **Decisão inicial**: a primeira incerteza que a sabatina deve resolver.

Ordene pelas dependências e pelo risco. Não invente detalhe para preencher lacunas: registre-o como decisão inicial. Confirme com o usuário se a divisão e a ordem estão corretas antes de continuar.

## 3. Guardar o mapa (opcional)

Depois da aprovação, pergunte se o usuário quer preservar o mapa entre sessões. Sem confirmação, entregue o mapa na conversa e encerre.

Com confirmação, crie `.scratch/escopos/<slug-do-pedido>.md` com este formato:

```markdown
# Mapa de escopos: <nome>

> Artefato temporário criado por `/scope`. `/discovery-scope` marca o recorte em discovery e `/plan` o marca como planejado. O mapa é removido após todos os recortes virarem specs.

| ID | Nome | Status | Depende de |
|---|---|---|---|
| <id> | <nome> | pendente | <ids ou —> |

## <id>: <nome>

**Resultado:** <resultado observável>

**Limite:** <dentro e fora>

**Decisão inicial:** <incerteza>
```

O artefato é memória de trabalho, não documentação do projeto: não o coloque na wiki, não faça commit e não replique seu conteúdo em outros arquivos. Ao terminar, informe o caminho e diga para iniciar um recorte com `/discovery-scope .scratch/escopos/<slug-do-pedido>.md <id>` em uma sessão limpa.
