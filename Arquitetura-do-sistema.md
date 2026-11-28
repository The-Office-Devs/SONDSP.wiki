# 2. Arquitetura, Stack Tecnológica e Diagramas

## 2.1 Visão Arquitetural Geral

O SONDSP adota uma arquitetura **desacoplada cliente-servidor**:
* **Back-end (`SONDSP-api`):** API RESTful stateless em Spring Boot 4, responsável por autenticação, RBAC, regras pedagógicas, geração de relatórios `.xlsx`, importação de planilhas, envio de e-mails transacionais e integração com banco de dados e storage privado.
* **Front-end (`SONDSP-frontend`):** Single-Page Application (SPA) responsiva em React 19 + TypeScript, com layouts adaptativos para desktop e mobile e tela pública dedicada para aplicação de sondagem digital em tablets.

---

## 2.2 Stack Tecnológica

### Back-end (`SONDSP-api`)

| Camada / Função | Tecnologia | Versão / Detalhes |
| :--- | :--- | :--- |
| Linguagem & Runtime | Java | **Java 21** (Eclipse Temurin JDK/JRE Alpine no Docker) |
| Framework Principal | Spring Boot | **4.0.0** (`spring-boot-starter-web`) |
| Build Tool | Gradle Wrapper | `./gradlew` (Groovy DSL `build.gradle`) |
| Segurança & Auth | Spring Security + JWT | `com.auth0:java-jwt:4.5.0` (emissão/validação HS256) e `io.jsonwebtoken:jjwt:0.11.5`; `BCryptPasswordEncoder` |
| Persistência | Spring Data JPA / Hibernate | PostgreSQL (`org.postgresql:postgresql`), JPA Auditing (`@EnableJpaAuditing`), HikariCP |
| Versionamento de Banco | Flyway | `flyway-core` + `flyway-database-postgresql` (`V1` a `V26`) |
| Banco de Dados | PostgreSQL | Hospedado no **Supabase** (ou PostgreSQL local) |
| Storage de Arquivos | Supabase Storage REST API | Upload de modelos de atividade/evidências e geração de **Signed URLs** via `RestTemplate` |
| E-mail & Templates | Spring Mail + Thymeleaf | SMTP (`JavaMailSender`) + templates HTML em `resources/templates/email/` |
| Planilhas Excel | Apache POI | `org.apache.poi:poi-ooxml:5.2.0` (importação de alunos e exportação de relatórios) |
| Documentação OpenAPI | Springdoc OpenAPI | `springdoc-openapi-starter-webmvc-ui:2.8.5` |
| Utilitários | Lombok, Jakarta Validation | Redução de boilerplate e validação declarativa em DTOs/Forms |

### Front-end (`SONDSP-frontend`)

| Camada / Função | Tecnologia | Versão / Detalhes |
| :--- | :--- | :--- |
| Biblioteca UI & Linguagem | React + TypeScript | **React 19.2.5** + **TypeScript ~6.0.2** |
| Bundler & Dev Server | Vite | **Vite 8.0.10** com `@vitejs/plugin-react` e alias `@ -> ./src` |
| Estilização | Tailwind CSS + tw-animate-css | **Tailwind CSS 4.3.0** via `@tailwindcss/vite` |
| Design System / Primitivos | shadcn/ui + Radix UI + Base UI | Estilo `radix-nova`, `class-variance-authority`, `tailwind-merge`, `clsx` |
| Roteamento | React Router DOM | **v7.15.0** (`createBrowserRouter`) |
| Estado Servidor (Cache) | TanStack Query | **v5.100.9** (`QueryClientProvider`) |
| Estado Global (Auth) | Zustand | **v5.0.13** (`useAuthStore`) + `jwt-decode` |
| Cliente HTTP | Axios | **v1.16.0** com interceptors de Bearer Token e fila de Refresh Token |
| Formulários & Schemas | React Hook Form + Zod | `react-hook-form: ^7.75.0`, `@hookform/resolvers: ^5.2.2`, `zod: ^4.4.3` |
| Gráficos & QR Code | Recharts + qrcode.react | `recharts: ^3.10.1` (Mapa de Classe), `qrcode.react: ^4.2.0` (Sondagem Digital) |
| Ícones & Notificações | Lucide, Tabler Icons, Sonner | `lucide-react`, `@tabler/icons-react`, `sonner` (`<Toaster />`) |
| Qualidade & Padronização | ESLint + Prettier | `eslint: ^10.2.1`, `typescript-eslint`, `.prettierrc` |

