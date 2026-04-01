
# Projeto GTech - Backend

## Descrição

Este projeto consiste em uma API RESTful desenvolvida em Node.js para gerenciamento de usuários, produtos e categorias. Ele utiliza o framework Express para criação das rotas, Sequelize como ORM para interação com banco de dados PostgreSQL e autenticação baseada em JSON Web Tokens (JWT).

A aplicação segue uma arquitetura organizada em camadas (controllers, services, models e routes), facilitando manutenção, escalabilidade e testes.

---

## Tecnologias Utilizadas

- Node.js
- Express
- Sequelize
- PostgreSQL
- JSON Web Token (JWT)
- Swagger (documentação da API)
- Bcrypt (criptografia de senhas)
- Dotenv (variáveis de ambiente)

---

## Instalação e Configuração

### 1. Pré-requisitos

- Node.js (versão 16+ recomendada)
- PostgreSQL instalado e em execução
- Gerenciador de pacotes npm ou yarn

---

### 2. Instalação

Clone o repositório ou extraia o arquivo `.zip`:

```bash
cd project-root
npm install
````

---

### 3. Configuração do ambiente

Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis:

```env
DB_HOST=localhost
DB_USER=seu_usuario
DB_PASS=sua_senha
DB_NAME=nome_do_banco
DB_PORT=5432

JWT_SECRET=sua_chave_secreta
PORT=3000
```

---

### 4. Banco de Dados

Certifique-se de que o banco de dados PostgreSQL está criado.

Execute as migrations (caso configuradas):

```bash
npx sequelize-cli db:migrate
```

---

## Execução

### Ambiente de desenvolvimento

```bash
npm run dev
```

### Produção

```bash
npm start
```

A API estará disponível em:

```
http://localhost:3000
```

---

## Uso da API

A API possui endpoints para:

* Autenticação de usuários
* Cadastro e gerenciamento de usuários
* Cadastro e gerenciamento de produtos
* Cadastro e gerenciamento de categorias

### Exemplo de fluxo:

1. Criar usuário
2. Fazer login (obter token JWT)
3. Usar token para acessar rotas protegidas

---

## Documentação da API

A documentação interativa está disponível via Swagger:

```
http://localhost:3000/api-docs
```

---

## Estrutura do Projeto

```
project-root/
│
├── src/
│   ├── config/          # Configurações (ex: banco de dados)
│   ├── controllers/     # Lógica de controle das requisições
│   ├── database/        # Inicialização do banco
│   ├── middleware/      # Middlewares (ex: autenticação)
│   ├── models/          # Modelos Sequelize
│   ├── routes/          # Definição das rotas
│   ├── services/        # Regras de negócio
│   ├── app.js           # Configuração do Express
│   └── server.js        # Inicialização do servidor
│
├── tests/               # Testes automatizados
├── .env                 # Variáveis de ambiente
├── package.json         # Dependências e scripts
└── package-lock.json
```

---

## Scripts Disponíveis

```bash
npm start      # Inicia o servidor
npm run dev    # Inicia em modo desenvolvimento (nodemon)
```

---

## Testes

Os testes estão localizados na pasta:

```
tests/
```

Para executar (caso configurado):

```bash
npm test
```

---

## Dependências Principais

* express
* sequelize
* pg
* jsonwebtoken
* bcryptjs
* swagger-ui-express
* dotenv

---

## Segurança

* Senhas criptografadas com bcrypt
* Autenticação via JWT
* Rotas protegidas por middleware de autenticação

---

## Contato / Suporte

Para dúvidas ou suporte, entre em contato com o responsável pelo projeto.

---

## Licença

Este projeto está sob a licença ISC.

```
```
