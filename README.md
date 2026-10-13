# Support Tickets

API de gerenciamento de tickets de suporte (abertura, listagem, atualização, fechamento e remoção), construída em **Node.js puro** — sem framework HTTP (Express, Fastify etc.) e sem banco de dados externo.

## Conceito de domínio

Um **ticket** representa uma solicitação de suporte técnico, com os campos:

| Campo | Descrição |
| --- | --- |
| `id` | UUID gerado automaticamente na criação |
| `equipament` | Equipamento relacionado ao problema |
| `description` | Descrição do problema |
| `user_name` | Nome de quem abriu o ticket |
| `status` | `open` (aberto) ou `closed` (fechado) |
| `solution` | Preenchido ao fechar o ticket, descrevendo a solução aplicada |
| `create_at` / `update_at` | Datas de criação e última atualização |

## Endpoints

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/tickets` | Cria um ticket (`equipament`, `description`, `user_name` no corpo), com status inicial `open` |
| `GET` | `/tickets` | Lista tickets, com filtro opcional por `status` (query string, ex.: `/tickets?status=open`) |
| `PUT` | `/tickets/:id` | Atualiza `equipament`/`description` de um ticket |
| `PATCH` | `/tickets/:id/close` | Fecha um ticket, definindo `status: "closed"` e a `solution` informada no corpo |
| `DELETE` | `/tickets/:id` | Remove um ticket |

Todas as respostas são em JSON.

## Arquitetura

- **Node.js** com módulo nativo `http`, sem nenhum framework web — o roteamento e o parsing do corpo da requisição são implementados à mão.
- **Roteamento próprio** (`src/routes`, `src/middlewares/routeHandler.js`): cada rota tem `method`, `path` e `controller`; `parseRoutePath.js` converte `path` com parâmetros (ex.: `/tickets/:id`) em uma `RegExp` com grupos nomeados, usada para casar a URL recebida e extrair `params`/`query`.
- **Parsing de JSON manual** (`src/middlewares/jsonHandler.js`): lê o corpo da requisição em chunks e popula `request.body`.
- **"Banco de dados" em arquivo** (`src/database/database.js`): uma classe `Database` com operações `insert`/`select`/`update`/`delete`, que mantém os dados em memória e persiste tudo em `src/database/db.json` a cada escrita — não é um banco de dados real, serve como armazenamento simples em arquivo.
- Controllers em `src/controllers/tickets/*.js`, um arquivo por ação (create, index, update, updateStatus, remove), cada um recebendo `{ request, response, database }`.

## Como rodar localmente

### Pré-requisitos

- Node.js 18+ (usa `node --watch`)

### 1. Instalar dependências

```bash
npm install
```

> O projeto não tem dependências externas; este passo apenas prepara o `node_modules` (vazio) e o lockfile.

### 2. Rodar a API em desenvolvimento

```bash
npm run dev
```

API disponível em `http://localhost:3333` (porta fixa em `src/server.js`).

Os dados ficam persistidos em `src/database/db.json` — o arquivo já vem com alguns tickets de exemplo.

## Stack

Node.js (módulo `http` nativo), JavaScript (ES Modules), armazenamento em arquivo JSON.
