# 🩺 API de Cadastro de Profissionais Voluntários

API desenvolvida em **Node.js com Express** para cadastro e listagem de **médicos e dentistas voluntários** interessados em participar de ações sociais de saúde.

Este projeto foi desenvolvido como parte de um **desafio de backend**, com o objetivo de praticar conceitos fundamentais de desenvolvimento de APIs REST.

---

# 🚀 Objetivo do Projeto

Criar uma API simples capaz de:

- Cadastrar profissionais voluntários
- Listar profissionais cadastrados
- Validar dados recebidos do cliente
- Trabalhar com requisições HTTP
- Entender o fluxo completo de uma API

Fluxo da aplicação:

Cliente → Requisição → Servidor → Processamento → Resposta

---

# 🛠️ Tecnologias Utilizadas

- Node.js
- Express
- JavaScript
- Postman (para testes da API)

---

# ⚙️ Como Executar o Projeto

### 1️⃣ Clonar o repositório

```bash
git clone https://github.com/cauefb/desafio-backend.git
```

## 2️⃣ Entrar na pasta do projeto

```
cd desafio-backend
```

---

## 3️⃣ Instalar as dependências

```
npm install
```

---

## 4️⃣ Executar o servidor

node server.js

ou se estiver usando nodemon

npx nodemon server.js
5️⃣ Servidor rodando em
http://localhost:3000

### 📌 Rotas da API

## 🔎 Listar profissionais

GET /profissionais

Retorna todos os cadastrados.

## Exemplo de resposta

```
[
  {
    "nome": "João Silva",
    "email": "joao@email.com",
    "telefone": "11999999999",
    "mensagem": "Quero participar como voluntário"
  }
]

```

---

## ➕ Cadastrar profissional

### POST /profissionais

Cadastra um novo profissional voluntário.

### Body (JSON)

```
{
  "nome": "Maria Oliveira",
  "email": "maria@email.com",
  "telefone": "11988888888",
  "mensagem": "Tenho interesse em participar das ações"
}

```

---

## ✅ Validações Implementadas

A API valida os seguintes dados:

| Campo    | Regra                        |
| -------- | ---------------------------- |
| Nome     | mínimo de 3 caracteres       |
| Email    | deve ser válido              |
| Telefone | deve conter 10 ou 11 números |
| Mensagem | máximo de 500 caracteres     |

Caso algum dado esteja inválido, a API retorna erro.

Exemplo:

```
{
  "erro": "Nome deve ter no mínimo 3 caracteres"
}
```

## 🧠 Armazenamento de Dados

#### Os dados são armazenados em memória, utilizando um array no servidor.

Exemplo:

```
const profissionais = [];
```

Isso significa que os dados serão perdidos quando o servidor reiniciar.

### 🧪 Testando a API

Os testes podem ser realizados utilizando o Postman.

Passos:

Abrir o Postman

Criar uma requisição

Selecionar o método HTTP (GET ou POST)

Informar a URL

Enviar o JSON no body (para POST)

### 📚 Conceitos Praticados

Neste projeto foram aplicados os seguintes conceitos:

- Criação de API REST

- Rotas com Express

- Uso de middleware

- Manipulação de requisições HTTP

- Validação de dados

- Organização de código

- Testes de endpoints

### 👨‍💻 Autor

#### Cauê Ferreira

GitHub:
https://github.com/cauefb

---

### 💡 Projeto desenvolvido para fins educacionais e prática de desenvolvimento backend.
