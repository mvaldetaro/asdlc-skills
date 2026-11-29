# Base de conhecimento de fora de escopo

A pasta `<wiki>/decisoes/fora-de-escopo/` guarda registros persistentes de pedidos de funcionalidade rejeitados. Serve a dois propósitos:

1. **Memória institucional**: por que uma funcionalidade foi rejeitada, para que o raciocínio não se perca quando a issue for fechada
2. **Deduplicação**: quando chega uma issue nova que combina com uma rejeição anterior, a skill pode trazer à tona a decisão anterior em vez de rediscuti-la

Por ser uma decisão registrada, ela vive junto das demais decisões da wiki e entra no índice (`<wiki>/README.md`).

## Estrutura de diretório

```
<wiki>/decisoes/fora-de-escopo/
├── modo-escuro.md
├── sistema-de-plugins.md
└── api-graphql.md
```

Um arquivo por **conceito**, não por issue. Várias issues pedindo a mesma coisa se agrupam sob um arquivo.

## Formato do arquivo

Escreva em estilo descontraído e legível, mais como um pequeno documento de design do que um registro de banco de dados. Use parágrafos, trechos de código e exemplos para tornar o raciocínio claro e útil para quem o encontra pela primeira vez.

```markdown
---
titulo: Modo escuro
tipo: fora-de-escopo
status: vigente
atualizado: AAAA-MM-DD
fontes: ["#42", "#87", "#134"]
verificacao: "motivo conferido no código atual"
---

# Modo escuro

Este projeto não suporta modo escuro nem temas visíveis ao usuário.

## Por que está fora de escopo

O pipeline de renderização assume uma única paleta definida em
`ThemeConfig`. Suportar vários temas exigiria:

- Um provedor de contexto de tema envolvendo toda a árvore de componentes
- Resolução de estilo sensível a tema em cada componente
- Uma camada de persistência para as preferências de tema do usuário

É uma mudança arquitetural significativa que não se alinha ao foco do
projeto em autoria de conteúdo. Temas são uma preocupação dos consumidores
a jusante que embutem ou redistribuem a saída.

```ts
// A interface atual ThemeConfig não foi projetada para troca em tempo de execução:
interface ThemeConfig {
  colors: ColorPalette; // paleta única, resolvida em tempo de build
  fonts: FontStack;
}
```

## Pedidos anteriores

- #42: "Adicionar suporte a modo escuro"
- #87: "Tema noturno para acessibilidade"
- #134: "Opção de tema escuro"
```

### Nomeando o arquivo

Use um nome curto e descritivo em kebab-case para o conceito: `modo-escuro.md`, `sistema-de-plugins.md`, `api-graphql.md`. O nome deve ser reconhecível o bastante para que quem navega pelo diretório entenda o que foi rejeitado sem abrir o arquivo.

### Escrevendo o motivo

O motivo deve ser substantivo: não "não queremos isso", mas por quê. Bons motivos referenciam:

- Escopo ou filosofia do projeto ("Este projeto foca em X; temas são uma preocupação a jusante")
- Restrições técnicas ("Suportar isso exigiria Y, que conflita com nossa arquitetura Z")
- Decisões estratégicas ("Escolhemos A em vez de B porque...")

O motivo deve ser durável. Evite referenciar circunstâncias temporárias ("estamos ocupados agora"); isso não é rejeição de verdade, é adiamento.

## Quando consultar `fora-de-escopo/`

Durante a triagem (passo 1: reunir contexto), leia todos os arquivos da pasta. Ao avaliar uma issue nova:

- Verifique se o pedido combina com um conceito já fora de escopo
- A comparação é por similaridade de conceito, não por palavra-chave: "tema noturno" combina com `modo-escuro.md`
- Se houver correspondência, mostre ao mantenedor: "Isto é parecido com `fora-de-escopo/modo-escuro.md`. Rejeitamos isso antes porque [motivo]. Você ainda pensa assim?"

O mantenedor pode:

- **Confirmar**: a issue nova entra na lista "Pedidos anteriores" do arquivo existente e é fechada
- **Reconsiderar**: o arquivo é apagado ou atualizado e a issue segue pela triagem normal
- **Discordar**: as issues são parecidas mas distintas; siga a triagem normal

## Quando escrever em `fora-de-escopo/`

Somente quando um **enhancement** (não um bug) é _rejeitado_ como `wontfix`.

**Não** escreva aqui quando algo é fechado como `wontfix` por **já estar implementado**. Isso é uma funcionalidade construída, não rejeitada; registrá-la envenenaria as verificações de deduplicação com falsas rejeições. Em vez disso, o comentário de fechamento aponta para onde a funcionalidade já vive.

O fluxo:

1. O mantenedor decide que um pedido está fora de escopo
2. Verifique se já existe um arquivo correspondente
3. Se sim: acrescente a issue nova à lista "Pedidos anteriores"
4. Se não: crie um arquivo novo com o nome do conceito, a decisão, o motivo e o primeiro pedido anterior
5. Poste um comentário na issue explicando a decisão e mencionando o arquivo
6. Feche a issue com a label `wontfix`
7. Atualize o índice e o log da wiki

## Atualizando ou removendo arquivos de fora de escopo

Se o mantenedor mudar de ideia sobre um conceito antes rejeitado:

- Marque o arquivo como substituído (ou apague-o, se o mantenedor pedir) e registre o motivo da mudança na entrada do log
- A skill não precisa reabrir issues antigas; são registros históricos
- A issue nova que provocou a reconsideração segue pela triagem normal
