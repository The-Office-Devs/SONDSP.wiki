# 1. Visão Geral, Público e Regras de Negócio

## 1.1 Objetivo do Sistema

O **SONDSP (Sondagem Educacional em São Paulo)** é uma plataforma web responsiva desenvolvida para apoiar o **Ciclo de Alfabetização (1º ao 3º ano do Ensino Fundamental I)** no acompanhamento diagnóstico e formativo da aprendizagem dos estudantes em **Língua Portuguesa** e **Matemática**.

O sistema centraliza:
* O gerenciamento de usuários, funções e permissões granulares (RBAC);
* O cadastro e a importação em lote de turmas e estudantes via planilhas escolares;
* O catálogo de modelos de atividades diagnósticas alinhadas aos **8 eixos pedagógicos oficiais da SME-SP**;
* A aplicação de sondagens (presenciais com upload de evidência ou **sondagens digitais** respondidas pelo aluno em dispositivo móvel/tablet);
* A consolidação analítica em **Mapas de Classe**, **Trajetórias de Aprendizagem**, **Portfólio Longitudinal do Estudante** e **Exportação de Relatórios em Excel (`.xlsx`)**.

---

## 1.2 Problema Resolvido

Na rotina escolar do Ciclo de Alfabetização, o registro e acompanhamento das sondagens frequentemente dependem de planilhas isoladas, anotações em papel e consolidações manuais por bimestre, o que dificulta:
1. A visualização contínua da trajetória de cada criança ao longo dos bimestres e anos letivos;
2. A padronização das escalas avaliativas oficiais definidas pela Secretaria Municipal de Educação de São Paulo (SME-SP / COPED / DIEFEM);
3. O compartilhamento organizado de evidências digitalizadas (fotos/arquivos das produções dos alunos) e anotações de conselho de classe entre professores e coordenação;
4. A geração ágil de mapas de classe, gráficos comparativos e planilhas oficiais por turma.

O SONDSP resolve esses gargalos oferecendo uma fonte única, padronizada e auditável para toda a equipe pedagógica.

---

## 1.3 Público-Alvo e Perfis de Usuários

O acesso à aplicação é controlado por **Funções (`funcao`)** associadas a um conjunto de **Permissões (`permissao`)**.

| Perfil / Papel | Área Principal | Responsabilidades no Sistema |
| :--- | :--- | :--- |
| **Administrador** | Administração e Aplicação | Possui a função protegida `Administrador` com todas as permissões do sistema (irrevogáveis). Gerencia usuários, funções/permissões, turmas, vínculos docente-turma, alunos (individual e em lote) e modelos de atividades. Também pode acessar toda a área pedagógica. |
| **Coordenador Pedagógico / POA** | Aplicação (e gestão conforme permissões) | Acompanha turmas, consulta Mapas de Classe, Trajetórias de Aprendizagem, Portfólios de Alunos, gerencia anotações pedagógicas/conselho e exporta relatórios. |
| **Professor / Professor Substituto** | Aplicação | Acessa as turmas vinculadas, aplica e finaliza sondagens (tradicionais ou digitais), envia evidências fotográficas, consulta o histórico e portfólio dos estudantes e registra anotações. |
| **Estudante (uso assistido)** | Tela Pública de Sondagem Digital | Não possui login no sistema. Acessa exclusivamente a URL ou QR Code de uma sondagem digital aberta (`/sondagem-digital/:id`) em tablet ou celular para digitar sua resposta no teclado adaptado. |

> **Nota:** Além dos perfis padrão, o administrador pode criar funções customizadas (ex.: *Professor Auxiliar*, *Secretaria*) selecionando permissões granulares por área.

---

## 1.4 Glossário de Termos do Domínio

