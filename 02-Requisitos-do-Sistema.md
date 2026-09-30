# 02. Requisitos do Sistema

Esta seção estabelece formalmente os requisitos funcionais e não-funcionais do **Racha+**, definidos a partir do documento de requisitos do projeto.

---

## 1. Requisitos Funcionais (RF)

| ID | Módulo / Funcionalidade | Descrição Detalhada | Prioridade |
| :---: | :--- | :--- | :---: |
| **RF01** | **Cadastro de Usuários** | O sistema deve permitir que novos usuários se cadastrem informando nome completo, email válido, senha e telefone/WhatsApp opcional. | **Alta** |
| **RF02** | **Autenticação e Sessão** | O sistema deve permitir login seguro com email e senha, mantendo a sessão autenticada com Better Auth e suporte a tokens seguros. | **Alta** |
| **RF03** | **Recuperação de Senha** | O sistema deve fornecer fluxo de "Esqueci minha senha" com envio de token de verificação e tela para redefinição de credenciais. | **Alta** |
| **RF04** | **Verificação de Email** | O sistema deve suportar validação de endereço de email para ativação da conta e prevenção de contas falsas. | **Média** |
| **RF05** | **Perfil do Usuário** | O usuário deve poder visualizar e editar seus dados de perfil, avatar e cadastrar sua chave PIX padrão para recebimentos. | **Alta** |
| **RF06** | **Criação de Grupos** | O sistema deve permitir criar grupos para atividades coletivas (ex: futebol, churrasco, república), com nome, descrição e categoria. | **Alta** |
| **RF07** | **Gerenciamento de Membros** | O administrador do grupo deve poder adicionar novos integrantes via email ou link de convite, bem como gerenciar permissões. | **Alta** |
| **RF08** | **Criação de Tarefas / Despesas** | O sistema deve permitir cadastrar despesas/tarefas no grupo, especificando título, valor total, pagador e data de vencimento. | **Alta** |
| **RF09** | **Divisão de Valores (Rateio)** | O sistema deve calcular automaticamente a divisão de valores entre todos os membros ou integrantes selecionados (igualitária ou customizada). | **Alta** |
| **RF10** | **Edição e Exclusão de Despesas** | O autor ou administrador do grupo pode atualizar detalhes de uma despesa ou excluí-la caso ainda não tenha sido liquidada. | **Média** |
| **RF11** | **Opções e Integração PIX** | O sistema deve disponibilizar visualização de chave PIX e geração de código Copia-e-Cola / QR Code do credor para agilizar a quitação. | **Alta** |
| **RF12** | **Liquidação e Confirmação** | O devedor pode marcar sua parcela como paga e o credor/administrador confirma o recebimento para baixa automática do saldo. | **Alta** |
| **RF13** | **Painel de Grupo e Saldos** | A tela do grupo deve exibir o resumo contábil consolidado: total arrecadado, pendente, lista de tarefas e quem deve a quem. | **Alta** |
| **RF14** | **Notificações e Avisos** | O sistema deve notificar membros sobre novas despesas lançadas, proximidade do vencimento e confirmações de pagamento. | **Média** |
| **RF15** | **Histórico de Transações** | O sistema deve manter registro auditável de todas as movimentações e quitações efetuadas no histórico do grupo. | **Média** |
| **RF16** | **Central de Dúvidas (FAQ)** | A aplicação deve fornecer uma seção de perguntas frequentes e suporte aos fluxos de uso do aplicativo. | **Baixa** |
| **RF17** | **Central de Segurança** | O usuário deve dispor de configurações de segurança, troca de senha e encerramento de sessões ativas. | **Média** |

---

## 2. Requisitos Não Funcionais (RNF)

| Categoria | ID | Descrição do Requisito | Critério de Aceitação Objetivo |
| :--- | :---: | :--- | :--- |
| **Segurança** | **RNF01** | Criptografia de dados sensíveis e credenciais. | Padrão criptográfico **AES-256** para dados em repouso e hash seguro de senhas via Argon2/Bcrypt gerenciado pelo Better Auth. |
| **Segurança** | **RNF02** | Comunicação segura cliente-servidor. | Todo o tráfego de rede deve trafegar obrigatoriamente sob **HTTPS / TLS 1.3**. |
| **Desempenho** | **RNF03** | Tempo de resposta de requisições de API. | 95% das requisições devem retornar em tempo **menor que 2 segundos** sob condições normais de tráfego. |
| **Usabilidade** | **RNF04** | Responsividade e Mobile-First. | Interface adaptável e testada para resoluções de smartphones (**iOS e Android**) e navegadores modernos para Desktop. |
| **Manutenibilidade** | **RNF05** | Tipagem estática e validação estrita. | Uso de **TypeScript** em modo estrito no frontend e backend, com validação de schemas em tempo de execução via **Zod**. |
| **Confiabilidade** | **RNF06** | Consistência e integridade transacional. | Operações de rateio e quitação financeira devem ser executadas em transações atômicas no banco via **Prisma ORM**. |
