# 4. APIs, Segurança e Integrações

## 4.1 Convenções Gerais da API

* **Prefixo Global:** A classe [`WebMvcConfig`](../SONDSP-api/src/main/java/br/com/sondsp/controllers/WebMvcConfig.java) aplica automaticamente o prefixo `/api` a todos os `@RestController` no pacote `br.com.sondsp`.
* **Documentação Interativa (Swagger/OpenAPI):**
  * UI: `http://<host>:<port>/swagger-ui/index.html`
  * OpenAPI JSON: `http://<host>:<port>/v3/api-docs`
  * O contrato publicado pelo Swagger deve ser considerado a referência viva dos schemas em cada versão.
* **CORS:** Configurado em `SecurityConfigurations` com base na variável `FRONTEND_URL` (suporta múltiplas origens separadas por vírgula; padrão `http://localhost:5173`), métodos `GET, POST, PUT, DELETE, PATCH, OPTIONS` e `allowCredentials = true`.
* **Paginação Padrão (`PageResponse<T>`):** Endpoints paginados aceitam parâmetros Spring Data (`page`, `size`, `sort`) e retornam:
  ```json
  {
    "content": [],
    "page": 0,
    "size": 10,
    "totalElements": 42,
    "totalPages": 5,
    "hasNext": true,
    "hasPrevious": false
  }
  ```

---

## 4.2 Autenticação e Autorização (JWT + RBAC)

### Fluxo JWT (`TokenService` + `SecurityFilter`)
* **Algoritmo:** HMAC-SHA256 (`com.auth0:java-jwt`) assinado com `JWT_SECRET`.
* **Access Token (`token`):** Subject = `email` do usuário, validade de **2 horas** (fuso `-03:00`). Enviado no header `Authorization: Bearer <token>`.
* **Refresh Token (`refreshToken`):** Subject = `email` do usuário, validade de **30 dias**. Usado em `POST /api/auth/refresh` para obter novo Access Token.
* **Activation Token (`temporaryToken`):** Contém claim `"purpose": "ACCOUNT_ACTIVATION"`, validade de **15 minutos**. O `SecurityFilter` rejeita tokens com claim `purpose` para acesso às rotas protegidas da API.
* **Verificação de Usuário Ativo:** A cada requisição autenticada, o `SecurityFilter` consulta `UsersRepository.findByEmail(email)` e bloqueia com `401` se `user.getStatus()` for `false`.

### Rotas Públicas vs. Autenticadas (`SecurityConfigurations`)
* **Públicas:**
  * `POST/PUT /api/auth/**` (exceto `GET /api/auth/me`, que exige autenticação)
  * `GET /api/survey/{id}` (leitura da sondagem digital para o dispositivo do aluno)
  * `PATCH /api/survey/{id}/updateResponse` (auto-save da resposta na sondagem digital)
  * `/v3/api-docs/**`, `/swagger-ui/**`, `/swagger-ui.html`
* **Protegidas:** Todas as demais rotas exigem token Bearer válido e, na maioria dos controllers, `@PreAuthorize("hasAuthority('...')")`.

### Catálogo de Permissões (`permissao`)

| Área | Códigos de Permissão (`authority`) |
| :--- | :--- |
| **Sondagens** | `SONDAGEM_MANAGE`, `SONDAGEM_VIEW`, `SONDAGEM_DELETE`, `SONDAGEM_EXPORT`, `SONDAGEM_DIGITAL_MANAGE` |
| **Alunos** | `ALUNO_MANAGE`, `ALUNO_VIEW`, `ALUNO_IMPORT`, `ALUNO_STATUS` |
| **Turmas** | `TURMA_MANAGE`, `TURMA_VIEW`, `TURMA_STATUS` |
| **Atividades** | `ATIVIDADE_MANAGE`, `ATIVIDADE_VIEW`, `ATIVIDADE_STATUS` |
| **Usuários** | `USUARIO_MANAGE`, `USUARIO_VIEW`, `USUARIO_STATUS`, `USUARIO_VINCULAR_TURMA`, `USUARIO_VINCULAR_ESCOLA` *(legado)* |
| **Anotações / Portfólio** | `PORTFOLIO_ANOTACOES_MANAGE`, `TURMA_ANOTACOES_MANAGE`, `PORTFOLIO_VIEW` |
| **Funções e Permissões** | `FUNCAO_MANAGE`, `FUNCAO_VIEW` |

---

## 4.3 Catálogo de Endpoints

### A. Autenticação, Ativação e Recuperação de Senha (`/api/auth`)