| Termo | Significado no Contexto do SONDSP |
| :--- | :--- |
| **Sondagem** | Avaliação diagnóstica e formativa aplicada ao estudante em um período letivo específico, vinculada a um modelo de atividade e a um eixo pedagógico. |
| **Sondagem Aberta vs. Finalizada** | Na base (`sondagem.status`), `false` indica sondagem **em aberto** (pode receber respostas digitais, ser finalizada ou excluída se sem resultado/evidência); `true` indica sondagem **finalizada** (resultado oficial consolidado, entra em relatórios, trajetórias e portfólio). |
| **Sondagem Digital** | Modalidade em que o professor inicia a sondagem em modo digital (`ind_digital = true`), gerando link e QR Code para o estudante digitar a resposta em dispositivo móvel com salvamento automático (`resposta`), até o professor travá-la (`ind_fechada = true`) e depois atribuir o resultado pedagógico oficial. |
| **RF (Registro Funcional)** | Identificador funcional numérico (até 10 dígitos) do servidor/usuário no sistema (`usuario.matricula`). |
| **Eixo (`eixo` / `Strand`)** | Unidade temática oficial da matriz curricular de Língua Portuguesa ou Matemática (8 eixos oficiais com código canônico). |
| **Modelo de Atividade (`atividade`)** | Instrumento avaliativo cadastrado pela administração, associado a um eixo, ano escolar (`1° Ano`–`3° Ano`), bimestre e arquivo de referência opcional (imagem/PDF). |
| **Período de Aplicação** | Momento avaliativo oficial do ano letivo: `Inicial`, `1° Bimestre`, `2° Bimestre`, `3° Bimestre` ou `4° Bimestre`. |
| **SEA** | Sistema de Escrita Alfabética — hipóteses de escrita (`PS`, `SSVC`, `SCVC`, `SA`, `A`). |
| **SND** | Sistema de Numeração Decimal — avaliado pelo ditado de números (`NIVEL_01` a `NIVEL_05`). |
| **Portfólio do Aluno** | Visão consolidada do estudante contendo dados cadastrais, histórico de matrículas, linha do tempo longitudinal de sondagens com evidências e anotações da equipe. |
| **Mapa de Classe** | Painel analítico da turma por eixo e período com percentual de domínio por atividade, distribuição de níveis e comparativo evolutivo (*Antes × Depois*). |
| **Trajetória de Aprendizagem** | Matriz tabular dos alunos da turma exibindo o nível atingido em cada período (`Inicial` a `4º Bim`) e o nível atual para um eixo selecionado. |
| **Tags de Anotação** | Classificadores de anotações individuais do aluno: `CONSELHO`, `PEDAGOGICA` e `RESPONSAVEIS`. |

---

## 1.5 Principais Regras de Negócio

### A. Usuários, E-mail Institucional e Ativação de Conta
1. **Domínio Institucional Obrigatório:** O e-mail do usuário nos formulários de cadastro, atualização, ativação e reenvio deve seguir o padrão `^[a-z0-9._]+@sme\.prefeitura\.gov\.br$` (case-insensitive, normalizado para minúsculas).
2. **Registro Funcional (RF) Único:** A matrícula/RF do usuário deve conter de 1 a 10 dígitos numéricos (`^\d{1,10}$`) e ser única no sistema, assim como o e-mail.
3. **Ativação em Primeiro Acesso:**
   * Todo usuário cadastrado pela administração inicia com `status = false` e `senha = null`.
   * O sistema gera um código alfanumérico seguro de **6 caracteres** (alfabeto sem caracteres ambíguos: `23456789ABCDEFGHJKLMNPQRSTUVWXYZ`), armazena apenas seu hash **SHA-256** na tabela `account_activation_code` com validade padrão de **3 dias** (`ACCOUNT_ACTIVATION_EXPIRATION_DAYS`), e envia e-mail HTML com o código.
   * Na ativação, o usuário valida `email + registration + code`, recebe um **token JWT temporário** válido por **15 minutos** (`purpose = ACCOUNT_ACTIVATION`) e define uma senha forte (`>= 8` caracteres, contendo letra maiúscula, minúscula e dígito).
   * Rate limiting: até **5 tentativas por e-mail** e **15 por IP** em janela de 15 minutos na validação; até **3 por e-mail** e **10 por IP** no reenvio.
