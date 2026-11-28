# 8. Contribuição, Padrões e Histórico

## 8.1 Padrões de Código e Organização

### Back-end (`SONDSP-api`)
* **Controllers em Par Interface + Implementação:**
  * A interface (`*Controller.java`) concentra o contrato REST e as anotações OpenAPI (`@Tag`, `@Operation`, `@ApiResponse` / `@ApiResponses`) e parâmetros (`@PathVariable`, `@RequestBody`, `@ModelAttribute`, `@RequestParam`).
  * Exemplo de documentação OpenAPI nos controllers:
    ```java
    @Operation(description = "Retorna o aluno com base no ID")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "200", description = "Aluno retornado"),
        @ApiResponse(responseCode = "404", description = "Aluno não encontrado")
    })
    ```
  * A implementação (`*ControllerImpl.java`) contém o roteamento Spring (`@RestController`, `@RequestMapping`) e o controle de acesso (`@PreAuthorize`).
* **DTOs, Forms e Filters:** Implementados preferencialmente como Java `record`s imutáveis.
* **Nomenclatura de Banco de Dados (Migrations Flyway):**
  * Arquivos: `V[n]__descricao_em_snake_case.sql` em `SONDSP-api/src/main/resources/db/migration/`.
  * Tabelas e colunas em `snake_case`; tabelas associativas no formato `entidade1_x_entidade2` (ex.: `aluno_x_turma`, `funcao_x_permissao`).
  * Nomes de atributos não repetem o nome da própria tabela (ex.: em `aluno`, a PK é `id`; FKs para `aluno.id` usam `id_aluno`).
  * Outros objetos indicam seu tipo no nome:
    * Sequences: `tabela_atributo_seq` (ex.: `aluno_id_seq`);
    * Constraints: `c_<tipo>_<tabela>` (ex.: `c_pk_aluno`, `c_fk_sondagem_turma`, `c_uq_funcao_nome`, `c_ck_anotacao_aluno_texto`);
    * Triggers: `t_<nome>` (ex.: `t_log_aluno`).
  * Pare o servidor antes de criar ou editar uma migration local.

### Front-end (`SONDSP-frontend`)
* **Organização por Domínio:** Cada módulo em `src/<dominio>/` concentra seus próprios `*.types.ts`, `*.service.ts`, `use-*.ts`, schemas Zod (`*-schema.ts`) e páginas (`*-page/`).
* **Componentes Compartilhados:** Primitivos shadcn/ui em `src/components/ui/` e componentes compostos (tabelas, formulários, dialogs, shell) em `src/components/`.
* **Estilo de Código:**
  * Aspas simples, ponto e vírgula obrigatório, indentação de 2 espaços, largura máxima de 100 colunas (`.prettierrc`).
  * Sempre usar `npm run build` (`tsc -b && vite build`) e `npm run lint` antes de abrir Pull Requests.

---

## 8.2 Fluxo de Branches, Commits e Pull Requests

Conforme o guia principal do repositório ([`README.md`](../README.md)):

### Branches de Integração
* `main`: Código estável de produção.
* `homol`: Ambiente de homologação.
* `dev`: Integração contínua onde novas funcionalidades e correções são validadas em conjunto.

### Fluxo de Trabalho
1. Atualize sua branch `dev` local (`git pull origin dev`).
2. Crie uma branch de trabalho a partir de `dev` usando os prefixos:
   * `feature/nome-da-funcionalidade`
   * `fix/nome-do-bug`
   * `hotfix/nome-do-bug`
   * `refactor/nome-da-refatoracao`
3. Utilize **Conventional Commits**:
   * `feat: ...` — Nova funcionalidade
   * `fix: ...` — Correção de bug
   * `docs: ...` — Alterações de documentação
   * `style: ...` — Formatação/estilo sem alteração de comportamento
   * `refactor: ...` — Refatoração de código
   * `chore: ...` — Build, dependências ou configurações
4. Abra um **Pull Request (PR)** apontando para `dev`.
5. Solicite revisão de pelo menos um par (front-end ou back-end).
6. Após aprovação e merge, remova a branch temporária local/remota.

