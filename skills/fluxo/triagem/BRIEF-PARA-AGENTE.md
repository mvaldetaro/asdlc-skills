# Escrevendo briefs para agentes

Um brief para agente é um comentário estruturado postado em uma issue quando ela passa para `ready-for-agent`. É a especificação autoritativa a partir da qual um agente sem supervisão vai trabalhar. O corpo original e a discussão são contexto: o brief é o contrato.

O brief diz **o que o agente deve fazer**: construir a mudança do zero.

## Princípios

### Durabilidade acima de precisão

A issue pode ficar em `ready-for-agent` por dias ou semanas. O código vai mudar nesse meio-tempo. Escreva o brief para continuar útil mesmo quando arquivos forem renomeados, movidos ou refatorados.

- **Faça** descrever interfaces, tipos e contratos de comportamento
- **Faça** nomear tipos, assinaturas de função ou formatos de configuração específicos que o agente deve procurar ou modificar
- **Não** referencie caminhos de arquivo: ficam desatualizados
- **Não** referencie números de linha
- **Não** presuma que a estrutura atual da implementação permanecerá a mesma

### Comportamental, não procedimental

Descreva **o que** o sistema deve fazer, não **como** implementar. O agente vai explorar o código do zero e tomar as próprias decisões de implementação.

- **Bom:** "O tipo `SkillConfig` deve aceitar um campo opcional `schedule` do tipo `CronExpression`"
- **Ruim:** "Abra src/types/skill.ts e adicione um campo schedule na linha 42"
- **Bom:** "Quando um usuário roda `/triagem` sem argumentos, deve ver um resumo das issues que precisam de atenção"
- **Ruim:** "Adicione um switch na função principal do handler"

### Critérios de aceite completos

O agente precisa saber quando terminou. Todo brief deve ter critérios de aceite concretos e testáveis. Cada critério deve ser verificável de forma independente.

- **Bom:** "Rodar `gh issue list --label needs-triage` devolve as issues que passaram pela classificação inicial"
- **Ruim:** "A triagem deve funcionar corretamente"

### Limites de escopo explícitos

Diga o que está fora de escopo. Isso impede o agente de capricho excessivo ou de fazer suposições sobre funcionalidades adjacentes.

## Modelo

```markdown
## Brief para agente

**Categoria:** bug / enhancement
**Resumo:** descrição de uma linha do que precisa acontecer

**Comportamento atual:**
Descreva o que acontece agora. Para bugs, é o comportamento quebrado.
Para enhancements, é o status quo sobre o qual a funcionalidade se constrói.

**Comportamento desejado:**
Descreva o que deve acontecer depois que o trabalho do agente terminar.
Seja específico sobre casos de borda e condições de erro.

**Interfaces principais:**
- `NomeDoTipo`: o que precisa mudar e por quê
- tipo de retorno de `nomeDaFuncao()`: o que devolve hoje e o que deveria devolver
- Formato de configuração: quaisquer opções novas necessárias

**Critérios de aceite:**
- [ ] Critério específico e testável 1
- [ ] Critério específico e testável 2
- [ ] Critério específico e testável 3

**Fora de escopo:**
- Coisa que NÃO deve ser alterada ou tratada nesta issue
- Funcionalidade adjacente que pode parecer relacionada mas é separada
```

## Exemplos

### Bom brief (bug)

```markdown
## Brief para agente

**Categoria:** bug
**Resumo:** O truncamento da descrição de uma skill corta no meio da palavra e gera saída quebrada

**Comportamento atual:**
Quando a descrição de uma skill passa de 1024 caracteres, ela é truncada
exatamente em 1024 caracteres, sem respeitar limites de palavra. Isso gera
descrições que terminam no meio da palavra (por exemplo, "Use quando o usuário quiser confi").

**Comportamento desejado:**
O truncamento deve quebrar na última fronteira de palavra antes de 1024
caracteres e acrescentar "..." para indicar o truncamento.

**Interfaces principais:**
- O campo `description` do tipo `SkillMetadata`: nenhuma mudança de tipo,
  mas a lógica de validação/processamento que o preenche precisa respeitar
  fronteiras de palavra
- Qualquer função que leia o frontmatter do SKILL.md e extraia a descrição

**Critérios de aceite:**
- [ ] Descrições com menos de 1024 caracteres permanecem inalteradas
- [ ] Descrições com mais de 1024 caracteres são truncadas na última fronteira
      de palavra antes de 1024 caracteres
- [ ] Descrições truncadas terminam com "..."
- [ ] O comprimento total incluindo "..." não passa de 1024 caracteres

**Fora de escopo:**
- Mudar o próprio limite de 1024 caracteres
- Suporte a descrições de várias linhas
```

### Bom brief (enhancement)

```markdown
## Brief para agente

**Categoria:** enhancement
**Resumo:** Suportar a pasta `fora-de-escopo/` para registrar pedidos de funcionalidade rejeitados

**Comportamento atual:**
Quando um pedido é rejeitado, a issue é fechada com a label `wontfix` e um
comentário. Não há registro persistente da decisão nem do raciocínio. Pedidos
semelhantes no futuro exigem que o mantenedor lembre ou procure a discussão anterior.

**Comportamento desejado:**
Os pedidos rejeitados devem ser documentados em arquivos `fora-de-escopo/<conceito>.md`
que registram a decisão, o raciocínio e os links para todas as issues que
pediram a funcionalidade. Ao triar issues novas, esses arquivos devem ser
consultados em busca de correspondências.

**Interfaces principais:**
- Formato de arquivo markdown em `fora-de-escopo/`: cada arquivo tem um título
  `# Nome do conceito`, uma seção de motivo e uma lista de pedidos anteriores
  com links de issues
- O fluxo de triagem deve ler todos os arquivos cedo e comparar as issues
  recebidas por similaridade de conceito

**Critérios de aceite:**
- [ ] Fechar uma funcionalidade como wontfix cria/atualiza um arquivo em `fora-de-escopo/`
- [ ] O arquivo inclui a decisão, o raciocínio e o link da issue fechada
- [ ] Se já existe um arquivo correspondente, a issue nova entra na lista de
      pedidos anteriores em vez de criar um duplicado
- [ ] Durante a triagem, os arquivos existentes são consultados e mostrados
      quando uma issue nova combina com uma rejeição anterior

**Fora de escopo:**
- Correspondência automática (um humano confirma)
- Reabrir funcionalidades rejeitadas antes
- Relatos de bug (só rejeições de enhancement vão para `fora-de-escopo/`)
```

### Mau brief

```markdown
## Brief para agente

**Resumo:** Consertar o bug da triagem

**O que fazer:**
A coisa da triagem está quebrada. Olhe o arquivo principal e conserte.
A função perto da linha 150 tem o problema.

**Arquivos a mudar:**
- src/triage/handler.ts (linha 150)
- src/types.ts (linha 42)
```

Isto é ruim porque:
- Sem categoria
- Descrição vaga ("a coisa da triagem está quebrada")
- Referencia caminhos de arquivo e números de linha que ficarão desatualizados
- Sem critérios de aceite
- Sem limites de escopo
- Sem descrição de comportamento atual versus desejado