---

## 2.3 Arquitetura Interna

### Estrutura de Pacotes do Back-end (`SONDSP-api/src/main/java/br/com/sondsp`)

```text
br.com.sondsp/
├── controllers/          # Interfaces OpenAPI (*Controller) + implementações REST (*ControllerImpl)
│   ├── GlobalExceptionHandler.java
│   └── WebMvcConfig.java # Prefixo global "/api" em todos os @RestController
├── dtos/                 # Records de resposta (inclui portfolio/ e survey/)
├── entities/             # Entidades JPA + enums/ (AnnotationTag, ApplicationPeriod, EvaluationType, etc.)
├── exceptions/           # Exceções customizadas (UserAlreadyExistsException, GenericImageException)
├── filters/              # Records de filtro usados em JPA Specifications
├── form/                 # Records de entrada com Bean Validation + validation/ (@ValidSchoolYear)
├── imports/              # Parser Apache POI de planilhas de alunos (StudentImportParser)
├── repositories/         # JpaRepository, JpaSpecificationExecutor, projections/ e report/ (POI)
├── security/             # SecurityConfigurations, SecurityFilter, TokenService, AuthenticationService
├── services/             # Regras de negócio, SupabaseStorageService, EmailService, ExportService
└── util/                 # Constantes, mensagens, DateUtils, FileNameUtils, SurveySheetGroup, etc.
```

### Estrutura Modular do Front-end (`SONDSP-frontend/src`)

```text
src/
├── api/                  # Instância Axios (interceptores JWT + refresh) e tipos de paginação
├── auth/                 # Login, ativação de conta, recuperação/redefinição de senha, store Zustand e permissões
├── activities/           # Cadastro/listagem de modelos de atividades e visualização de imagem
├── class-map/            # Mapa de Classe (percentual de domínio, distribuição, comparativo Recharts)
├── classes/              # CRUD administrativo de turmas, seleção e detalhes de turmas (painel + anotações)
├── help-center/          # Central de Ajuda interativa com tutoriais por perfil e busca
├── learning-trajectories/# Consulta de trajetórias de aprendizagem por turma/eixo
├── roles/                # CRUD de funções e matriz de permissões agrupadas por área
├── strands/              # Tipos, serviço e hooks de consulta aos eixos pedagógicos
├── students/             # CRUD + importação em lote, filtro de alunos e Portfólio Longitudinal completo
├── surveys/              # Abertura/finalização/listagem de sondagens e tela pública DigitalSurveyPage
├── users/                # CRUD de usuários, mudança de status e vínculo com turmas
├── components/           # Shell (desktop/mobile), DataTable, DataCardList, FilterBar, Dialogs, HookForm, ui/
├── contexts/             # ShellProvider / ShellContext (título dinâmico de header/footer)
├── hooks/                # useIsDesktop, useSessionState, useAutoSaveResponse, useDebounce, useTableState
├── layouts/              # AppLayout (ShellProvider + AppShell + Outlet)
├── lib/                  # Utilitários de cores/níveis pedagógicos, opções, sidebar, notas e arquivos
└── routes/               # router.tsx, ProtectedRoute e RoleRoute / HomeRedirect
```

---

## 2.4 Diagramas

### 2.4.1 Diagrama de Componentes e Integrações Externas

