# 05. Endpoints da API REST

A API do **Racha+** segue as convenções RESTful, comunicando-se exclusivamente via payload JSON e códigos de status HTTP padrão.

## 1. Padrões de Comunicação e Autenticação
- **Content-Type:** `application/json`
- **Cabeçalho de Autorização:** `Authorization: Bearer <TOKEN_JWT_OU_SESSION>`
- **Tratamento de Erros:** Erros retornam objeto com `error: string` e, em falhas de validação, detalhes gerados pelo Zod.

---

## 2. Módulo de Verificação (`/health`)

### `GET /health`
Verifica se o backend e a conexão com o banco de dados estão operacionais.
- **Resposta Sucesso (200 OK):**
```json
{
  "status": "ok",
  "timestamp": "2026-09-30T18:00:00.000Z",
  "uptime": 12450.2
}
```

---

## 3. Módulo de Usuários (`/users`)

| Método | Rota | Descrição | Autenticado |
| :---: | :--- | :--- | :---: |
| `POST` | `/users/register` | Cria uma nova conta de usuário no sistema. | Não |
| `POST` | `/users/login` | Autentica o usuário e inicia a sessão. | Não |
| `GET` | `/users/me` | Obtém o perfil e as informações do usuário logado. | Sim |
| `PUT` | `/users/me` | Atualiza dados cadastrais, telefone ou chave PIX. | Sim |
| `GET` | `/users/:id` | Retorna informações públicas de um integrante do grupo. | Sim |

#### Exemplo: `PUT /users/me`
**Payload de Requisição:**
```json
{
  "name": "Josué Pereira",
  "pixKey": "josue.pereira@email.com",
  "avatarUrl": "https://assets.rachamais.com.br/avatars/josue.png"
}
```
**Resposta (200 OK):**
```json
{
  "id": "usr_99812",
  "name": "Josué Pereira",
  "email": "josue.pereira@email.com",
  "pixKey": "josue.pereira@email.com",
  "updatedAt": "2026-09-30T18:25:00.000Z"
}
```

---

## 4. Módulo de Grupos (`/group`)

| Método | Rota | Descrição |
| :---: | :--- | :--- |
| `POST` | `/group` | Cria um novo grupo coletivo de rateio. |
| `GET` | `/group` | Lista todos os grupos dos quais o usuário autenticado participa. |
| `GET` | `/group/:id` | Retorna os detalhes de um grupo, integrantes e tarefas. |
| `PUT` | `/group/:id` | Atualiza nome, descrição ou categoria do grupo. |
| `POST` | `/group/:id/members` | Adiciona um novo participante ao grupo por email ou ID. |
| `DELETE` | `/group/:id/members/:userId` | Remove um participante do grupo (requer permissão de Admin). |
| `GET` | `/group/:id/balances` | Retorna o balanço consolidado de quem deve quanto a quem no grupo. |

#### Exemplo: `POST /group`
**Payload de Requisição:**
```json
{
  "name": "Racha Semanal Unifor",
  "description": "Futebol society toda terça-feira às 20h",
  "category": "Esportes"
}
```
**Resposta (201 Created):**
```json
{
  "id": "grp_55102",
  "name": "Racha Semanal Unifor",
  "description": "Futebol society toda terça-feira às 20h",
  "ownerId": "usr_99812",
  "createdAt": "2026-09-30T18:30:00.000Z"
}
```

---

## 5. Módulo de Tarefas e Despesas (`/items`)

| Método | Rota | Descrição |
| :---: | :--- | :--- |
| `POST` | `/items` | Cria uma nova tarefa/despesa e gera as parcelas de rateio. |
| `GET` | `/items/group/:groupId` | Lista todas as despesas vinculadas a um grupo específico. |
| `GET` | `/items/:id` | Retorna o detalhe da despesa e o status de cada integrante. |
| `PUT` | `/items/:id` | Atualiza os dados de uma despesa. |
| `DELETE` | `/items/:id` | Exclui uma despesa não liquidada. |
| `POST` | `/items/:id/pay` | Registra a quitação da cota do participante logado. |
| `PATCH` | `/items/:id/splits/:splitId/confirm` | O credor confirma o recebimento do pagamento. |

#### Exemplo: `POST /items`
**Payload de Requisição:**
```json
{
  "groupId": "grp_55102",
  "title": "Aluguel da Quadra e Bola",
  "totalAmount": 180.00,
  "dueDate": "2026-10-02T23:59:59Z",
  "splitType": "EQUAL",
  "participantIds": ["usr_99812", "usr_11029", "usr_33491"]
}
```
**Resposta (201 Created):**
```json
{
  "id": "itm_7741",
  "title": "Aluguel da Quadra e Bola",
  "totalAmount": 180.00,
  "status": "PENDING",
  "splits": [
    { "userId": "usr_99812", "shareAmount": 60.00, "status": "PAID" },
    { "userId": "usr_11029", "shareAmount": 60.00, "status": "UNPAID" },
    { "userId": "usr_33491", "shareAmount": 60.00, "status": "UNPAID" }
  ]
}
```
