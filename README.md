# API de Transferências

Esta API permite o registro, login, consulta de usuários e transferências de valores entre usuários, com regras básicas de negócio. O objetivo é servir de base para estudos de testes e automação de APIs.

## Tecnologias
- Node.js
- Express
- Swagger (documentação)

## Instalação

1. Clone o repositório:
   ```sh
   git clone <url-do-repo>
   ```
2. Instale as dependências:
   ```sh
   npm install express swagger-ui-express
   ```

## Como rodar

- Para rodar a API:
  ```sh
  node server.js
  ```
- Acesse a documentação Swagger em: [http://localhost:3000/api-docs](http://localhost:3000/api-docs)

## Endpoints

- `POST /register` — Registra novo usuário. Não permite usuários duplicados.
- `POST /login` — Login de usuário. Usuário e senha obrigatórios.
- `GET /users` — Lista todos os usuários.
- `POST /transfer` — Realiza transferência. Só permite valores acima de R$ 5.000,00 para favorecidos.
- `GET /transfers` — Lista todas as transferências.

Consulte detalhes de payloads e respostas na documentação Swagger.

## Observações
- O banco de dados é em memória (os dados são perdidos ao reiniciar o servidor).
- O arquivo `app.js` exporta o app Express sem o método `listen()`, facilitando testes automatizados.
- O arquivo `server.js` inicia o servidor.

## Testes
Para testar com Supertest, importe o `app.js` no seu arquivo de teste.

---

API criada para fins didáticos.
