# 5. Front-end, Rotas e Fluxos de Interface

## 5.1 Roteamento e Proteção de Acesso (`src/routes/`)

O roteador principal ([`router.tsx`](../SONDSP-frontend/src/routes/router.tsx)) separa rotas públicas e rotas protegidas sob o layout [`AppLayout`](../SONDSP-frontend/src/layouts/app-layout.tsx).

### Rotas Públicas
| Caminho | Componente | Finalidade |
| :--- | :--- | :--- |
| `/login` | `LoginPage` | Autenticação com e-mail e senha (opção de manter conectado via `refreshToken` em `localStorage` ou `sessionStorage`) |
| `/ativar-conta` | `ActivateAccountPage` | Fluxo em 2 etapas: validação de e-mail + RF + código e definição da primeira senha |
| `/esqueci-senha` | `ForgotPasswordPage` | Solicitação de e-mail de recuperação de senha |
| `/redefinir-senha` | `ResetPasswordPage` | Redefinição de senha via `?token=...` recebido por e-mail |
| `/sondagem-digital/:id` | `DigitalSurveyPage` | Interface simplificada e responsiva para o estudante responder sondagem digital no tablet/celular |

### Rotas Protegidas (Autenticadas)
* **`ProtectedRoute`:** Valida a presença e expiração do JWT (`sondsp-token`) via `jwt-decode` e hidrata o usuário chamando `GET /api/auth/me` caso `user` ainda não esteja no Zustand.
* **`RoleRoute` + `HomeRedirect` (`role-access.ts`):** Verifica se o usuário possui permissões associadas à área `admin` ou `application` (usuários com função `Administrador` têm acesso total).

| Caminho | Área | Tela / Funcionalidade |
| :--- | :--- | :--- |
| `/` | — | `HomeRedirect` (admin → `/gerenciamento/usuarios`; aplicador → primeiro item permitido ou `/app-turmas`) |
| `/gerenciamento/usuarios` | `admin` | CRUD de usuários, ativação/inativação |
| `/gerenciamento/funcoes` | `admin` | CRUD de funções e matriz de permissões por área |
| `/gerenciamento/turmas` | `admin` | CRUD de turmas e diálogo de vínculo/desvínculo de professores |
| `/gerenciamento/alunos` | `admin` | CRUD individual de alunos e importação em lote (`.xlsx`/`.xls`) |
| `/gerenciamento/modelos-atividades` | `admin` | Cadastro, visualização (Signed URL) e inativação de modelos de atividade |
| `/app-turmas` | `application` | Seleção e filtro de turmas para acompanhamento |
| `/app-turmas/turma/:id` | `application` | Detalhes da turma: painel de estudantes por eixo/período, exportação XLSX e anotações da turma |
| `/app-alunos` | `application` | Seleção de alunos por turma para acesso ao portfólio |
| `/app-alunos/portfolio/aluno/:id` | `application` | Portfólio completo: perfil, histórico de matrículas, anotações com tags e timeline de sondagens |
| `/app-sondagens` | `application` | Listagem de alunos da turma com criação (`+ Criar`) e acesso ao histórico (`Listar`) |
| `/app-sondagens/historico/aluno/:id` | `application` | Histórico paginado de sondagens, abertura/fechamento de sondagem digital, finalização e exclusão |
| `/app-mapa-classe` | `application` | Mapa de Classe com percentual de domínio, distribuição e gráficos comparativos |
| `/app-trajetorias-aprendizagem` | `application` | Matriz evolutiva de níveis por período (`Inicial` a `4º Bim` + `Atual`) |
| `/ajuda` | Geral | Central de Ajuda interativa filtrável por perfil e termo de busca |

---

## 5.2 Gerenciamento de Estado e Cliente HTTP

### 1. Estado de Autenticação (`useAuthStore` — Zustand)
* Chave do access token no `localStorage`: `sondsp-token`.
* Chave do refresh token: `refreshToken` (salva em `localStorage` ou `sessionStorage` conforme preferência de sessão).
* No `logout()`, o store remove `sondsp-token`, limpa `refreshToken` e invoca `clearSessionState()` para descartar filtros salvos na sessão.

