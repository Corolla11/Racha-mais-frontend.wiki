# 06. Fluxos e Regras de Negócio

## 1. Regras de Negócio Principais

### RN01: Divisão e Arredondamento Determinístico
Ao dividir uma despesa coletiva com valores fracionários (ex: R$ 100,00 entre 3 pessoas = R$ 33,333...), o sistema:
1. Trunca o valor base em duas casas decimais ($33,33$).
2. Soma os centavos residuais ($100,00 - 99,99 = 0,01$).
3. Atribui o centavo residual ao usuário criador/pagador da despesa para evitar divergência de balanço no fechamento contábil.

### RN02: Minimização e Simplificação de Dívidas
Em grupos recorrentes (como repúblicas), o sistema implementa um algoritmo de balanço líquido (*Debt Simplification*):
- Se o Usuário A deve R$ 30 para B, e B deve R$ 30 para C, o sistema simplifica a transação indicando que **A deve pagar R$ 30 diretamente a C**, extinguindo a necessidade de transações intermediárias.

### RN03: Ciclo de Vida da Despesa
- **`PENDING`:** Despesa criada; nenhum participante além do pagador liquidou sua cota.
- **`PARTIALLY_PAID`:** Ao menos um participante quitou, mas restam pendências.
- **`COMPLETED`:** 100% dos integrantes quitaram suas respectivas parcelas.
- **`CANCELED`:** A despesa foi revogada pelo criador ou administrador.

---

## 2. Diagramas de Sequência

### Fluxo 1: Criação e Rateio de Despesa Coletiva
```mermaid
sequenceDiagram
    autonumber
    actor Admin as Organizador
    participant App as Frontend (Next.js)
    participant API as Backend (Express)
    participant DB as Banco (Prisma)

    Admin->>App: Preenche dados da tarefa (Título, Valor Total, Membros)
    App->>API: POST /items (Payload com participantes)
    API->>API: Valida schema com Zod e calcula parcelas (RN01)
    API->>DB: Inicia transação atômica (Cria Item + ItemSplits)
    DB-->>API: Confirma persistência
    API-->>App: Retorna 201 Created com dados da divisão
    App-->>Admin: Exibe card da tarefa e opções de PIX para cobrança
```

### Fluxo 2: Quitação e Baixa via PIX
```mermaid
sequenceDiagram
    autonumber
    actor Member as Participante Devedor
    actor Creditor as Participante Credor
    participant App as Frontend Racha+
    participant API as Backend REST
    participant DB as Banco de Dados

    Member->>App: Acessa a tarefa e clica em "Pagar com PIX"
    App->>App: Renderiza QR Code e Chave Copia-e-Cola do Credor
    Member->>Member: Realiza pagamento no app bancário
    Member->>App: Clica em "Informar Pagamento Efetuado"
    App->>API: POST /items/:id/pay
    API->>DB: Atualiza ItemSplit para PENDING_CONFIRMATION
    API-->>App: Notifica sucesso do registro
    API-)Creditor: Notificação: "Participante informou pagamento"
    Creditor->>App: Confere extrato bancário e clica em "Confirmar"
    App->>API: PATCH /items/:id/splits/:splitId/confirm
    API->>DB: Atualiza ItemSplit para PAID e recalcula status do Item
    DB-->>API: Saldo do grupo liquidado
    API-->>App: Atualiza tela de balanço em tempo real
```
