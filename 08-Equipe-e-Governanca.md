# 08. Equipe e Governança

## 1. Integrantes do Projeto

O projeto **Racha+ (RachaMais)** é desenvolvido pela equipe de engenharia:

| Integrante | Papel / Especialidade |
| :--- | :--- |
| **Davi Cordeiro** | Engenharia de Software / Frontend & Integração |
| **Filipe Gosson** | Engenharia de Software / UI/UX & Frontend Components |
| **Italo Mota** | Engenharia de Software / Regras de Negócio & QA |
| **Josué Pereira** | Engenharia de Software / Backend, Modelagem de Banco & Arquitetura |

---

## 2. Histórico de Versões da Documentação

| Versão | Data | Descrição da Alteração | Responsável |
| :---: | :---: | :--- | :--- |
| **1.0** | 26 de agosto de 2026 | Criação inicial do documento de requisitos e visão geral. | Josué Pereira |
| **1.1** | 16 de setembro de 2026 | Adição dos diagramas de banco de dados e especificação de endpoints REST. | Josué Pereira |
| **1.2** | 30 de setembro de 2026 | Estruturação e publicação da Wiki técnica oficial do GitHub. | Equipe Racha+ |

---

## 3. Padrões de Código e Versionamento

### Estratégia de Branches
- `main`: Código pronto para produção e homologação.
- `develop`: Branch de integração diária dos novos recursos.
- `feat/<nome-da-funcionalidade>`: Desenvolvimento de novas features (ex: `feat/criacao-tarefas`, `feat/perfil-usuario`).
- `fix/<nome-do-bug>`: Correção de bugs.

### Convenção de Commits (*Conventional Commits*)
Todas as alterações devem utilizar o padrão semântico:
- `feat:` Nova funcionalidade para o usuário.
- `fix:` Correção de bug existente.
- `docs:` Alterações na documentação ou arquivos de Wiki.
- `refactor:` Refatoração de código sem alteração no comportamento externo.
- `test:` Adição ou correção de testes automatizados.
- `chore:` Ajustes em dependências, configurações ou ferramentas de build.

### Fluxo de Pull Requests (PRs)
1. Antes de abrir um PR, execute `npm run build` e certifique-se de que a suíte de testes passa com sucesso.
2. Cada PR deve conter descrição sucinta das telas e fluxos alterados, vinculando a Issue correspondente (ex: `Closes #43`).
3. Requer aprovação de ao menos um revisor de código para merge.
