[Documento no docs](https://docs.google.com/document/d/1q36f3RbgoHIGvwQUsFrZZShNiorOBFjo7h18rAtjdwY/edit?usp=sharing)

# Bem-vindo à Wiki do Racha+ (RachaMais)

O **Racha+** é uma plataforma centralizada projetada para otimizar a organização de atividades coletivas e automatizar a gestão financeira e divisão de despesas (rachas) entre participantes em tempo real. O sistema mitiga gargalos clássicos de comunicação, informalidade, inadimplência e complexidade logística na prestação de contas de grupos.

Esta documentação serve como ponto único de verdade (*Single Source of Truth*) para stakeholders, desenvolvedores, mantenedores e colaboradores do projeto, consolidando as definições estabelecidas no documento de requisitos e na arquitetura do sistema.

---

## 📌 Ficha Técnica do Projeto

| Atributo | Detalhes |
| :--- | :--- |
| **Nome do Projeto** | Racha+ (RachaMais) |
| **Equipe de Desenvolvimento** | Davi Cordeiro, Filipe Gosson, Italo Mota, Josué Pereira |
| **Versão da Especificação** | 1.1 (Baseado no Documento Técnico de Requisitos) |
| **Arquitetura Principal** | Cliente-Servidor (Next.js / Express API / Prisma ORM) |
| **Repositório Frontend** | `Corolla11/Racha-mais-frontend` |
| **Repositório Backend** | Integrado / `backend` monorepo |
| **Documento Base** | [Requisitos Racha+ (Google Drive)](https://docs.google.com/document/d/1AA7131tH26mmwCOIsMEW24WI5TpatxSbS0Bk9mNWlro/edit) |

---

## 🗺️ Mapa de Navegação da Wiki

A documentação está estruturada em tópicos progressivos para facilitar a consulta técnica:

| Seção | Página | Descrição |
| :---: | :--- | :--- |
| **01** | [[01. Visão Geral e Objetivos|01-Visao-Geral]] | Contexto do problema, justificativa, público-alvo e metas mensuráveis. |
| **02** | [[02. Requisitos do Sistema|02-Requisitos-do-Sistema]] | Catálogo completo de Requisitos Funcionais (RF01–RF17) e Não Funcionais (RNF01–RNF06). |
| **03** | [[03. Arquitetura e Tecnologias|03-Arquitetura-e-Tecnologias]] | Visão arquitetural em camadas, stack de tecnologias e organização dos repositórios. |
| **04** | [[04. Modelagem de Dados|04-Modelagem-de-Dados]] | Diagrama Entidade-Relacionamento (MER), dicionário das tabelas e `schema.prisma`. |
| **05** | [[05. Endpoints da API REST|05-Endpoints-da-API]] | Documentação exaustiva das rotas `/health`, `/users`, `/group` e `/items`. |
| **06** | [[06. Fluxos e Regras de Negócio|06-Fluxos-e-Regras-de-Negocio]] | Regras de rateio, minimização de transferências e diagramas de sequência Mermaid. |
| **07** | [[07. Guia de Instalação e Execução|07-Guia-de-Instalacao-e-Execucao]] | Passo a passo para rodar frontend e backend localmente, variáveis de ambiente e Docker. |
| **08** | [[08. Equipe e Governança|08-Equipe-e-Governanca]] | Responsáveis, convenção de Conventional Commits, fluxo de PRs e versionamento. |

---

## 🚀 Como Contribuir

Para começar a trabalhar no código do Racha+:
1. Consulte o [[07. Guia de Instalação e Execução|07-Guia-de-Instalacao-e-Execucao]] para configurar o ambiente em sua máquina.
2. Leia o [[08. Equipe e Governança|08-Equipe-e-Governanca]] para entender os padrões de branches, commits e aprovação de Pull Requests.
3. Alinhe qualquer nova implementação com a especificação de [[02. Requisitos do Sistema|02-Requisitos-do-Sistema]].