```mermaid
flowchart LR
    subgraph Cliente["Dispositivos do Usuário"]
        Browser["Navegador Web (Desktop / Mobile)\nSPA React 19 + Vite"]
        Tablet["Tablet / Celular do Estudante\n/sondagem-digital/:id"]
    end

    subgraph Backend["SONDSP-api (Spring Boot 4 / Java 21)"]
        Security["SecurityFilter + TokenService\n(JWT HS256 / RBAC)"]
        Controllers["REST Controllers\nPrefixo /api + Springdoc"]
        Services["Camada de Serviços\n(Pedagógico, Import/Export POI, Auth)"]
        Repos["Spring Data JPA\n(Specifications + Queries Nativas)"]
    end

    subgraph Externos["Serviços Externos e Dados"]
        DB[("PostgreSQL (Supabase)\nSchema gerenciado via Flyway V1..V26")]
        Storage["Supabase Storage\nBucket privado + Signed URLs"]
        SMTP["Servidor SMTP\n(Envio HTML via Thymeleaf)"]
    end

    Browser -->|"HTTPS / JSON + Multipart\nBearer JWT"| Security
    Tablet -->|"HTTPS / JSON (Público)\nGET / PATCH updateResponse"| Security
    Security --> Controllers
    Controllers --> Services
    Services --> Repos
    Repos -->|"JDBC / HikariCP"| DB
    Services -->|"REST API + Service/Anon Key"| Storage
    Services -->|"SMTP TLS (587/2525)"| SMTP
```

---

### 2.4.2 Diagrama de Sequência — Autenticação e Renovação Automática de Token

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant SPA as Front-end (Axios + Zustand)
    participant API as SONDSP-api (AuthController)
    participant Filter as SecurityFilter
    participant DB as PostgreSQL

    U->>SPA: Preenche e-mail e senha (/login)
    SPA->>API: POST /api/auth/login {login, password}
    API->>DB: Busca usuário ativo + BCrypt check
    API-->>SPA: 200 OK {login, token (2h), refreshToken (30d)}
    SPA->>SPA: Salva token (localStorage) e refreshToken
    SPA->>API: GET /api/auth/me (Bearer token)
    API->>Filter: Valida JWT e status do usuário
    Filter-->>API: SecurityContext populado
    API-->>SPA: 200 OK UserDTO (role + permissions + schoolClasses)

    Note over SPA,API: Quando o token de acesso expira durante a sessão
    SPA->>API: Requisição protegida (token expirado)
    API-->>SPA: 401 Unauthorized
    SPA->>SPA: Enfileira requisições concorrentes (failedQueue)
    SPA->>API: POST /api/auth/refresh {refreshToken}
    API-->>SPA: 200 OK {token: novoJwt}
    SPA->>SPA: Atualiza Zustand + reenvia requisições da fila
```

---

### 2.4.3 Diagrama de Sequência — Fluxo Completo da Sondagem Digital

```mermaid
sequenceDiagram
    autonumber
    actor Prof as Professor (Autenticado)
    actor Aluno as Estudante (Tablet)
    participant SPA as Front-end
    participant API as SONDSP-api (SurveyController)
    participant DB as PostgreSQL

    Prof->>SPA: Clica em "Sondagem Digital" no histórico
    SPA->>API: PATCH /api/survey/{id}/startSurveyAsDigital
    API->>DB: Define ind_digital = true
    API-->>SPA: 200 OK SurveyDTO
    SPA-->>Prof: Exibe QR Code e link (/sondagem-digital/{id})

    Aluno->>SPA: Lê QR Code ou abre link no tablet
    SPA->>API: GET /api/survey/{id} (Rota pública)
    API-->>SPA: 200 OK SurveyDTO (matéria define teclado letras/números)

    loop A cada tecla pressionada (1 req por vez via useAutoSaveResponse)
        Aluno->>SPA: Digita resposta no AnswerKeyboard
        SPA->>API: PATCH /api/survey/{id}/updateResponse {response}
        API->>DB: Atualiza sondagem.resposta
        API-->>SPA: 200 OK
    end

    Prof->>SPA: Clica em "Finalizar Sondagem Digital"
    SPA->>API: PATCH /api/survey/{id}/closeDigitalSurvey
    API->>DB: Define ind_fechada = true
    API-->>SPA: 200 OK (Tela do aluno trava edição)

    Prof->>SPA: Seleciona nível oficial SME-SP + notas + foto
    SPA->>API: PUT /api/survey/{id} (multipart/form-data)
    API->>API: Valida nível no SurveyPedagogicalLevelService
    API->>DB: Salva resultado, status = true (Finalizada)
