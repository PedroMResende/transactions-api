# Transactions API

API REST de transações financeiras desenvolvida com **Node.js, Express e PostgreSQL**. Permite criar contas, consultar saldos e movimentações, realizar depósitos e saques e transferir valores entre contas. O projeto usa **JWT**, validação com **Zod**, testes com **Jest e Supertest** e documentação interativa com **Swagger/OpenAPI**.

## Como uma transferência é processada

Débito, crédito e registro da movimentação são executados na **mesma transação SQL**. A API usa um único cliente do PostgreSQL durante a operação:

1. Abre a transação com `BEGIN`.
2. Debita a conta de origem com um `UPDATE` condicionado a saldo suficiente. O banco verifica o saldo no próprio comando de débito.
3. Credita a conta de destino e registra a movimentação.
4. Confirma as alterações com `COMMIT`. Se a conta de destino não existir ou se uma etapa posterior ao débito falhar, executa `ROLLBACK` para desfazer as alterações pendentes.

Veja o fluxo no [controller de transações](controllers/transactionsController.js) e os cenários de teste na [suíte de movimentações](tests/transactionsController.test.js). O [esquema do banco](database/schema.sql) define os relacionamentos entre usuários, contas e movimentações e usa `NUMERIC(12,2)` para saldos e valores.

## Recursos da API

| Recurso | Métodos e rotas | O que faz |
| --- | --- | --- |
| Autenticação | `POST /auth/login`, `POST /auth/refresh` | Emite e renova tokens JWT. |
| Usuários | `POST /users`, `GET /users`, `GET /users/:id`, `PUT /users/:id`, `DELETE /users/:id` | Cadastra e gerencia usuários. As operações protegidas aplicam regras de acesso por perfil. |
| Contas | `POST /accounts`, `GET /accounts`, `GET /accounts/:id` | Cria e consulta contas. |
| Movimentações | `GET /transactions`, `POST /transactions/deposit`, `POST /transactions/withdraw`, `POST /transactions/transfer` | Consulta o histórico e registra depósitos, saques e transferências. |

As rotas protegidas recebem o cabeçalho `Authorization: Bearer <token>`. As senhas são armazenadas como hashes gerados com bcrypt. O contrato da API está em [swagger.yaml](swagger.yaml).

## Executar localmente

**Pré-requisitos:** Node.js 20, npm e Docker Compose.

```bash
git clone https://github.com/PedroMResende/transactions-api.git
cd transactions-api
npm ci
docker compose up -d postgres
```

Quando o comando abaixo indicar que o PostgreSQL aceita conexões, aplique o esquema uma vez no banco local recém-criado.

```bash
docker compose exec -T postgres pg_isready -h 127.0.0.1 -U postgres -d transactions
docker compose exec -T postgres psql -U postgres -d transactions -v ON_ERROR_STOP=1 < database/schema.sql
```

Crie um arquivo `.env` na raiz com as configurações abaixo. A senha em `DB_PASSWORD` corresponde ao banco local do Compose. Defina um valor próprio para `JWT_SECRET` e mantenha o arquivo fora do controle de versão.

```dotenv
PORT=3000
DB_HOST=127.0.0.1
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=transactions
JWT_SECRET=substitua_por_um_segredo_local
JWT_EXPIRES=1h
```

```bash
npm start
```

Abra o [Swagger UI](http://localhost:3000/api-docs/) para explorar a API. Você também pode iniciar a aplicação em modo de desenvolvimento com `npm run dev`. Se `DATABASE_URL` estiver definida, ela tem prioridade sobre as variáveis individuais de conexão.

### Exemplo de transferência

Cadastre um usuário, faça login para obter o token, crie duas contas e deposite saldo na conta de origem. Substitua o token e os IDs do exemplo pelos valores obtidos no seu ambiente.

```bash
curl -X POST http://localhost:3000/transactions/transfer \
  -H 'Authorization: Bearer SEU_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{"account_id":1,"related_account_id":2,"amount":50}'
```

Se a operação for concluída, a API responde com **HTTP 201** e os saldos atualizados das duas contas.

## Testes

As suítes de integração cobrem usuários, autenticação, contas e movimentações. Entre os cenários estão valores inválidos, saldo insuficiente e tentativas de movimentar uma conta sem permissão. A API é exercitada por requisições HTTP com Supertest e usa PostgreSQL durante os testes.

Com o serviço `postgres` rodando e o `.env` local configurado, crie um banco dedicado para a suíte. Execute a criação e a inicialização do esquema somente na primeira vez.

```bash
docker compose exec -T postgres createdb -U postgres transactions_test
docker compose exec -T postgres psql -U postgres -d transactions_test -v ON_ERROR_STOP=1 < database/schema.sql
DB_NAME=transactions_test npm test
```

Se houver uma `DATABASE_URL` configurada no ambiente, aponte-a para o banco dedicado antes de executar a suíte.

## Estrutura e fluxo de desenvolvimento

- [Rotas](routes) e [controllers](controllers) separam a definição dos endpoints da lógica de cada operação.
- [Middlewares](middlewares) e [validadores](validators) tratam autenticação, autorização e validação de dados.
- [Banco de dados](database) contém a configuração do pool de conexões e o esquema SQL.
- [Testes](tests) e [OpenAPI](swagger.yaml) documentam como a API se comporta.

O desenvolvimento foi versionado com Git, usando branches de funcionalidade e [pull requests](https://github.com/PedroMResende/transactions-api/pulls?q=is%3Apr+is%3Aclosed) para integrar mudanças.

**Autor:** [Pedro Medeiros Resende](https://github.com/PedroMResende) · [LinkedIn](https://www.linkedin.com/in/pedro-mathdev/)
