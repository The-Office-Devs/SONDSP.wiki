# 7. Deploy, Operação e Manutenção

## 7.1 Processo de Publicação (Build e Empacotamento)

### Back-end (`SONDSP-api`) — Container Docker / Render
O deploy do back-end é orientado a container Docker multi-stage definido em [`SONDSP-api/Dockerfile`](../SONDSP-api/Dockerfile):

1. **Estágio de Build (`builder`):**
   * Imagem base: `eclipse-temurin:21-jdk-alpine`.
   * Normaliza quebras de linha e permissão do `gradlew`, baixa dependências em cache e executa `./gradlew bootJar --no-daemon -x test`.
2. **Estágio de Execução (Runtime):**
   * Imagem leve: `eclipse-temurin:21-jre-alpine`.
   * Executa com usuário não-root (`spring:spring`).
   * Expõe a porta `8081` (ou a porta injetada dinamicamente via variável `PORT` pela plataforma de hospedagem, como o Render).
   * Parâmetros JVM configurados para ambientes com limite de **512 MB de RAM** (ex.: plano gratuito do Render):
     ```text
     JAVA_OPTS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError"
     ```

### Front-end (`SONDSP-frontend`) — Build Estático SPA
```bash
cd SONDSP-frontend
npm ci
npm run build
```
* Gera os artefatos estáticos otimizados na pasta `SONDSP-frontend/dist/`.
* Por ser uma SPA com `createBrowserRouter` (History API), o servidor de hospedagem estática (Vercel, Netlify, Nginx, Render Static Site, etc.) **deve redirecionar todas as rotas desconhecidas (`/*`) para `/index.html`** com status `200`, evitando `404` ao recarregar rotas como `/app-turmas` ou `/sondagem-digital/10`.
* A variável `VITE_API_BASE_URL` é embutida em **tempo de build** pelo Vite; portanto, alterações na URL da API exigem um novo `npm run build`.

---

## 7.2 Ambientes

O repositório organiza o ciclo de entrega em três perfis/ambientes principais de branches:

| Ambiente | Branch Git | Finalidade | Observações de Configuração |
| :--- | :--- | :--- | :--- |
| **Desenvolvimento Local** | `feature/*`, `fix/*`, `dev` | Desenvolvimento e testes integrados | Back-end via `./gradlew bootRun` com `.env` local (Mailtrap para SMTP); Front-end em `http://localhost:5173`. `application-dev.yaml` está presente em `resources/`. |
| **Homologação** | `homol` | Validação pré-produção e aceite funcional | Aponta para instância/banco de homologação e domínio correspondente em `FRONTEND_URL` / `VITE_API_BASE_URL`. |
| **Produção** | `main` | Ambiente produtivo estável | Exige `JWT_SECRET` forte dedicado, SMTP produtivo, pooler IPv4 do Supabase (`DB_URL`) e `FRONTEND_URL` restrita aos domínios oficiais. |

> **Pool de Conexões (HikariCP):** Configurado em `application.yaml` com `maximumPoolSize: 6`, `maxLifeTime: 600000` (10 min) e `idle-timeout: 20000` (20 s) — dimensionado para não esgotar conexões em planos gerenciados/pooler do Supabase.

---

## 7.3 Monitoramento, Logs e Auditoria

### Logs da Aplicação
* O back-end utiliza **SLF4J / Logback** (padrão Spring Boot) direcionado para `stdout` (capturado pelo provedor de container, ex.: Render Logs).
* Classes com logs explícitos: `TokenService` (falhas de validação JWT), `SchoolClassService` e `SchoolClassReportRepository` (alertas de geração de relatório Excel e períodos não reconhecidos), `StudentTimelineService` (falhas ao gerar Signed URL no Supabase).

### Segurança em Respostas de Erro
Em `application.yaml`:
```yaml
spring:
  web:
    error:
      include-message: never
      include-stacktrace: never
      whitelabel:
        enabled: false
      include-exception: false
```
Isso impede vazamento de stacktraces internos ou detalhes sensíveis para o cliente final.

### Tabelas de Auditoria de Segurança
* `account_activation_attempt`: registra `email_hash`, `request_ip`, `attempted_at`, `outcome` e `reason` para auditoria e rate limiting da ativação de contas.
* `password_recovery_attempt`: registra tentativas de recuperação e rejeições de reset de senha.

