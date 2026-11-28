# Documentação Técnica — SONDSP

Bem-vindo à documentação técnica completa do **SONDSP (Sondagem Educacional em São Paulo)**, abrangendo **Back-end (Spring Boot / Java 21 / PostgreSQL)** e **Front-end (React 19 / TypeScript / Vite)**.

---

## Índice da Documentação

| Seção | Documento | Conteúdo Principal |
| :--- | :--- | :--- |
| **1** | [01 — Visão Geral, Público e Regras de Negócio](./01-visao-geral-e-negocio.md) | Objetivo, problema resolvido, perfis de usuários, glossário e regras de negócio |
| **2** | [02 — Arquitetura, Stack e Diagramas](./02-arquitetura-e-stack.md) | Tecnologias, arquitetura em camadas/domínios, serviços externos, fluxos e diagramas Mermaid |
| **3** | [03 — Instalação e Execução Local](./03-instalacao-e-execucao.md) | Pré-requisitos, variáveis de ambiente, passo a passo local/Docker e exemplos práticos |
| **4** | [04 — APIs, Segurança e Integrações](./04-apis-e-integracoes.md) | Endpoints REST (`/api`), autenticação JWT, RBAC, DTOs, erros e integrações externas |
| **5** | [05 — Front-end, Rotas e Fluxos de Interface](./05-frontend-e-fluxos.md) | SPA React, gerenciamento de estado, interceptors, responsividade e fluxos críticos |
| **6** | [06 — Testes e Qualidade](./06-testes-e-qualidade.md) | Verificações automatizadas, estado atual de testes/lint, cenários críticos e critérios de validação |
| **7** | [07 — Deploy, Operação e Manutenção](./07-deploy-operacao-e-manutencao.md) | Publicação (Docker/Render/SPA), ambientes, logs, backups, Flyway e troubleshooting |
| **8** | [08 — Contribuição, Padrões e Histórico](./08-contribuicao-e-historico.md) | Padrões de código, fluxo de branches/PRs, commits, decisões técnicas e histórico de evolução |
| **Ref.** | [Guia Oficial de Níveis e Diretrizes de Sondagem](./N%C3%ADveis%20e%20Diretrizes%20de%20Sondagem.md) | Referência normativa pedagógica da SME-SP (COPED/DIEFEM) para Língua Portuguesa e Matemática |

---

## Documentações Complementares nos Subprojetos

* [README da raiz do repositório](../README.md)
* [Documentação resumida do Back-end (`SONDSP-api/doc/doc.md`)](../SONDSP-api/doc/doc.md)
* [Documentação resumida do Front-end (`SONDSP-frontend/doc/doc.md`)](../SONDSP-frontend/doc/doc.md)
