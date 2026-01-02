# API Bancária Assíncrona com FastAPI

Este projeto consiste no desenvolvimento de uma API RESTful assíncrona para gerenciar operações bancárias de depósitos e saques em contas correntes. A aplicação utiliza **FastAPI**, suporte a operações assíncronas, autenticação JWT e boas práticas de design de APIs.

---

## Índice

- [Objetivos](#objetivos)
- [Funcionalidades](#funcionalidades)
- [Requisitos Técnicos](#requisitos-técnicos)
- [Modelagem de Dados](#modelagem-de-dados)
- [Endpoints](#endpoints)
- [Validação de Operações](#validação-de-operações)
- [Autenticação JWT](#autenticação-jwt)
- [Documentação e Testes](#documentação-e-testes)
- [Como Executar](#como-executar)

---

## Objetivos

O objetivo do projeto é criar uma API moderna e eficiente que permita:

- Registrar transações bancárias (depósitos e saques);
- Consultar extrato de contas correntes;
- Garantir acesso seguro aos endpoints através de autenticação JWT.

---

## Funcionalidades

1. **Cadastro de Transações**  
   - Registrar depósitos e saques em contas correntes;
   - Associar cada transação a uma conta específica;

2. **Exibição de Extrato**  
   - Listar todas as transações de uma conta, incluindo tipo, valor e data;

3. **Autenticação com JWT**  
   - Proteger endpoints que exigem login;
   - Garantir que apenas usuários autenticados possam realizar transações ou consultar extratos.

---

## Requisitos Técnicos

- **Framework:** FastAPI com suporte a operações assíncronas (`async/await`);
- **Banco de Dados:** SQLite (para estudo) ou outro banco relacional;
- **Segurança:** JWT para autenticação de usuários;
- **Validação de dados:** Garantir que depósitos e saques sejam valores positivos e que o saldo permita saques;
- **Documentação:** API documentada automaticamente via OpenAPI (Swagger UI).

---

## Modelagem de Dados

### Conta Corrente (`Account`)

| Campo         | Tipo     | Descrição                        |
|---------------|---------|----------------------------------|
| id            | int     | Identificador único da conta     |
| owner_name    | str     | Nome do titular da conta         |
| balance       | float   | Saldo atual da conta             |
| created_at    | datetime| Data de criação da conta         |

### Transação (`Transaction`)

| Campo         | Tipo     | Descrição                             |
|---------------|---------|---------------------------------------|
| id            | int     | Identificador único da transação      |
| account_id    | int     | ID da conta associada                 |
| type          | str     | Tipo da transação (`deposit` ou `withdraw`) |
| amount        | float   | Valor da transação                     |
| created_at    | datetime| Data e hora da transação               |

---

## Endpoints

### 1. Criar Transação

```
POST /transactions/
```

- **Descrição:** Registra um depósito ou saque em uma conta.
- **Body:**
```json
{
  "account_id": 1,
  "type": "deposit",
  "amount": 100.0
}
```
- **Resposta:**
```json
{
  "id": 1,
  "account_id": 1,
  "type": "deposit",
  "amount": 100.0,
  "created_at": "2026-01-02T12:00:00"
}
```

---

### 2. Consultar Extrato

```
GET /accounts/{account_id}/transactions/
```

- **Descrição:** Retorna todas as transações de uma conta.
- **Parâmetros:**
  - `account_id` (path) — ID da conta
- **Resposta:**
```json
[
  {
    "id": 1,
    "type": "deposit",
    "amount": 100.0,
    "created_at": "2026-01-02T12:00:00"
  },
  {
    "id": 2,
    "type": "withdraw",
    "amount": 50.0,
    "created_at": "2026-01-02T13:00:00"
  }
]
```

---

### 3. Autenticação

```
POST /auth/login
```

- **Descrição:** Gera um token JWT para um usuário autenticado.
- **Body:**
```json
{
  "username": "user1",
  "password": "password123"
}
```
- **Resposta:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

> Todos os endpoints de transações devem exigir `Authorization: Bearer <token>`.

---

## Validação de Operações

- Depósitos e saques devem ser **valores positivos**;
- Saques só podem ser feitos se o saldo for suficiente;
- Transações inválidas retornam `HTTP 400` com mensagem de erro explicativa.

---

## Autenticação JWT

- Tokens JWT são gerados após login bem-sucedido;
- Cada requisição aos endpoints protegidos deve incluir o token no header `Authorization`;
- Permite validar o usuário e restringir acesso a transações de sua própria conta.

---

## Documentação e Testes

- A API expõe documentação interativa via Swagger UI em:

```
http://localhost:8000/docs
```

- Também suporta Redoc em:

```
http://localhost:8000/redoc
```

- Recomenda-se testar todos os endpoints usando **Postman** ou **HTTPie** para simular operações reais.

---

## Como Executar

1. Clonar o projeto:

```bash
git clone <url-do-repositorio>
cd api_assync
```

2. Criar ambiente com Poetry:

```bash
poetry install
poetry shell
```

3. Garantir que o `.env` está na raiz do projeto:

```env
ENVIRONMENT=local
DATABASE_URL=sqlite:///./bank.db
```

4. Rodar o servidor:

```bash
poetry run uvicorn src.main:app --reload
```

- O servidor estará disponível em `http://127.0.0.1:8000`.