```

---

### 2.4.4 Modelo de Dados (Diagrama ER)

O modelo abaixo reflete o estado consolidado do banco PostgreSQL após a execução de todas as migrations (`V1` a `V26`), incluindo a remoção das tabelas `escola` e `usuario_x_escola` (`V24`) e `permissao_x_usuario` (`V25`).

```mermaid
erDiagram
    funcao ||--o{ usuario : "atribuida a"
    funcao ||--o{ funcao_x_permissao : "possui"
    permissao ||--o{ funcao_x_permissao : "compoe"

    usuario ||--o{ usuario_x_turma : "atua em"
    turma ||--o{ usuario_x_turma : "recebe"

    turma ||--o{ aluno : "turma atual"
    aluno ||--o{ aluno_x_turma : "historico matricula"
    turma ||--o{ aluno_x_turma : "registra"

    eixo ||--o{ atividade : "categoriza"
    usuario ||--o{ atividade : "cria"

    usuario ||--o{ sondagem : "aplica"
    aluno ||--o{ sondagem : "realiza"
    atividade ||--o{ sondagem : "utiliza"
    turma ||--o{ sondagem : "vincula"

    turma ||--o{ anotacao_turma : "possui"
    usuario ||--o{ anotacao_turma : "escreve"

    aluno ||--o{ anotacao_aluno : "recebe"
    usuario ||--o{ anotacao_aluno : "escreve"
    anotacao_aluno ||--o{ anotacao_aluno_x_tag : "classificada por"

    usuario ||--o{ account_activation_code : "ativa conta"
    usuario ||--o{ password_reset_token : "redefine senha"

    funcao {
        int id PK
        varchar nome UK
    }
    permissao {
        int id PK
        varchar permissao UK
        varchar descricao
        varchar area
    }
    usuario {
        int id PK
        varchar nome
        varchar matricula UK
        int id_funcao FK
        varchar email UK
        boolean status
        varchar senha
    }
    turma {
        int id PK
        varchar codigo_interno UK
        varchar nome
        varchar ano_escolar
        varchar ano_letivo
        varchar turno
        boolean status
    }
    aluno {
        int id PK
        varchar nome
        varchar matricula UK
        int id_turma FK
        int num_chamada
        date data_nascimento
        date data_inclusao_turma
        boolean status
    }
    aluno_x_turma {
        int id PK
        int id_aluno FK
        int id_turma FK
        varchar ano_letivo
        varchar descricao_externa
        varchar status_matricula
        date data_inicio
        date data_fim
    }
    eixo {
        int id PK
        varchar nome
        varchar materia
        varchar codigo
        boolean ativo
    }
    atividade {
        int id PK
        int id_criador FK
        int id_eixo FK
        varchar nome
        varchar imagem_ref UK
        varchar ano_escolar
        varchar bimestre
        boolean ativo
    }
    sondagem {
        int id PK
        int id_aplicador FK
        int id_aluno FK
        int id_atividade FK
        int id_turma FK
        varchar resultado
        text observacoes
        varchar imagem_sondagem UK
        boolean ind_digital
        boolean status
        varchar bimestre_aplicacao
        timestamp data
        text resposta
        boolean ind_fechada
    }
    anotacao_turma {
        int id PK
        int id_turma PK,FK
        int id_autor FK
        text texto_anotacao
        timestamp data_criacao
    }
    anotacao_aluno {
        int id PK
        int id_aluno FK
        int id_autor FK
        text texto_anotacao
        timestamp data_criacao
        timestamp data_atualizacao
    }
    anotacao_aluno_x_tag {
        int id_anotacao PK,FK
        varchar tag PK
    }
```

> **Tabelas de Auditoria Auxiliares:** Além das entidades acima, existem `account_activation_attempt` e `password_recovery_attempt` (sem FKs rígidas), que registram `email_hash` (SHA-256), `request_ip`, `attempted_at`, `outcome` e `reason` para controle de rate-limiting.

