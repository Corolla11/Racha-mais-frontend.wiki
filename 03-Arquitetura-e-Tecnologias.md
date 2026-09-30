# 03. Arquitetura e Tecnologias

## 1. Visão Arquitetural

O **Racha+** adota uma arquitetura em camadas orientada a serviços desacoplados, seguindo os princípios de APIs RESTful e aplicações web modernas de página única (*Single Page Applications* com SSR/SSG).

```mermaid
graph TD
    subgraph Cliente [Frontend Web & Mobile]
        UI[Interface React / Next.js]
        TW[Tailwind CSS Components]
        State[Gerenciamento de Estado & Hooks]
    end

    subgraph Servidor [Backend REST API - Node.js]
        Server[Servidor Express + TypeScript]
        Auth[Better Auth Engine]
        ZodValidator[Validador Zod Schemas]
        Controllers[Controllers & Rotas REST]
        Services[Lógica de Negócio & Rateios]
    end

    subgraph Dados [Camada de Persistência]
        Prisma[Prisma ORM Client]
        Database[(Banco de Dados PostgreSQL)]
    end

    UI -->|HTTPS / JSON| Controllers
    Controllers --> ZodValidator
    Controllers --> Auth
    Controllers --> Services
    Services --> Prisma
    Prisma --> Database
```

---

## 2. Stack Tecnológica

### 🖥️ Frontend
- **Framework:** Next.js (React 18+) com TypeScript.
- **Estilização:** Tailwind CSS para design responsivo e componentes utilitários consistentes.
- **Ícones e Assets:** Lucide React Icons.
- **Consumo de API:** Fetch nativo e bibliotecas de mutations tipadas.

### ⚙️ Backend
- **Ambiente:** Node.js (v20+ LTS).
- **Linguagem:** TypeScript estrito para garantia de tipos em tempo de compilação.
- **Servidor Web:** Express.js, provendo roteamento modular, middlewares de CORS, compressão e tratamento global de exceções.
- **Autenticação:** Better Auth, gerenciando sessões de usuário, hashing seguro e tokens de autorização.
- **Validação:** Zod, garantindo que todo payload de entrada atenda aos contratos de schema.

### 🗄️ Banco de Dados & ORM
- **ORM:** Prisma ORM, proporcionando migrações automatizadas (*Prisma Migrate*), modelagem declarativa e consultas tipadas.
- **Banco de Dados:** PostgreSQL (Ambientes de Produção/Staging) e SQLite (Ambiente local de testes/desenvolvimento rápido).

---

## 3. Estrutura de Diretórios do Projeto

```
racha-mais/
├── backend/
│   ├── prisma/
│   │   └── schema.prisma        # Modelo declarativo do banco de dados
│   ├── src/
│   │   ├── controllers/         # Manipuladores de requisições HTTP
│   │   ├── services/            # Regras de negócio e algoritmos de rateio
│   │   ├── routes/              # Definições de rotas (/users, /group, /items)
│   │   ├── middlewares/         # Autenticação, validação Zod e tratamento de erros
│   │   ├── lib/
│   │   │   ├── auth.ts          # Configuração do Better Auth
│   │   │   └── prisma.ts        # Singleton do cliente Prisma
│   │   ├── schemas/             # Schemas Zod de validação
│   │   ├── app.ts               # Configuração do Express
│   │   └── server.ts            # Inicialização e escuta da porta
│   ├── package.json
│   └── tsconfig.json
│
└── frontend/
    ├── src/
    │   ├── app/                 # App Router do Next.js (páginas e rotas)
    │   │   ├── (auth)/          # Telas de login, cadastro e recuperação
    │   │   ├── groups/          # Telas de grupos e detalhes
    │   │   ├── tasks/           # Telas de criação e edição de tarefas
    │   │   └── profile/         # Tela de perfil do usuário
    │   ├── components/          # Componentes visuais reutilizáveis
    │   ├── lib/                 # Utilitários e cliente de API
    │   └── styles/              # Configurações globais de CSS
    ├── package.json
    └── tailwind.config.js
```
