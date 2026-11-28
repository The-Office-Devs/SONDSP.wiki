# 6. Testes e Qualidade

## 6.1 Ferramentas e Comandos de Verificação

### Back-end (`SONDSP-api`)
```bash
cd SONDSP-api

# Executa testes automatizados (JUnit 5 via Gradle)
./gradlew test

# Compila, valida e gera o pacote .jar
./gradlew build
```

**Estado atual observado dos testes no Back-end:**
* O projeto possui a classe [`SondspApplicationTests`](../SONDSP-api/src/test/java/br/com/sondsp/SondspApplicationTests.java) com o teste de carga de contexto `@SpringBootTest contextLoads()`.
* Como o `@SpringBootTest` carrega o contexto completo da aplicação (DataSource + Flyway + JPA), a execução de `./gradlew test` requer acesso a um banco PostgreSQL válido configurado via `.env` ou variáveis de ambiente (não há perfil de testes com banco em memória H2 configurado no momento).
* O `Dockerfile` compila o artefato com `./gradlew bootJar --no-daemon -x test`.

### Front-end (`SONDSP-frontend`)
```bash
cd SONDSP-frontend

# Checagem estática de tipos TypeScript
npx tsc --noEmit

# Checagem de tipos + build de produção Vite
npm run build

# Análise estática de lint (ESLint)
npm run lint
```

**Estado atual observado da qualidade no Front-end:**
* `npx tsc --noEmit`: executa sem erros de compilação TypeScript.
* `npm run lint`: executa ESLint 10 (`js.configs.recommended`, `tseslint.configs.recommended`, `react-hooks`, `react-refresh`). Em verificação atual sobre a branch `dev`, reporta **26 erros e 3 warnings** existentes (principalmente uso de `any` em tipos auxiliares, `react-hooks/set-state-in-effect` e `react-refresh/only-export-components` em componentes shadcn/ui e dialogs).
* Não há suíte de testes unitários ou E2E (ex.: Vitest / Playwright) configurada no `package.json` atualmente.

---

## 6.2 Validações e Padrões de Qualidade no Código

* **Formatação (Front-end):** Configurada em [`.prettierrc`](../SONDSP-frontend/.prettierrc) (`semi: true`, `singleQuote: true`, `tabWidth: 2`, `trailingComma: "all"`, `printWidth: 100`).
* **Validação de Formulários (Front-end):** Schemas declarativos em **Zod** (`*-schema.ts`) integrados ao **React Hook Form** (`@hookform/resolvers`).
* **Validação de Entrada (Back-end):** Bean Validation (`jakarta.validation`) nos `Form` records (ex.: regex institucional de e-mail `@sme.prefeitura.gov.br`, RF `^\d{1,10}$`, `@ValidSchoolYear` customizado) e validação de domínio nos serviços (`SurveyPedagogicalLevelService`, `StudentImportParser`, `AccountActivationService`, `PasswordRecoveryService`).

---

## 6.3 Cenários Críticos e Critérios de Validação

Para garantir integridade pedagógica e de segurança em novas entregas ou regressões, os seguintes cenários devem ser validados:

### 1. Autenticação, Ativação e Segurança
* **Ativação em 2 etapas:** Validar código correto gera `temporaryToken` (15 min); código expirado retorna `410 Gone`; tentativa acima de 5x/e-mail ou 15x/IP em 15 min retorna `429 Too Many Requests`.
* **Recuperação de senha:** Resposta genérica `200 OK` mesmo para e-mail inexistente; senha forte obrigatória (`>= 8` chars, maiúscula, minúscula, dígito); token de uso único invalidado após redefinição.
* **Sessão e Refresh Token:** Usuário inativado (`status = false`) deve ser bloqueado imediatamente no `SecurityFilter` (`401`) mesmo com JWT ainda dentro do prazo de 2 horas.
* **RBAC:** Verificar que endpoints administrativos retornam `403 Forbidden` para usuários sem a devida permissão e que a função `Administrador` não pode ser editada ou excluída.

### 2. Matriz Pedagógica e Sondagens
* **Validação estrita SME-SP (`SurveyPedagogicalLevelService`):**
  * `ESCRITA` (1º Ano) aceita apenas `PS`, `SSVC`, `SCVC`, `SA`, `A`.
  * `ESCRITA` (2º/3º Ano) aceita `NIVEL_01`..`NIVEL_04` e hipóteses excepcionais `PS`..`SA`.
  * `LEITURA` aceita apenas `NAO_RESPONDEU`, `INADEQUADA`, `ADEQUADA`.
  * `ESCRITA_NUMEROS` aceita apenas `NIVEL_01`..`NIVEL_05`.
  * Eixos de situações-problema aceitam apenas `ERROU`, `ACERTOU_PARCIALMENTE`, `ACERTOU`.
* **Bloqueio de duplicidade:** Não permitir abrir duas sondagens em aberto para o mesmo aluno e mesma atividade.
* **Exclusão segura:** Impedir exclusão de sondagem finalizada, com resultado ou com imagem anexada.

### 3. Sondagem Digital
* **Auto-save sequencial:** Digitação rápida no tablet não pode sobrescrever uma resposta mais nova com uma resposta antiga (`useAutoSaveResponse`).
* **Bloqueio pós-fechamento:** Após `PATCH /api/survey/{id}/closeDigitalSurvey`, chamadas a `updateResponse` devem falhar e a UI do aluno deve exibir estado travado.

### 4. Importação em Lote e Exportação de Relatórios
* **Importação Excel (`POST /api/student/import`):** Planilhas sem cabeçalhos obrigatórios, com datas futuras, matrículas duplicadas ou números de chamada repetidos devem retornar `400 Bad Request` listando até 10 erros por linha; alunos ausentes na planilha devem ser desvinculados da turma.
* **Exportação XLSX (`GET /api/schoolClass/report/school-class-surveys/{id}`):** Verificar geração correta da aba agrupada **"Mapeamento dos Eixos"**, cores da legenda e ordenação por número de chamada/nome.

### 5. Portfólio e Anotações
* **Evolução longitudinal:** Confirmar ordenação cronológica (`Ano Letivo -> Período -> Data -> ID`) e cálculo neutro da evolução apenas entre sondagens do mesmo eixo.
* **Autoria:** Usuário B não pode editar texto ou excluir anotação criada pelo Usuário A (`403 Forbidden`), mas pode alternar tags da anotação no portfólio do aluno.
