# 3. Instalação e Execução Local

## 3.1 Pré-requisitos

* **Git** para clonagem do repositório.
* **Java 21 (JDK 21)** para o back-end (`SONDSP-api`). O Gradle não precisa ser instalado manualmente, pois o projeto utiliza o **Gradle Wrapper** (`./gradlew`).
* **Node.js 24 LTS** (conforme especificado em [`.nvmrc`](../.nvmrc)) e **npm** para o front-end (`SONDSP-frontend`).
* **Banco de Dados PostgreSQL** (local ou instância no **Supabase**).
* **Conta/Projeto Supabase Storage** (opcional para rodar sem upload de imagens, mas obrigatório para anexar modelos de atividade e evidências de sondagem).
* **Servidor SMTP** (ex.: Mailtrap em desenvolvimento) para fluxos de ativação de conta e recuperação de senha.
* **Docker** *(opcional)* para execução containerizada do back-end.

---

## 3.2 Variáveis de Ambiente

### Back-end (`SONDSP-api/.env`)

Crie o arquivo a partir do exemplo:
```bash
cp SONDSP-api/.env.example SONDSP-api/.env
```

| Variável | Descrição | Valor Exemplo / Padrão |
| :--- | :--- | :--- |
| `DB_URL` | URL JDBC do PostgreSQL (em deploy no Render, use o Pooler IPv4 do Supabase na porta `5432`) | `jdbc:postgresql://localhost:5432/sondsp` |
| `DB_USERNAME` | Usuário do banco (no pooler Supabase: `postgres.<project-ref>`) | `postgres` |
| `DB_PASSWORD` | Senha do banco de dados | *(obrigatório)* |
| `JWT_SECRET` | Chave secreta usada na assinatura HMAC-SHA256 dos tokens JWT | `uma-chave-secreta-forte` (default dev: `secret_caso_encontre`) |
| `PORT` | Porta HTTP da API | `8081` |
| `FRONTEND_URL` | Origens permitidas no CORS (separadas por vírgula) e URL base dos links de e-mail | `http://localhost:5173` |
| `MAIL_HOST` | Host do servidor SMTP | `sandbox.smtp.mailtrap.io` |
| `MAIL_PORT` | Porta SMTP | `2525` ou `587` |
| `MAIL_USERNAME` | Usuário SMTP | *(credencial SMTP)* |
| `MAIL_PASSWORD` | Senha SMTP | *(credencial SMTP)* |
| `MAIL_FROM` | E-mail exibido como remetente (fallback: `MAIL_USERNAME`) | `no-reply@sondsp.com` |
| `PASSWORD_RESET_EXPIRATION_MINUTES` | Validade do link de redefinição de senha em minutos | `15` |
| `ACCOUNT_ACTIVATION_EXPIRATION_DAYS` | Validade do código de ativação de primeiro acesso em dias | `3` |
| `SUPABASE_URL` | URL base do projeto Supabase | `https://seu-projeto.supabase.co` |
| `SUPABASE_KEY` | Chave da API do Supabase (`service_role` ou `anon` com política adequada no bucket) | *(chave Supabase)* |
| `SUPABASE_BUCKET` | Nome do bucket privado no Supabase Storage | `imagens` |

> **Observação de Segurança:** Nunca versione arquivos `.env` reais nem exponha `JWT_SECRET`, `DB_PASSWORD` ou `SUPABASE_KEY`.

### Front-end (`SONDSP-frontend/.env`)

```bash
cp SONDSP-frontend/.env.example SONDSP-frontend/.env
```

| Variável | Descrição | Valor Padrão |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | URL base da API consumida pelo Axios (incluindo o prefixo `/api`) | `http://localhost:8081/api` |

---

## 3.3 Passo a Passo para Executar Localmente

### 1. Subir o Back-end (`SONDSP-api`)

```bash
cd SONDSP-api
cp .env.example .env
# Edite o .env com suas credenciais de PostgreSQL, JWT, SMTP e Supabase
./gradlew bootRun
```

**O que acontece na inicialização:**
* O `build.gradle` (e também `spring.config.import: optional:file:.env[.properties]`) carrega automaticamente o `.env`.
* O Flyway aplica em ordem todas as migrations de `src/main/resources/db/migration/V1__*.sql` até `V26__*.sql`.
* A API sobe por padrão em `http://localhost:8081`.
* O Swagger UI fica acessível em: `http://localhost:8081/swagger-ui/index.html` (e spec JSON em `http://localhost:8081/v3/api-docs`).

> **Nota sobre o usuário inicial:** A migration `V25` cria a função `Administrador` (`id = 1`) com todas as permissões do sistema. Para o primeiro login em um banco vazio, certifique-se de que exista um registro na tabela `usuario` vinculado à `id_funcao = 1` com `status = true` e senha codificada em BCrypt (ou insira um administrador inicial via SQL e utilize o fluxo de ativação/redefinição de senha).

### 2. Subir o Front-end (`SONDSP-frontend`)

Em outro terminal:
```bash
cd SONDSP-frontend
nvm use 24        # opcional, caso utilize nvm com o .nvmrc da raiz
npm install
cp .env.example .env
npm run dev
```

* O Vite inicia o servidor de desenvolvimento com HMR em `http://localhost:5173`.

Comandos disponíveis no front-end:
```bash
npm run dev       # servidor de desenvolvimento com HMR
npm run build     # checagem de tipos (tsc -b) e build de produção
npm run lint      # análise estática com ESLint
npm run preview   # pré-visualização local do build de produção
```

### 3. Executar o Back-end via Docker *(alternativa)*

```bash
cd SONDSP-api
docker build -t sondsp-api .
docker run --rm -p 8081:8081 --env-file .env sondsp-api
```

---

## 3.4 Exemplos de Uso via `curl`

### 1. Autenticação (Login)

```bash
curl -X POST http://localhost:8081/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "login": "admin@sme.prefeitura.gov.br",
    "password": "SuaSenhaForte123"
  }'
```

Resposta esperada (`200 OK`):
```json
{
  "login": "admin@sme.prefeitura.gov.br",
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

### 2. Consultar Usuário Autenticado e Permissões

```bash
curl -X GET http://localhost:8081/api/auth/me \
  -H "Authorization: Bearer SEU_TOKEN_JWT"
```

### 3. Consultar Opções Pedagógicas Oficiais por Eixo e Ano Escolar

```bash
curl -X GET "http://localhost:8081/api/survey/result-options?strandCode=ESCRITA&gradeLevel=1%C2%B0%20Ano" \
  -H "Authorization: Bearer SEU_TOKEN_JWT"
```

### 4. Exportar Planilha de Sondagens da Turma (`.xlsx`)

```bash
curl -X GET http://localhost:8081/api/schoolClass/report/school-class-surveys/1 \
  -H "Authorization: Bearer SEU_TOKEN_JWT" \
  -o sondagens-turma-1.xlsx
```
