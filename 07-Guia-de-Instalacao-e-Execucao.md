# 07. Guia de Instalação e Execução

Este guia orienta a configuração do ambiente de desenvolvimento local para o frontend e o backend do **Racha+**.

---

## 1. Pré-requisitos
- **Node.js:** Versão 20.x ou superior (LTS recomendada).
- **Gerenciador de Pacotes:** `npm`, `yarn` ou `pnpm`.
- **Git:** Instalado e configurado.
- **Docker & Docker Compose** *(Opcional, para instanciar o banco PostgreSQL com um comando)*.

---

## 2. Configuração do Backend

### 1. Clonar e Acessar o Diretório
```bash
git clone https://github.com/Corolla11/Racha-mais-frontend.git
cd Racha-mais-frontend/backend
```

### 2. Instalar Dependências
```bash
npm install
```

### 3. Configurar Variáveis de Ambiente
Crie um arquivo `.env` na raiz do diretório `backend/`:
```env
PORT=3001
NODE_ENV=development

# Conexão com o Banco de Dados (Exemplo PostgreSQL)
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/rachamais?schema=public"

# Chave secreta para autenticação (Better Auth)
BETTER_AUTH_SECRET="sua_chave_secreta_super_segura_deve_ter_pelo_menos_32_caracteres"
BETTER_AUTH_URL="http://localhost:3001"

# Origem permitida para o Frontend
CLIENT_ORIGIN="http://localhost:3000"
```

### 4. Executar Migrações do Prisma
```bash
npx prisma migrate dev --name init
npx prisma generate
```

### 5. Iniciar o Servidor em Modo de Desenvolvimento
```bash
npm run dev
```
O servidor estará rodando em `http://localhost:3001`. Teste com:
```bash
curl http://localhost:3001/health
```

---

## 3. Configuração do Frontend

### 1. Acessar o Diretório do Frontend
```bash
cd ../frontend
```

### 2. Instalar Dependências
```bash
npm install
```

### 3. Configurar Variáveis de Ambiente
Crie um arquivo `.env.local` na pasta `frontend/`:
```env
NEXT_PUBLIC_API_URL="http://localhost:3001"
```

### 4. Iniciar o Servidor de Desenvolvimento
```bash
npm run dev
```
Abra [http://localhost:3000](http://localhost:3000) no seu navegador para visualizar a aplicação.

---

## 4. Subindo o Banco de Dados com Docker Compose
Para subir rapidamente uma instância do PostgreSQL:
```yaml
# docker-compose.yml
version: '3.8'
services:
  postgres:
    image: postgres:16-alpine
    container_name: rachamais_postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: rachamais
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```
Inicie com:
```bash
docker-compose up -d
```