### Observabilidade (Lacuna Atual)
* Atualmente, o `build.gradle` **não inclui** `spring-boot-starter-actuator`. Caso seja necessário expor healthchecks dedicados (`/actuator/health`) para balanceadores/orquestradores, recomenda-se adicioná-lo explicitamente em entregas futuras.

---

## 7.4 Backup e Manutenção

1. **Banco de Dados (PostgreSQL / Supabase):**
   * Realizar backups lógicos periódicos (`pg_dump`) ou habilitar snapshots/PITR diretamente no painel do Supabase antes de aplicar novas migrations em produção.
   * Nunca editar manualmente arquivos de migration já aplicados em produção; qualquer ajuste de schema exige uma nova migration `V<proximo>__descricao.sql` em `SONDSP-api/src/main/resources/db/migration/`.
2. **Arquivos no Supabase Storage:**
   * Os caminhos das imagens ficam salvos em `atividade.imagem_ref` e `sondagem.imagem_sondagem`. O bucket deve permanecer **privado**, sendo o acesso controlado apenas via Signed URLs temporárias (`1800s`) geradas pela API.
   * Manter política de backup/replicação do bucket no Supabase, pois a exclusão física do arquivo no storage não é revertida pelo rollback do banco.
3. **Rotação de Segredos:**
   * Ao rotacionar `JWT_SECRET`, todos os access tokens e refresh tokens ativos são invalidados e os usuários precisarão efetuar novo login.
   * Ao alterar `SUPABASE_KEY`, reiniciar o serviço da API para recarregar as propriedades.

---

## 7.5 Resolução de Problemas Comuns (Troubleshooting)

| Sintoma | Causa Provável | Solução |
| :--- | :--- | :--- |
| **Erro de CORS no navegador ao acessar a API** | `FRONTEND_URL` no back-end não contém a origem exata do front-end (ex.: barra final `/` ou protocolo `http` vs `https` divergente) | Configurar `FRONTEND_URL` no `.env`/ambiente da API com a origem exata (múltiplas origens separadas por vírgula). |
| **Falha de conexão com PostgreSQL no Render (`Network is unreachable` / IPv6)** | URL direta do Supabase resolve para IPv6, enquanto o container Render usa IPv4 | Utilizar a URL do **Session/Transaction Pooler IPv4 do Supabase** na porta `5432` com usuário no formato `postgres.<project-ref>` (conforme documentado no `.env.example`). |
| **Erro do Flyway na inicialização (`Validate failed` / checksum mismatch)** | Uma migration já aplicada foi alterada ou interrompida no meio | Parar a API antes de criar/alterar migrations; em dev, corrigir o histórico ou executar `flyway repair`; em produção, nunca alterar migration já executada. |
| **Imagem da atividade ou evidência não carrega (`GenericImageException` / URL expirada)** | `SUPABASE_URL`, `SUPABASE_KEY` ou `SUPABASE_BUCKET` incorretos, ou URL assinada expirou após 30 min | Conferir variáveis do Supabase e recarregar a imagem via endpoint `/get-activity-image/{id}`, `/get-survey-image/{id}` ou `/timeline`. |
| **E-mails de ativação ou recuperação não chegam** | Credenciais SMTP inválidas, `MAIL_FROM` rejeitado pelo provedor ou limite de rate limiting atingido | Validar `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM` e verificar logs/caixa Mailtrap (ou tabela `*_attempt`). |
| **HTTP `429 Too Many Requests` na ativação de conta** | Mais de 5 tentativas por e-mail ou 15 por IP em 15 minutos | Aguardar 15 minutos antes de tentar validar o código novamente ou solicitar novo código se expirado. |
| **Erro na importação de alunos (`Cabeçalho não encontrado` ou erro por linha)** | Planilha fora do layout esperado (metadados `Turma`, `Ano Letivo`, `Turno/Duração` ausentes nas primeiras 30 linhas ou colunas obrigatórias faltando) | Garantir formato `.xlsx`/`.xls` com `Turma` no padrão `CODIGO - NOME`, datas no formato válido e matrículas/números de chamada únicos. |
| **`404` ao atualizar página do front-end (ex.: `/app-turmas`) em produção** | Servidor estático não configurado para fallback de SPA | Configurar rewrite rule redirecionando todas as rotas para `/index.html`. |
| **Login falha com `401` após cadastro de usuário** | Usuário ainda não completou o fluxo de ativação de conta (`status = false`, `senha = null`) | Concluir a ativação em `/ativar-conta` usando o código enviado por e-mail. |