### 2. Interceptors Axios (`src/api/axios.ts`)
* **Request Interceptor:** Injeta automaticamente `Authorization: Bearer <token>`.
* **Response Interceptor:** Ao receber `401 Unauthorized` em rotas não-auth (`/auth/login` e `/auth/refresh` são ignoradas para preservar mensagens originais de erro de login), ativa o mecanismo de fila (`isRefreshing` + `failedQueue`), solicita novo token em `POST /auth/refresh` e reexecuta todas as requisições pendentes. Se o refresh falhar, efetua `logout()`.

### 3. Cache de Dados (`TanStack Query`)
* Configurado em [`App.tsx`](../SONDSP-frontend/src/App.tsx) com `retry: 1` e `refetchOnWindowFocus: false`.
* Cada domínio possui seu hook `use-*.ts` encapsulando queries e mutações com invalidação de cache por `queryKey`.

### 4. Persistência de Filtros (`useSessionState`)
* O hook [`use-session-state.ts`](../SONDSP-frontend/src/hooks/use-session-state.ts) persiste filtros de busca/seleção no `sessionStorage` sob o prefixo `session-state:`, permitindo que o usuário navegue entre telas (ex.: `/app-sondagens` -> histórico -> retorno) mantendo a turma selecionada.

---

## 5.3 Responsividade (Desktop vs. Mobile)

As páginas de domínio adotam o padrão de **container único + apresentações separadas**:
* O hook `useIsDesktop` (em `src/hooks/use-media-query.ts`) decide entre renderizar `<*Desktop />` (usando `DataTable` e layout expandido com sidebar fixa) ou `<*Mobile />` (usando `DataCardList`, header/footer compactos e drawer lateral).
* O contexto [`ShellProvider`](../SONDSP-frontend/src/contexts/shell-provider.tsx) permite que cada página configure dinamicamente título, subtítulo e botão de retorno via `useHeader` e `useFooter`.

---

## 5.4 Fluxos Críticos de Interface

### 1. Sondagem Digital e Auto-Save (`DigitalSurveyPage`)
* O professor inicia a sondagem digital no histórico do aluno, visualiza instruções (opcionais após marcar *"Não exibir novamente"*) e recebe um modal com link copiável e **QR Code** (`QRCodeSVG` via `qrcode.react`).
* No dispositivo do estudante, [`DigitalSurveyPage`](../SONDSP-frontend/src/surveys/digital-survey/digital-survey-page.tsx) renderiza um teclado customizado (`AnswerKeyboard`): **letras** para Língua Portuguesa e **números** para Matemática.
* O hook [`useAutoSaveResponse`](../SONDSP-frontend/src/hooks/use-auto-save-response.ts) serializa o envio garantindo **no máximo uma requisição em voo por vez**, mantendo apenas a resposta mais recente na fila (`pendingRef`) e tentando reenviar automaticamente a cada 3 segundos em caso de queda de conexão.
* Quando o professor fecha a sondagem digital (`ind_fechada = true`), o teclado e o display do estudante são bloqueados com o aviso `"Sondagem finalizada!"`.

### 2. Finalização de Sondagem e Catálogo Oficial SME-SP
* O componente `FinishSurveyDialog` consulta `/api/survey/activity/{activityId}/result-options` (com fallback local em `getPedagogicalResultOptions` de `options-utils.ts`) para apresentar exatamente os códigos oficiais permitidos para o eixo e ano escolar da atividade, permite incluir observações e anexar imagem de evidência (`multipart/form-data`).

### 3. Mapa de Classe e Trajetórias
* **Mapa de Classe:** Exibe cartões com percentual de domínio esperado por atividade, tabela de distribuição por nível e gráfico comparativo (*Antes × Depois*) renderizado com **Recharts** (`evolution-comparative-card.tsx`).
* **Trajetórias de Aprendizagem:** Exibe os resultados por período com indicadores coloridos padronizados (`src/lib/survey-utils.ts`) e legenda dinâmica (`getActiveLegend`) conforme o eixo e ano escolar.

### 4. Central de Ajuda (`/ajuda`)
* Definida em [`help-center.data.ts`](../SONDSP-frontend/src/help-center/help-center.data.ts), disponibiliza guias passo a passo com capturas de tela (`src/assets/help/`) segmentados por perfil (`admin` e `professor`).