---

## 8.3 Registro de Evolução e Decisões Técnicas Relevantes

Abaixo estão consolidadas as principais decisões arquiteturais e marcos evolutivos observados nas migrations do banco (`V1`–`V26`) e no histórico do repositório:

| Marco / Entrega | Referência | Decisão Técnica e Impacto |
| :--- | :--- | :--- |
| **Schema Base e RBAC Inicial** | `V1`–`V7` | Criação das entidades centrais (`usuario`, `funcao`, `permissao`, `turma`, `aluno`, `atividade`, `sondagem`), adição de `status`, `ano_letivo` e conversão de `ind_digital` para `boolean`. |
| **Eixos Pedagógicos como Entidade** | `V8`–`V10` | Extração de `eixo` para tabela própria (`eixo`) e vínculo direto em `atividade.id_eixo`, removendo texto livre de matéria/eixo em `sondagem` e `atividade`. |
| **Fluxos Seguros de Senha e Ativação** | `V12`, `V14` | Introdução de tokens SHA-256 com expiração (`password_reset_token`, `account_activation_code`) e tabelas de auditoria/rate-limiting (`*_attempt`), substituindo o fluxo simples inicial. |
| **Anotações de Turma e Períodos** | `V15`–`V17` | Adição de timestamp `data` e `bimestre_aplicacao` em `sondagem` e criação de `anotacao_turma` com chave composta `(id, id_turma)`. |
| **Portfólio Longitudinal do Estudante** | `V18`–`V20`, `V22` | Criação do histórico de matrículas (`aluno_x_turma`), anotações do aluno com tags (`anotacao_aluno`, `anotacao_aluno_x_tag`), vínculo histórico de `sondagem.id_turma` e campos `data_nascimento` / `data_inclusao_turma` em `aluno`. |
| **Alinhamento Oficial SME-SP (8 Eixos)** | `V21`, PR `#95` (`d5f7c3d`, `8f599dd`) | Adição de `eixo.codigo` e criação do `SurveyPedagogicalLevelService` como fonte única de verdade para escalas (`SEA`, `PRODUCAO_TEXTO`, `LEITURA`, `ESCRITA_NUMEROS`, `SITUACOES_PROBLEMA`), eliminando inferências frágeis por nome da atividade. |
| **Importação em Lote de Alunos** | `V23`, PR `#93`, `#99` | Adição de `codigo_interno` em `turma`, parser Apache POI (`StudentImportParser`) e sincronização idempotente de matrícula/desvínculo por turma. |
| **Central de Ajuda Contextual** | PR `#100` (`c8ed869`–`cc72818`) | Implementação da tela `/ajuda` com tutoriais ilustrados filtráveis por perfil (`admin` e `professor`). |
| **Simplificação de Escopo (Remoção de Escola)** | `V24` | Remoção das tabelas `escola` e `usuario_x_escola` e da FK `turma.id_escola`, tornando a turma a unidade organizacional direta do sistema. |
| **Reestruturação Completa de RBAC** | `V25`, PR `#103` (`e26c920`) | Remoção de `permissao_x_usuario`, consolidação do catálogo de 24 permissões agrupadas por área, proteção irrevogável da função `Administrador` (`id = 1`) e inclusão automática de permissões `*_VIEW`. |
| **Agrupamento na Exportação Excel** | PR `#104` (`ccb952d`) | Introdução de `SurveySheetGroup.MATH_MAPPING`, unificando os 5 eixos de resolução de problemas matemáticos em uma única aba `"Mapeamento dos Eixos"` no `.xlsx`. |
| **Sondagem Digital (Tablet / QR Code)** | `V26`, PR `#105`, `#109`, `#111` | Adição de `permissao` `SONDAGEM_DIGITAL_MANAGE`, colunas `sondagem.resposta` e `sondagem.ind_fechada`, endpoints públicos de resposta contínua, QR Code e `useAutoSaveResponse` no front-end. |