| Método | Rota | Auth / Permissão | Entrada | Saída Principal |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Pública | `{ login, password }` (`AuthenticationForm`) | `AuthenticationDTO` (`login`, `token`, `refreshToken`) |
| `GET` | `/api/auth/me` | Autenticado | Header `Authorization: Bearer` | `UserDTO` (`id`, `name`, `registration`, `email`, `role`, `status`, `schoolClasses`) |
| `POST` | `/api/auth/refresh` | Pública | `{ refreshToken }` (`RefreshTokenForm`) | `RefreshDTO` (`token`) |
| `POST` | `/api/auth/validate-activation` | Pública | `{ email, registration, code }` (`ValidateActivationForm`) | `ActivationValidationDTO` (`temporaryToken`, `email`, `name`) |
| `POST` | `/api/auth/complete-activation` | Pública | `{ temporaryToken, newPassword, confirmPassword }` | `{ "mensagem": "Conta ativada com sucesso." }` |
| `POST` | `/api/auth/resend-activation` | Pública | `{ email, registration }` (`ResendActivationForm`) | `{ "mensagem": "..." }` (resposta genérica) |
| `POST` | `/api/auth/password-recovery` | Pública | `{ email }` (`PasswordRecoveryForm`) | `{ "mensagem": "..." }` (resposta genérica) |
| `POST` | `/api/auth/password-reset` | Pública | `{ token, newPassword, confirmPassword }` | `{ "mensagem": "Senha redefinida com sucesso." }` |
| `POST` | `/api/auth/first-access` | Pública *(legado)* | `{ email, registration, password }` (`FirstAccessForm`) | `UserDTO` |
| `PUT` | `/api/auth/change-password` | Pública | `{ email, password }` (`ChangePasswordForm`) | `UserDTO` |

---

### B. Usuários (`/api/user`)

| Método | Rota | Permissão | Entrada | Saída Principal |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/user` | `USUARIO_MANAGE` | `UserForm` (`email`, `registration`, `name`, `roleId`) | `RegisterDTO` + dispara código de ativação por e-mail |
| `GET` | `/api/user` | `USUARIO_VIEW` | `UserFilter` (`search`, `name`, `registration`, `roleName`, `email`, `status`, `schoolClassId`) + `Pageable` | `PageResponse<UsersListDTO>` (inclui flag `linked` à turma filtrada) |
| `GET` | `/api/user/{id}` | `USUARIO_VIEW` | `id` (path) | `UserDTO` |
| `PUT` | `/api/user/{id}` | `USUARIO_MANAGE` | `id` (path) + `UserForm` | `UserDTO` |
| `PATCH` | `/api/user/{id}/linkSchoolClass` | `USUARIO_VINCULAR_TURMA` | `{ schoolClassId, function }` (`LinkSchoolClassForm`) | Mensagem de vínculo ou desvínculo (toggle) |
| `PATCH` | `/api/user/{id}/changeStatus` | `USUARIO_STATUS` | `id` (path) | Mensagem de ativação/desativação |

---

### C. Funções e Permissões (`/api/roles`)

| Método | Rota | Permissão | Entrada | Saída Principal |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/roles` | `FUNCAO_VIEW` | — | `List<RoleDTO>` |
| `GET` | `/api/roles/{id}` | `FUNCAO_VIEW` | `id` (path) | `RoleDTO` |
| `POST` | `/api/roles` | `FUNCAO_MANAGE` | `RoleForm` (`name`, `permissionIds`) | `201 Created` `RoleDTO` |
| `PUT` | `/api/roles/{id}` | `FUNCAO_MANAGE` | `id` + `RoleForm` | `RoleDTO` |
| `DELETE` | `/api/roles/{id}` | `FUNCAO_MANAGE` | `id` (path) | `204 No Content` |
| `GET` | `/api/roles/permissions` | `FUNCAO_VIEW` | — | `Set<GroupedPermissionsDTO>` (`area`, `permissions[]`) |

---

### D. Eixos (`/api/strand`) e Atividades (`/api/activity`)

