# Bons e maus testes

## Bons testes

**Estilo integração**: teste por interfaces reais, não por mocks de partes internas.

```typescript
// BOM: testa comportamento observável
test("usuário consegue finalizar a compra com carrinho válido", async () => {
  const carrinho = criarCarrinho();
  carrinho.adicionar(produto);
  const resultado = await finalizarCompra(carrinho, meioDePagamento);
  expect(resultado.status).toBe("confirmada");
});
```

Características:

- Testa o comportamento com que usuários/chamadores se importam
- Usa apenas a API pública
- Sobrevive a refatorações internas
- Descreve O QUÊ, não COMO
- Uma asserção lógica por teste

## Maus testes

**Testes de detalhe de implementação**: acoplados à estrutura interna.

```typescript
// RUIM: testa detalhes de implementação
test("finalizarCompra chama servicoPagamento.processar", async () => {
  const mockPagamento = jest.mock(servicoPagamento);
  await finalizarCompra(carrinho, pagamento);
  expect(mockPagamento.processar).toHaveBeenCalledWith(carrinho.total);
});
```

Sinais de alerta:

- Mock de colaboradores internos
- Teste de métodos privados
- Asserções sobre contagem/ordem de chamadas
- O teste quebra ao refatorar sem mudança de comportamento
- O nome do teste descreve COMO, não O QUÊ
- Verificação por meios externos em vez da interface

```typescript
// RUIM: contorna a interface para verificar
test("criarUsuario grava no banco", async () => {
  await criarUsuario({ nome: "Alice" });
  const linha = await db.query("SELECT * FROM usuarios WHERE nome = ?", ["Alice"]);
  expect(linha).toBeDefined();
});

// BOM: verifica pela interface
test("criarUsuario torna o usuário recuperável", async () => {
  const usuario = await criarUsuario({ nome: "Alice" });
  const recuperado = await obterUsuario(usuario.id);
  expect(recuperado.nome).toBe("Alice");
});
```

**Testes tautológicos**: o valor esperado repete a implementação, então o teste passa por construção.

```typescript
// RUIM: o esperado é recalculado do mesmo jeito que o código calcula
test("calcularTotal soma os itens", () => {
  const itens = [{ preco: 10 }, { preco: 5 }];
  const esperado = itens.reduce((soma, i) => soma + i.preco, 0);
  expect(calcularTotal(itens)).toBe(esperado);
});

// BOM: o esperado é um literal conhecido e independente
test("calcularTotal soma os itens", () => {
  expect(calcularTotal([{ preco: 10 }, { preco: 5 }])).toBe(15);
});
```