4. **Recuperação de Senha:**
   * Gera token aleatório de 32 bytes em hexadecimal, armazenado em hash SHA-256 (`password_reset_token`) com validade padrão de **15 minutos** (`PASSWORD_RESET_EXPIRATION_MINUTES`).
   * Rate limiting: **3 tentativas por e-mail** e **10 por IP** em 15 minutos. Respostas ao solicitante são sempre genéricas para evitar enumeração de contas.
5. **Status do Usuário:** Um usuário sem senha cadastrada (primeiro acesso pendente) não pode ser ativado manualmente via `changeStatus`. Usuários inativos (`status = false`) têm login e tokens bloqueados pelo `SecurityFilter`.

### B. Funções, Permissões (RBAC) e Proteção de Administrador
1. **Função `Administrador` Irrevogável:** A função com nome exato `Administrador` não pode ser editada nem excluída (`RolesService`).
2. **Garantia Automática de Permissão de Visualização:** Ao criar ou atualizar uma função, para cada permissão atribuída, o sistema verifica a área correspondente e garante automaticamente a inclusão da permissão `*_VIEW` daquela área (`ensureViewPermissions`).
3. **Sem Permissões Diretas por Usuário:** Desde a migration `V25`, permissões são vinculadas exclusivamente a `funcao` (`funcao_x_permissao`), não mais diretamente ao usuário.

### C. Turmas, Vínculos e Estudantes
1. **Unicidade de Turma:** Não é permitido cadastrar ou editar turma duplicando a combinação `(nome, ano_escolar, ano_letivo, turno)`.
2. **Ano Letivo Válido:** Validado por `@ValidSchoolYear` (`SchoolYearValidator`): deve estar entre `2000` e o ano corrente (`Year.now().getValue()`).
3. **Inativação de Turma:** Uma turma **não pode ser inativada** se possuir alunos ativos vinculados (`SCHOOL_CLASS_CANNOT_INACTIVATE`).
4. **Regras de Estudante e Chamada:**
   * A matrícula (`registration`) é única.
   * Se o aluno estiver vinculado a uma turma, o número de chamada (`rowNumber`) é obrigatório e não pode colidir com outro aluno na mesma turma. Se não houver turma, `rowNumber` não pode ser informado.
   * Um aluno inativo não pode ser reativado se sua turma estiver inativa.
   * A data de nascimento (`dd/MM/yyyy`) não pode ser futura.
5. **Importação em Lote de Alunos (`.xlsx` / `.xls`):**
   * O parser (`StudentImportParser`) lê metadados do cabeçalho da planilha: `Turma` (formato `CODIGO - NOME`), `Ano Letivo` e `Turno/Duração` (normalizando horários como `"Integral 07:00h"` para `"Integral"`).
   * Localiza a turma por `codigo_interno` (ou faz fallback por nome/ano/turno sem código interno, atribuindo-o, ou cria a turma automaticamente como ativa). Se a turma existir e estiver inativa, aborta.
   * Sincronização completa da turma: alunos atualmente vinculados à turma que **não** constam na planilha são desvinculados (`id_turma = null`, `num_chamada = null`, `data_inclusao_turma = null`); alunos com `Situação Aluno` diferente de `ATIVO` são contabilizados como ignorados; os demais são criados ou atualizados pela matrícula e vinculados à turma.

### D. Matriz Pedagógica Oficial (SME-SP) e Sondagens
O serviço `SurveyPedagogicalLevelService` é a fonte única de verdade para escalas e validação de resultados, com base nos 8 códigos fixos da tabela `eixo` (sem depender do texto livre do nome da atividade):