| Método | Rota | Auth | Entrada | Saída Principal |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/strand/{id}` | Autenticado | `id` (path) | `StrandDTO` (`id`, `name`, `subject`, `code`, `status`) |
| `GET` | `/api/strand/strands-by-subject` | Autenticado | Query `subject` (ex.: `Língua Portuguesa`, `Matemática`) | `List<StrandDTO>` |
| `POST` | `/api/activity` | Autenticado | `multipart/form-data` (`ActivityForm`: `name`, `strandId`, `gradeLevel`, `bimester`, `activityModelFile`) | `ActivityDTO` |
| `GET` | `/api/activity` | Autenticado | `ActivityFilter` (`search`, `name`, `subject`, `strand`, `gradeLevel`, `bimester`, `status`) + `Pageable` | `PageResponse<ActivityDTO>` |
| `GET` | `/api/activity/{id}` | Autenticado | `id` (path) | `ActivityDTO` |
| `PUT` | `/api/activity/{id}` | Autenticado | `id` (path) | `ActivityDTO` (alterna `status` ativo/inativo) |
| `GET` | `/api/activity/get-activity-image/{id}` | Autenticado | `id` (path) | `ImageDTO` (`imageUrl` assinada pelo Supabase) |

> **Observação:** Os endpoints de `StrandControllerImpl` e `ActivityControllerImpl` exigem apenas autenticação (`/api/**`) no nível de `SecurityConfigurations`, sem anotação `@PreAuthorize` nos métodos. O controle de exibição das telas no front-end utiliza `ATIVIDADE_MANAGE`.

---

### E. Turmas (`/api/schoolClass`) e Anotações da Turma

| Método | Rota | Permissão | Entrada | Saída Principal |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/schoolClass` | `TURMA_MANAGE` | `SchoolClassForm` (`name`, `gradeLevel`, `schoolYear`, `shift`) | `SchoolClassDTO` |
| `GET` | `/api/schoolClass` | `TURMA_VIEW` | `SchoolClassFilter` + `Pageable` | `PageResponse<SchoolClassDTO>` |
| `GET` | `/api/schoolClass/{id}` | `TURMA_VIEW` | `id` (path) | `SchoolClassDTO` |
| `PUT` | `/api/schoolClass/{id}` | `TURMA_MANAGE` | `id` + `SchoolClassForm` | `SchoolClassDTO` |
| `PATCH` | `/api/schoolClass/{id}/changeStatus` | `TURMA_STATUS` | `id` (path) | Mensagem de ativação/desativação |
| `GET` | `/api/schoolClass/{id}/students-pannel` | `TURMA_VIEW` | Query `strandId` (obrigatório), `applicationPeriod` (opcional) | `List<StudentsPannelDTO>` (`studentId`, `studentName`, `result`) |
| `GET` | `/api/schoolClass/{id}/trajectory` | `TURMA_VIEW` | Query `strandId` | `List<StudentsTrajectoryDTO>` (`student`, `results: {initial, fstPeriod, sndPeriod, trdPeriod, frtPeriod}`) |
| `GET` | `/api/schoolClass/{id}/classMap` | `TURMA_VIEW` | Query `strandId` (obrigatório), `period` (opcional) | `ClassMapDTO` (`schoolClassName`, `domainPercentage`, `distribution`, `evolutionComparative`) |
| `GET` | `/api/schoolClass/report/school-class-surveys/{schoolClassId}` | `TURMA_VIEW` | `schoolClassId` (path) | Arquivo binário `.xlsx` (`sondagens.xlsx`) |
| `GET` | `/api/schoolClass/{schoolClassId}/annotations` | `TURMA_VIEW` | `SchoolClassAnnotationFilter` (`authorRole`, `authorId`) + `Pageable` | `PageResponse<SchoolClassAnnotationDTO>` |
| `GET` | `/api/schoolClass/{schoolClassId}/annotations/{annotationId}` | `TURMA_VIEW` | `schoolClassId`, `annotationId` | `SchoolClassAnnotationDTO` |
| `POST` | `/api/schoolClass/{schoolClassId}/annotations` | `TURMA_ANOTACOES_MANAGE` | `SchoolClassAnnotationForm` (`text`) | `SchoolClassAnnotationDTO` |
| `PUT` | `/api/schoolClass/{schoolClassId}/annotations/{annotationId}` | `TURMA_ANOTACOES_MANAGE` | `SchoolClassAnnotationForm` (`text`) — apenas autor | `SchoolClassAnnotationDTO` |
| `DELETE` | `/api/schoolClass/{schoolClassId}/annotations/{annotationId}` | `TURMA_ANOTACOES_MANAGE` | `schoolClassId`, `annotationId` — apenas autor | Mensagem de exclusão |

---

### F. Alunos (`/api/student`) e Portfólio / Anotações do Estudante

| Método | Rota | Permissão | Entrada | Saída Principal |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/student` | `ALUNO_MANAGE` | `StudentForm` (`name`, `registration`, `schoolClassId`, `birthDate` `dd/MM/yyyy`, `rowNumber`) | `StudentDTO` |
| `POST` | `/api/student/load` | `ALUNO_MANAGE` | `List<StudentForm>` | Lista de `StudentDTO` |
| `GET` | `/api/student` | `ALUNO_VIEW` | `StudentFilter` + `Pageable` | `PageResponse<StudentDTO>` |
| `GET` | `/api/student/{id}` | `ALUNO_VIEW` | `id` (path) | `StudentDTO` |
| `PUT` | `/api/student/{id}` | `ALUNO_MANAGE` | `id` + `StudentForm` | `StudentDTO` |
| `PATCH` | `/api/student/{id}/changeStatus` | `ALUNO_STATUS` | `id` (path) | Mensagem de ativação/desativação |
| `POST` | `/api/student/import` | `ALUNO_IMPORT` | `multipart/form-data` (`file`: `.xlsx`/`.xls`) | `StudentImportResultDTO` (`className`, `classCreated`, `created`, `updated`, `unlinked`, `ignored`) |
| `GET` | `/api/student/{id}/portfolio` | `PORTFOLIO_VIEW` | `id` (path) | `StudentPortfolioDTO` (dados cadastrais + `enrollmentHistory`) |
| `GET` | `/api/student/{id}/timeline` | `PORTFOLIO_VIEW` | `id` (path) + Query `strandId` (opcional) | `List<TimelineItemDTO>` (sondagens finalizadas + evolução + evidências assinadas) |
| `GET` | `/api/student/{id}/annotations` | `PORTFOLIO_ANOTACOES_MANAGE` | `id` (path), Query `tag` (`CONSELHO`, `PEDAGOGICA`, `RESPONSAVEIS`) + `Pageable` | `PageResponse<StudentAnnotationDTO>` |
| `POST` | `/api/student/{id}/annotations` | `PORTFOLIO_ANOTACOES_MANAGE` | `StudentAnnotationForm` (`text`, `tags`) | `201 Created` `StudentAnnotationDTO` |
| `PUT` | `/api/student/{id}/annotations/{annotationId}` | `PORTFOLIO_ANOTACOES_MANAGE` | `StudentAnnotationForm` — apenas autor | `StudentAnnotationDTO` |
| `PATCH` | `/api/student/{id}/annotations/{annotationId}/tags` | `PORTFOLIO_ANOTACOES_MANAGE` | `UpdateAnnotationTagsForm` (`tags`) | `StudentAnnotationDTO` |
| `DELETE` | `/api/student/{id}/annotations/{annotationId}` | `PORTFOLIO_ANOTACOES_MANAGE` | `id`, `annotationId` — apenas autor | Mensagem de exclusão |

---

### G. Sondagens e Sondagem Digital (`/api/survey`)

| Método | Rota | Auth / Permissão | Entrada | Saída Principal |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/survey` | `SONDAGEM_MANAGE` | `SurveyForm` (`studentId`, `activityModelId`, `applicationPeriod`, `result`, `notes`) | `SurveyDTO` |
| `GET` | `/api/survey/{id}` | **Pública** | `id` (path) | `SurveyDTO` |
| `GET` | `/api/survey` | `SONDAGEM_VIEW` | `SurveyFilter` (`result`, `isDigital`, `status`) | `List<SurveyDTO>` |
| `GET` | `/api/survey/student-surveys/{id}` | `SONDAGEM_VIEW` | `id` (studentId), `SurveyFilter` (`search`, `strandId`, `applicationPeriod`, `status`) + `Pageable` | `PageResponse<SurveyDTO>` (restrito ao aplicador autenticado) |
| `PUT` | `/api/survey/{id}` | `SONDAGEM_MANAGE` | `multipart/form-data` (`SurveyForm`: `result`, `notes`, `image`) | `SurveyDTO` (finaliza com `status = true`) |
| `DELETE` | `/api/survey/{id}` | `SONDAGEM_DELETE` | `id` (path) | Mensagem de exclusão (somente se aberta e vazia) |
| `GET` | `/api/survey/get-survey-image/{id}` | `SONDAGEM_VIEW` | `id` (path) | `ImageDTO` (`imageUrl` assinada pelo Supabase) |
| `GET` | `/api/survey/activity/{activityId}/result-options` | `SONDAGEM_VIEW` | `activityId` (path) | `List<SurveyResultOptionDTO>` (`value`, `label`, `category`) |
| `GET` | `/api/survey/result-options` | `SONDAGEM_VIEW` | Query `strandCode`, `gradeLevel` | `List<SurveyResultOptionDTO>` |
| `PATCH` | `/api/survey/{id}/startSurveyAsDigital` | `SONDAGEM_DIGITAL_MANAGE` | `id` (path) | `SurveyDTO` (`isDigital = true`) |
| `PATCH` | `/api/survey/{id}/updateResponse` | **Pública** | `{ response }` (`UpdateDigitalSurveyDTO`) | `200 OK` |
| `PATCH` | `/api/survey/{id}/closeDigitalSurvey` | `SONDAGEM_DIGITAL_MANAGE` | `id` (path) | `SurveyDTO` (`isClosed = true`) |

---

## 4.4 Códigos de Erro e Tratamento Global

O [`GlobalExceptionHandler`](../SONDSP-api/src/main/java/br/com/sondsp/controllers/GlobalExceptionHandler.java) padroniza as respostas de erro no formato [`StandardErrorDTO`](../SONDSP-api/src/main/java/br/com/sondsp/dtos/StandardErrorDTO.java):

```json
{
  "error": "Mensagem descritiva do erro"
}
```

| Exceção / Origem | Código HTTP | Descrição |
| :--- | :--- | :--- |
| `MethodArgumentNotValidException` / `ValidationException` | `400 Bad Request` | Violação de Bean Validation ou regra de negócio (ex.: nível pedagógico inválido, turma duplicada, senha fraca). |
| `SecurityFilter` / `LoginException` / `HttpStatusEntryPoint` | `401 Unauthorized` | Token ausente/expirado, credenciais inválidas ou usuário inativo. No filtro, retorna `{"message": "...", "error": "UNAUTHORIZED"}`. |
| `AccessDeniedException` / `AccessDeniedHandler` | `403 Forbidden` | Permissão insuficiente (`@PreAuthorize`) ou tentativa de editar/excluir anotação de outro autor. |
| `EntityNotFoundException` | `404 Not Found` | Recurso inexistente (usuário, aluno, turma, atividade, sondagem, função, anotação, token de reset). |
| `UserAlreadyExistsException` / conta já ativada | `409 Conflict` | E-mail ou RF já cadastrado, ou conta já ativada anteriormente. |
| Código de ativação expirado | `410 Gone` | `AccountActivationCode` expirado. |
| Rate limiting de ativação | `429 Too Many Requests` | Excesso de tentativas de validação do código de ativação por e-mail ou IP. |
| `DataAccessException` / `Exception` | `500 Internal Server Error` | Falhas inesperadas ou erro de persistência no banco. |

---

## 4.5 Dependências Externas e Integrações

### 1. Supabase Storage (`SupabaseStorageService`)
* **Upload:** `POST {SUPABASE_URL}/storage/v1/object/{SUPABASE_BUCKET}/{fileName}` com header `Authorization: Bearer {SUPABASE_KEY}` e `x-upsert: true`.
* **Leitura Segura (Signed URL):** `POST {SUPABASE_URL}/storage/v1/object/sign/{SUPABASE_BUCKET}/{filePath}` com payload `{"expiresIn": 1800, "download": "<nome_sanitizado>"}`. As URLs assinadas expiram em **1800 segundos (30 minutos)**.

### 2. Servidor SMTP + Thymeleaf
* **Ativação de Conta (`AccountActivationEmailService`):** Utiliza template [`account-activation.html`](../SONDSP-api/src/main/resources/templates/email/account-activation.html) enviando código de 6 caracteres e link `{FRONTEND_URL}/ativar-conta`.
* **Recuperação de Senha (`PasswordResetEmailService`):** Utiliza template [`password-reset.html`](../SONDSP-api/src/main/resources/templates/email/password-reset.html) enviando link `{FRONTEND_URL}/redefinir-senha?token={token}`.

### 3. Importação e Exportação Excel (Apache POI)
* **Importação (`StudentImportParser`):** Lê planilhas `.xlsx` / `.xls` com cabeçalhos até a linha 30 (`Turma`, `Ano Letivo`, `Turno/Duração`) e colunas de alunos (`Código`, `Nº`, `Nome do Aluno`, `Data Nascimento`, e opcionais `Data Inclusão Aluno Turma`, `Situação Aluno`).
* **Exportação (`SchoolClassReportRepository`):** Gera arquivos `.xlsx` com formatação oficial SME-SP, logo embutido (`resources/report/logo-sme.png`), células coloridas por hipótese/nível e legendas automáticas.
