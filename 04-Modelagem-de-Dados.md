# 04. Modelagem de Dados

## 1. Diagrama Entidade-Relacionamento (ERD)

O esquema relacional do **Racha+** organiza os usuários, suas participações em grupos, as despesas coletivas (tarefas/itens), suas respectivas divisões e os pagamentos associados.

```mermaid
erDiagram
    USER ||--o{ GROUP_MEMBER : "participa como"
    GROUP ||--|{ GROUP_MEMBER : "possui"
    USER ||--o{ GROUP : "administra"
    GROUP ||--o{ ITEM : "contém"
    USER ||--o{ ITEM : "criou / pagou"
    ITEM ||--|{ ITEM_SPLIT : "é dividido em"
    USER ||--o{ ITEM_SPLIT : "deve pagar"
    ITEM_SPLIT ||--o{ PAYMENT_TRANSACTION : "liquidado por"

    USER {
        string id PK
        string name
        string email UK
        string passwordHash
        string pixKey
        string avatarUrl
        datetime createdAt
        datetime updatedAt
    }

    GROUP {
        string id PK
        string name
        string description
        string ownerId FK
        string category
        datetime createdAt
        datetime updatedAt
    }

    GROUP_MEMBER {
        string id PK
        string groupId FK
        string userId FK
        string role
        datetime joinedAt
    }

    ITEM {
        string id PK
        string groupId FK
        string createdById FK
        string title
        string description
        decimal totalAmount
        string status
        datetime dueDate
        datetime createdAt
    }

    ITEM_SPLIT {
        string id PK
        string itemId FK
        string userId FK
        decimal shareAmount
        string status
        datetime paidAt
    }

    PAYMENT_TRANSACTION {
        string id PK
        string itemSplitId FK
        decimal amountPaid
        string paymentMethod
        string receiptUrl
        string status
        datetime confirmedAt
    }
```

---

## 2. Dicionário de Dados

### Tabela `User`
Armazena as informações cadastrais e credenciais dos usuários da plataforma.
- `id` (String / UUID, PK): Identificador único do usuário.
- `name` (String, Not Null): Nome de exibição.
- `email` (String, Unique, Not Null): Endereço de email para login e notificações.
- `passwordHash` (String, Not Null): Hash criptográfico da senha.
- `pixKey` (String, Nullable): Chave PIX cadastrada para recebimento de reembolsos.
- `avatarUrl` (String, Nullable): URL para imagem de perfil.

### Tabela `Group`
Representa uma atividade coletiva ou conjunto de participantes (ex: "Futebol de Terça", "Apartamento 402").
- `id` (String / UUID, PK): Identificador único do grupo.
- `name` (String, Not Null): Nome descritivo do grupo.
- `description` (String, Nullable): Finalidade ou regras gerais do grupo.
- `ownerId` (String, FK -> User.id): Usuário administrador criador do grupo.
- `category` (String, Default: "Geral"): Categoria da atividade.

### Tabela `GroupMember`
Tabela associativa entre Usuários e Grupos.
- `id` (String / UUID, PK): Identificador da associação.
- `groupId` (String, FK -> Group.id): Grupo vinculado.
- `userId` (String, FK -> User.id): Usuário participante.
- `role` (String, Default: "MEMBER"): Papel do usuário (`ADMIN`, `MEMBER`).
- `joinedAt` (DateTime): Data de ingresso no grupo.

### Tabela `Item` (Tarefa / Despesa)
Representa uma obrigação financeira gerada dentro de um grupo.
- `id` (String / UUID, PK): Identificador único do item.
- `groupId` (String, FK -> Group.id): Grupo ao qual a despesa pertence.
- `createdById` (String, FK -> User.id): Usuário que custeou a despesa inicialmente.
- `title` (String, Not Null): Título da despesa (ex: "Aluguel da Quadra").
- `totalAmount` (Decimal(10,2), Not Null): Valor monetário total.
- `status` (Enum: `PENDING`, `PARTIALLY_PAID`, `COMPLETED`, `CANCELED`).
- `dueDate` (DateTime, Nullable): Prazo limite para quitação.

### Tabela `ItemSplit`
Representa a parcela que cabe a cada participante em uma despesa.
- `id` (String / UUID, PK): Identificador único do rateio.
- `itemId` (String, FK -> Item.id): Despesa relacionada.
- `userId` (String, FK -> User.id): Participante pagador da cota.
- `shareAmount` (Decimal(10,2), Not Null): Valor individual devido.
- `status` (Enum: `UNPAID`, `PENDING_CONFIRMATION`, `PAID`).
- `paidAt` (DateTime, Nullable): Data da baixa do pagamento.

---

## 3. Código de Referência: `schema.prisma`

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

enum Role {
  ADMIN
  MEMBER
}

enum ItemStatus {
  PENDING
  PARTIALLY_PAID
  COMPLETED
  CANCELED
}

enum SplitStatus {
  UNPAID
  PENDING_CONFIRMATION
  PAID
}

model User {
  id           String        @id @default(uuid())
  name         String
  email        String        @unique
  passwordHash String
  pixKey       String?
  avatarUrl    String?
  createdAt    DateTime      @default(now())
  updatedAt    DateTime      @updatedAt

  memberships  GroupMember[]
  ownedGroups  Group[]       @relation("GroupOwner")
  createdItems Item[]        @relation("ItemCreator")
  itemSplits   ItemSplit[]
}

model Group {
  id          String        @id @default(uuid())
  name        String
  description String?
  category    String        @default("Geral")
  ownerId     String
  owner       User          @relation("GroupOwner", fields: [ownerId], references: [id])
  createdAt   DateTime      @default(now())
  updatedAt   DateTime      @updatedAt

  members     GroupMember[]
  items       Item[]
}

model GroupMember {
  id       String   @id @default(uuid())
  groupId  String
  group    Group    @relation(fields: [groupId], references: [id], onDelete: Cascade)
  userId   String
  user     User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  role     Role     @default(MEMBER)
  joinedAt DateTime @default(now())

  @@unique([groupId, userId])
}

model Item {
  id          String      @id @default(uuid())
  groupId     String
  group       Group       @relation(fields: [groupId], references: [id], onDelete: Cascade)
  createdById String
  createdBy   User        @relation("ItemCreator", fields: [createdById], references: [id])
  title       String
  description String?
  totalAmount Decimal     @db.Decimal(10, 2)
  status      ItemStatus  @default(PENDING)
  dueDate     DateTime?
  createdAt   DateTime    @default(now())
  updatedAt   DateTime    @updatedAt

  splits      ItemSplit[]
}

model ItemSplit {
  id          String      @id @default(uuid())
  itemId      String
  item        Item        @relation(fields: [itemId], references: [id], onDelete: Cascade)
  userId      String
  user        User        @relation(fields: [userId], references: [id])
  shareAmount Decimal     @db.Decimal(10, 2)
  status      SplitStatus @default(UNPAID)
  paidAt      DateTime?

  @@unique([itemId, userId])
}
```