| Código do Eixo (`eixo.codigo`) | Ano Escolar | `EvaluationType` | Valores Oficiais Permitidos | Meta Esperada (`isExpectedLevel`) |
| :--- | :--- | :--- | :--- | :--- |
| `ESCRITA` | `1° Ano` (ou geral) | `ESCRITA_SEA` | `PS`, `SSVC`, `SCVC`, `SA`, `A` | `A` |
| `ESCRITA` | `2° Ano` / `3° Ano` | `PRODUCAO_TEXTO` | `NIVEL_01`..`NIVEL_04` + excepcionais `PS`, `SSVC`, `SCVC`, `SA` | `NIVEL_04` |
| `LEITURA` | `1°` a `3° Ano` | `LEITURA` | `NAO_RESPONDEU`, `INADEQUADA`, `ADEQUADA` | `ADEQUADA` |
| `ESCRITA_NUMEROS` | `1°` a `3° Ano` | `ESCRITA_NUMEROS` | `NIVEL_01`..`NIVEL_05` | `NIVEL_05` |
| `NUMEROS_PROBLEMAS`, `ALGEBRA`, `GEOMETRIA`, `GRANDEZAS_MEDIDAS`, `PROBABILIDADE_ESTATISTICA` | `1°` a `3° Ano` | `SITUACOES_PROBLEMA` | `ERROU`, `ACERTOU_PARCIALMENTE`, `ACERTOU` | `ACERTOU` |

Regras operacionais da Sondagem:
1. **Unicidade de Sondagem Aberta:** Um aluno não pode ter duas sondagens **em aberto** (`status = false`) para o mesmo modelo de atividade simultaneamente.
2. **Restrição por Aplicador na Listagem:** `GET /api/survey/student-surveys/{id}` filtra as sondagens pelo aplicador autenticado (`administrator.id`).
3. **Exclusão Segura:** Uma sondagem só pode ser excluída (`DELETE /api/survey/{id}`) se ainda estiver em aberto (`status = false`), sem imagem enviada e sem resultado lançado.
4. **Sondagem Digital:**
   * Só pode ser iniciada digitalmente (`startSurveyAsDigital`) se não estiver finalizada (`status = false`) nem fechada (`isClosed = false`).
   * Enquanto aberta e digital (`isDigital = true`, `isClosed = false`, `status = false`), o endpoint público `PATCH /api/survey/{id}/updateResponse` atualiza continuamente o campo `resposta`.
   * Ao ser fechada pelo professor (`closeDigitalSurvey`), `isClosed` torna-se `true` e o dispositivo do aluno trava a edição. Em seguida, o professor finaliza a sondagem (`PUT /api/survey/{id}`) informando o nível pedagógico oficial, observações e evidência opcional.

### E. Portfólio, Timeline Longitudinal e Anotações
1. **Timeline Neutra:** As sondagens finalizadas (`status = true`) são ordenadas cronologicamente por `Ano Letivo -> Ordem do Bimestre (Inicial..4º) -> Data -> ID` para calcular a evolução dentro do mesmo eixo (`PRIMEIRO_REGISTRO`, `MANTIDO`, `ALTERADO` com texto neutro como `"PS → SSVC"` ou `"Alfabética mantido"`), e retornadas em ordem decrescente (mais recente no topo).
2. **Autoria de Anotações:** Tanto em `anotacao_turma` quanto em `anotacao_aluno`, a edição de texto e a exclusão são permitidas **exclusivamente ao autor original** (HTTP `403` para terceiros). Porém, em `anotacao_aluno`, a atualização rápida de tags (`CONSELHO`, `PEDAGOGICA`, `RESPONSAVEIS`) é aberta a qualquer membro autenticado com permissão `PORTFOLIO_ANOTACOES_MANAGE`.

### F. Exportação de Relatório Excel (`.xlsx`)
* O endpoint `/api/schoolClass/report/school-class-surveys/{schoolClassId}` gera uma planilha formatada via Apache POI (`SchoolClassReportRepository`) com logo da SME-SP, legendas dinâmicas com cores pedagógicas (`SurveyReportLegend`) e abas por eixo.
* Os 5 eixos de Resolução de Problemas de Matemática (`NUMEROS_PROBLEMAS`, `ALGEBRA`, `PROBABILIDADE_ESTATISTICA`, `GEOMETRIA`, `GRANDEZAS_MEDIDAS`) são consolidados automaticamente em uma única aba chamada **"Mapeamento dos Eixos"** (`SurveySheetGroup.MATH_MAPPING`).

