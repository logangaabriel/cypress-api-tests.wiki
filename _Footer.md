## 1. Listagem de Usuários

### Descrição

Este teste verifica se a API retorna uma lista de usuários com o status 200.

### Implementação

```javascript
it('should return a list of users', () => {
  cy.request({
    method: 'GET',
    url: 'https://serverest.dev/usuarios'
  }).then((response) => {
    expect(response.status).to.eq(200)
  })
});
```

### Expectativa

- O teste deve garantir que a resposta da requisição GET para o endpoint `/usuarios` retorne um status HTTP 200.
