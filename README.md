# go-messenger

Backend de um aplicativo de mensagens, escrito em **Go**, desenvolvido na disciplina de Engenharia de Software e Sistemas do CIn-UFPE. O projeto foi feito em equipe, com desenvolvimento orientado a comportamento (BDD): cada funcionalidade começa como uma especificação em Gherkin (`features/`) e é validada por testes de integração.

Este é um fork do repositório da equipe ([Mlcarvalho1/go-messenger](https://github.com/Mlcarvalho1/go-messenger)).

## Minha contribuição

Fui responsável pela funcionalidade de **cadastro de usuário**:

- **Cenários BDD** em `features/cadastro.feature`: cadastro com sucesso, com e sem foto de perfil, e falhas como e-mail inválido, e-mail já cadastrado, senha fraca, senhas diferentes e campos obrigatórios em branco.
- **Implementação** do cadastro com Firebase Authentication: rota `POST /auth/sign-up`, controller, serviço e modelo de usuário.
- **Testes de integração** do cadastro em `tests/integration/signup_test.go`.

## Tecnologias

- [Go](https://go.dev/) 1.22
- [Fiber](https://gofiber.io/) (framework web, organizado em MVC)
- [GORM](https://gorm.io/) com PostgreSQL
- [Firebase Authentication](https://firebase.google.com/docs/auth) (cadastro, login e proteção de rotas)
- Gherkin (BDD) e testes de integração com [testify](https://github.com/stretchr/testify)

## Rotas

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/auth` | Login com e-mail e senha; retorna o token do Firebase |
| `POST` | `/auth/sign-up` | Cadastro de usuário |

As rotas de usuário ficam atrás de um middleware que valida o token do Firebase.

## Especificações (BDD)

A pasta `features/` descreve o comportamento esperado do sistema: cadastro, login, recuperação de senha, listagem de contatos e de chats, pesquisa de chats, envio e recebimento de mensagens e mensagens em grupo. Nem todas as especificações estão implementadas neste repositório.

## Estrutura

```
controllers/   # recebem as requisições
services/      # regras de negócio (usuário e autenticação)
models/        # modelos de dados
routes/        # definição das rotas
middlewares/   # autenticação com Firebase
database/      # conexão com o banco e configuração do Firebase
features/      # especificações BDD (Gherkin)
tests/         # testes de integração
```

## Como rodar

Pré-requisitos: Go 1.22+, um banco PostgreSQL e um projeto Firebase com Authentication habilitado.

1. Clone o repositório e instale as dependências:

   ```bash
   git clone https://github.com/Azvedo/go-messenger.git
   cd go-messenger
   go mod tidy
   ```

2. Crie um arquivo `.env` na raiz com as variáveis:

   ```env
   DB_HOST=
   DB_USER=
   DB_PASSWORD=
   DB_NAME=
   DB_PORT=
   SERVICE_ACCOUNT_JSON=   # caminho do JSON da conta de serviço do Firebase
   FIREBASE_API_KEY=
   ```

3. Inicie o servidor (porta 3000):

   ```bash
   go run .
   ```

## Testes

Os testes de integração usam o mesmo `.env` (banco e Firebase):

```bash
make test-integration
```
