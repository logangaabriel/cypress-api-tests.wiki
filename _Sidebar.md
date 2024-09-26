## 2. Criação de um Novo Usuário

### Descrição

Este teste verifica se é possível criar um novo usuário na API.

### Implementação

```javascript
it('should create a new user', () => {
  cy.request({
    method: 'POST',
    url: 'https://serverest.dev/usuarios',
    body: {
      nome: "User api",
      email: "userapi2@qa.com.br",
      password: "teste@123",
      administrador: "true"
    }
  }).then((response) => {
    expect(response.status).to.eq(201)
  })
});
```