# Quando usar mocks

Faça mock **somente nas fronteiras do sistema**:

- APIs externas (pagamento, e-mail etc.)
- Bancos de dados (às vezes: prefira um banco de teste)
- Tempo e aleatoriedade
- Sistema de arquivos (às vezes)

Não faça mock de:

- Suas próprias classes/módulos
- Colaboradores internos
- Qualquer coisa que você controla

## Projetando para facilitar mocks

Nas fronteiras do sistema, projete interfaces fáceis de mockar:

**1. Use injeção de dependência**

Passe dependências externas em vez de criá-las por dentro:

```typescript
// Fácil de mockar
function processarPagamento(pedido, clientePagamento) {
  return clientePagamento.cobrar(pedido.total);
}

// Difícil de mockar
function processarPagamento(pedido) {
  const cliente = new ClienteStripe(process.env.STRIPE_KEY);
  return cliente.cobrar(pedido.total);
}
```

**2. Prefira interfaces estilo SDK a buscadores genéricos**

Crie funções específicas para cada operação externa em vez de uma função genérica com lógica condicional:

```typescript
// BOM: cada função é mockável de forma independente
const api = {
  obterUsuario: (id) => fetch(`/usuarios/${id}`),
  obterPedidos: (usuarioId) => fetch(`/usuarios/${usuarioId}/pedidos`),
  criarPedido: (dados) => fetch('/pedidos', { method: 'POST', body: dados }),
};

// RUIM: o mock exige lógica condicional dentro dele
const api = {
  buscar: (endpoint, opcoes) => fetch(endpoint, opcoes),
};
```

A abordagem SDK significa:
- Cada mock devolve um formato específico
- Sem lógica condicional na preparação do teste
- Fica mais fácil ver quais endpoints um teste exercita
- Segurança de tipos por endpoint
