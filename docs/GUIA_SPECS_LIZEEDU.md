# Guia de Criação de Specs, Implementação e Troubleshooting (`lizeedu`)

> **Como usar:** Ao iniciar uma nova OpenSpec (`/openspec-propose`, `/openspec-new-change`, `/openspec-explore`) neste workspace, peça para o agente ler este guia **antes** de propor mudanças, junto com `AGENTS.md` e `docs/problemas-e-solucoes.md` do repositório principal (`lizeedu`).
>
> Este documento consolida aprendizados práticos das tasks `CU-86ak8t23v` e `CU-86ak8vemv` para evitar retrabalho em revisão, omissão de telas ativas, edição de arquivos mortos e erros recorrentes de ambiente local.

---

## 1. Descoberta de Escopo: Cobrir Todos os Fluxos Ativos (e Ignorar Código Morto)

Antes de fechar `proposal.md`, `design.md` e `tasks.md`, **sempre rastreie nas `views.py` e `urls.py` quais templates e endpoints são realmente servidos em produção**. Nunca confie apenas no nome do arquivo ou em busca simples de templates.

### 1.1 Mapa dos 6 Fluxos Ativos de Diagramação e Impressão (`ExamPrintConfig`)

Sempre que uma feature alterar configurações de impressão, layout de prova, cabeçalho, fonte, espaçamento ou exibição de questão, avalie impacto nos **6 fluxos ativos** abaixo:

| # | Fluxo Ativo | Frontend / Templates | Backend / APIs / Tasks | Observações Críticas |
|---|---|---|---|---|
| 1 | **Padrões de Impressão (CRUD)** | `fiscallizeon/clients/templates/clients/print_defaults_create_update.html` + `fiscallizeon/exams/templates/dashboard/exams/v2/exam_configs_form.html` | `fiscallizeon/clients/api/print_configs.py` (`ExamPrintConfigViewSet`) | Inicializar campo no state Vue do CRUD; `ModelSerializer` com camelCase automático. |
| 2 | **Diagramar Caderno (Nova Experiência)** | `fiscallizeon/exams/templates/dashboard/exams/v2/exam_print_new.html` + componentes em `fiscallizeon/exams/components/diagram/diagram_layout/` (`diagram_layout_edit.html`, `diagram_layout_font.html`, `diagram_layout_list.js`, etc.) | `ExamPrintV2View` (`fiscallizeon/exams/views/exams.py`), `ExamPrintConfigUpdateApi` e `ExamPdfPreviewApi` (`fiscallizeon/exams/apis.py`) | Ativado por `user.client_has_new_diagram_experience == True`. Atualiza preview via `PATCH` + `GET pdf-preview`. |
| 3 | **Diagramar Caderno (Experiência Legada)** | `fiscallizeon/exams/templates/dashboard/exams/v2/exam_print.html` + `exam_configs_form.html` | `ExamPrintV2View`, `ExamPrintConfigUpdateApi`, `ExamPdfPreviewApi` | Ativado por `user.client_has_new_diagram_experience == False`. Usa Vue 2 (`examPrintConfigObject`) + `PATCH`. |
| 4 | **Imprimir Caderno (Avulso)** | `fiscallizeon/exams/templates/dashboard/exams/exam_list_new.html` + `fiscallizeon/exams/templates/dashboard/exams/includes/exam/print/modal_print.html` | `ExamPrintView` (`fiscallizeon/exams/views/exams.py`) | Submissão GET via form no modal + state Vue em `exam_list_new.html`. |
| 5 | **Malotes de Aplicações** | `fiscallizeon/applications/templates/dashboard/applications/application_list_new.html` + `exam_configs_form.html` | `fiscallizeon/applications/api/exams_bag.py`, `fiscallizeon/omr/mockup_utils.py` (`print_mockup_exam`) | Atenção: `application_list_new.html` inclui `exam_configs_form.html` com `only_presets=True` e possui fluxo unitário e em lote (`selectedToManyBags`). |
| 6 | **Malotes de Ensalamento (Distribuição)** | `fiscallizeon/distribution/templates/distribution/distribution_list.html` + `modal_print.html` | `fiscallizeon/distribution/api/exams_bag.py`, `distribution/tasks/export_exams_bag.py`, `fiscallizeon/omr/mockup_utils.py` | Quando `useCustomParams == 0`, usa `Exam.get_filters_to_print()`; quando customizado, envia `exam_params` JSON. |

### 1.2 Arquivos Legados em Desuso (NÃO Alterar)

Conferido diretamente nas views (`fiscallizeon/applications/views.py` e `fiscallizeon/exams/views/exams.py`):
- `fiscallizeon/applications/templates/dashboard/applications/application_list.html` → substituído por `application_list_new.html` (`views.py:375`).
- `fiscallizeon/exams/templates/dashboard/exams/v2/exam_print_old.html` → substituído por `v2/exam_print_new.html` e `v2/exam_print.html` (`ExamPrintV2View`, `views.py:4917-4919`).
- `fiscallizeon/exams/templates/dashboard/exams/reviews.html` → não participa do fluxo de impressão.

> [!IMPORTANT]
> Se um `grep` encontrar um arquivo legado parecido com o ativo, confirme primeiro em `views.py` e `urls.py` se ele ainda é renderizado antes de incluí-lo na spec. Alterar arquivo morto gera ruído na revisão do PR (armadilha vista na `CU-86ak8t23v`).

### 1.3 Separação de Escopo (Não-Objetivos Obrigatórios)

Deixe explícito em **Não-objetivos** da `proposal.md`:
- **Prova online / App do aluno (`/api/v3/`, `lize-student`):** não tocar quando a demanda for de impressão/diagramação.
- **Migração de shell:** não migrar telas legadas (`print_defaults_create_update.html`, `v2/exam_print.html`, `modal_print.html`) para `redesign/base_component.html` em ajustes incrementais.
- **`ExamHomeworkPrintView`:** só entra se a task mencionar lista de exercícios / homework explicitamente.
- **Controles extras não pedidos na task:** ex.: em `CU-86ak8vemv`, a task pediu **apenas** tamanho de fonte independente para alternativas — não criar seletor de tipo de fonte independente sem solicitação explícita.

---

## 2. UI, Design e Reatividade Frontend (Armadilhas Recorrentes)

### 2.1 Inspecionar Accordions e Componentes Já Existentes Antes de Criar Mockup

Antes de desenhar referência HTML ou definir onde um controle novo entra no Diagramar novo, leia `fiscallizeon/exams/components/diagram/diagram_layout/diagram_layout_edit.html` e confira os accordions existentes:
- `Estrutura` (`diagram_layout_structure`)
- `Espaçamentos e Margens` (`diagram_layout_spacing`)
- `Fonte` (`diagram_layout_font`)
- `Exibição de informações` (`diagram_layout_info`)
- `Presets do cabeçalho da questão` (`diagram_layout_question_header`)
- `Layout de alternativas` (`diagram_layout_alternatives`)
- `Impressão` (`diagram_layout_print`)
- `Aplicação em massa` (`diagram_layout_apply`)

Avalie com o usuário se o campo pertence a um accordion existente (ex.: tipografia em `Fonte` vs estilo visual de alternativas em `Layout de alternativas`).

### 2.2 Diagramação Antiga (`v2/exam_print.html`): Botões Radio e Estado do Botão "Salvar"

> **Lição direta da `CU-86ak8t23v`:** O botão **Salvar** na diagramação legada (`v2/exam_print.html`) só é habilitado quando `handleExamPrintConfigEditStatus()` é disparado pelo `@change` do `<form v-show="kind === 'general'">`.

- Ao adicionar botões de opção em `exam_configs_form.html` usando `<label class="btn ...">`, **inclua `<input type="radio">` real dentro do `<label>`** (não use apenas `@click` no `<label>`), senão o evento `@change` do `<form>` não dispara e o usuário não consegue clicar em **Salvar**.
- Garanta também em `v2/exam_print.html`:
  1. Inicializar o campo em `examPrintConfigObject` (lendo de `{{ object.exam_print_config.<campo>|... }}`).
  2. Enviar o campo no body do `PATCH` em `handleSubmitExamPrintConfig()`.

### 2.3 Diagramação Nova (Alpine.js): `x-model.number`, `sectionFieldsMap` e `min` HTML

- **Limpeza de input apagado:** No Alpine.js, apagar um `<input type="number" x-model.number="...">` transforma o valor em `""` ou `NaN`. Trate no `@input` e sanitize antes do `PATCH` em `diagram_layout_list.js` convertendo `""` / `undefined` / `NaN` para `null`.
- **Bolinha laranja de seção modificada (`modifiedSections`):** Inclua o novo campo no array correspondente em `sectionFieldsMap` dentro de `diagram_layout_list.js` (ex.: `sectionFieldsMap.font`), e faça fallback seguro em `applyRemotePrintConfig()` caso o JSON remoto não traga a chave.
- **Sem `min="8"` no `<input>` de fonte do Diagramar:** `ExamPrintConfig` aceita códigos enum `0–7` quando um Padrão de Impressão é aplicado ao caderno (`0 = SIZE_12`, `5 = SIZE_8`, `7 = SIZE_11`, etc.). Colocar `min="8"` no HTML faria o navegador bloquear o submit do formulário.
- **JS sempre separado:** Todo JavaScript de `django-components` fica em arquivo `.js` próprio (`diagram_layout_list.js`), nunca inline em HTML.

### 2.4 `modal_print.html` e `exam_configs_form.html`

- **`modal_print.html` (Imprimir caderno e Malote de ensalamento):** precisa funcionar tanto com state Vue (`examPrintConfig.*` via `@click`) quanto com submissão HTTP `GET` tradicional (`<input type="radio" name="...">`, usando `value=""` para opção nula/padrão).
- **`exam_configs_form.html` com `only_presets=True`:** conferir se a seção onde o controle foi inserido continua visível nos **Malotes de Aplicações** (`application_list_new.html`), onde `only_presets=True` oculta controles específicos.

---

## 3. Backend, Padrões do Projeto e Template de Impressão (`exam_print.html`)

### 3.0 Seguir Estritamente os Padrões Existentes nos Arquivos Alterados

> **Regra de consistência:** Antes de escrever ou gerar tarefas na spec, observe o padrão exato já praticado nas linhas vizinhas de cada arquivo e mantenha 100% de simetria (evita comentários de revisão e comportamentos inesperados).

- **Valores padrão explícitos em dicionários e query params:** Em arquivos como `applications/api/exams_bag.py`, `distribution/api/exams_bag.py`, `omr/mockup_utils.py` e `ExamPrintView` (`exams/views/exams.py`), **todas** as leituras de `raw_exam_params.get(...)`, `print_params.get(...)` e `request.GET.get(...)` declaram o valor padrão explícito no 2º argumento (ex.: `.get('alternativesFontSize', None)` ou `.get('fontSize', 0)`). Nunca omita o default quando os demais campos do bloco usam default explícito.
- **Reutilização e organização do código (`AGENTS.md`):**
  - Funções puras/helpers ficam em módulos dedicados (`utils.py`, `print_fonts.py`), não duplicadas em views/tasks nem misturadas em `services/`.
  - Constantes ficam em `constants.py` do app ou no model correspondente (não soltas em views/serializers).
  - Imports sempre no topo do arquivo (nunca dentro de funções).
  - Evite `.get()` solto em querysets sujeitos a duplicidade por tenant/histórico; prefira `.filter(...).order_by(...).first()`.
- **Simetria de nomenclatura e estado no Frontend:** Se o arquivo usa camelCase no JSON/Vue/Alpine (`alternativesFontSize`) e snake_case no Django/query string (`alternatives_font_size`), siga exatamente o mapeamento já adotado pelos campos irmãos (`fontSize` ↔ `font_size`, `headerFormat` ↔ `header_full`).

### 3.1 Cuidado Crítico com `0` vs `None` (`ExamPrintConfig.FONT_SIZES`)

Em `fiscallizeon/clients/models.py`:
- `FONT_SIZES`: `SIZE_12 = 0` (`15pt` no padrão novo), `SIZE_14 = 1` (`17pt`), `SIZE_18 = 2` (`23pt`), `SIZE_22 = 3` (`26pt`), `SIZE_32 = 4` (`38pt`), `SIZE_8 = 5` (`10pt`), `SIZE_10 = 6` (`12pt`), `SIZE_11 = 7` (`13pt`).
- **Nunca faça `if value:` para checar presença do campo**, pois `0` é falsy em Python/JS e representa `SIZE_12` explícito! Sempre use `is not None` / `!== null`.
- **Em `Exam.get_filters_to_print()` (`fiscallizeon/exams/models.py`):** quando o campo opcional for `None`, serialize como `''` (string vazia) — caso contrário `urlencode()` gera `campo=None` na URL de impressão.
- **Resolução centralizada:** mantenha a lógica pura em `fiscallizeon/clients/print_fonts.py` (`resolve_print_font_size()`), reutilizada por `ExamPrintView` e `omr/mockup_utils.py`, evitando duplicação.

### 3.2 CSS em `fiscallizeon/exams/templates/dashboard/exams/exam_print.html`

- **Preservar `TestExamPrintFontCascade`:** não quebre os seletores existentes de `.question` (`.question *:not(.katex *):not(.MathJax *)` quando `font_size_explicit` e `.question > *:not(.katex *):not(.MathJax *)` quando padrão).
- **Ordem e especificidade (espelho 1:1 da regra da questão):** adicione overrides específicos (ex.: `.question .alternatives *:not(.katex *):not(.MathJax *)` quando explícito e `.question .alternatives > *:not(.katex *):not(.MathJax *)` quando `0` não-explícito) **logo após** a regra base de `.question` dentro de `@media print`. Importante: mantenha exatamente os mesmos `:not(.katex *):not(.MathJax *)` usados na regra base de `.question` — se você excluir `.MathJax` diferente do que a regra da questão faz, `24 x 24` (enunciado e alternativas iguais) diverge de `24 x vazio` porque `.question *` trava `mjx-container.MathJax` em `100%` enquanto o outro aplicaria `120%`.
- **Elementos auxiliares:** lembre de ajustar marcadores relacionados (ex.: `.question .alternatives span.question-number` para a bolinha da letra da alternativa acompanhar a proporção).

### 3.3 Banco Primary vs Réplicas e Permissões

- Endpoints de escrita (`ExamPrintConfigViewSet`, `ExamPrintConfigUpdateApi`) gravam no primary (`default`) e validam tenant (`Client`) + `permission_classes` canônicas (`CheckHasPermissionAPI`, `IsCoordinationMember`, `IsTeacherSubject`).
- `ExamPdfPreviewApi` já consulta `Exam.objects.using('default')` para evitar inconsistência por lag de réplica logo após `PATCH`.

---

## 4. Troubleshooting Recorrente de Ambiente Local

### 4.1 `.env` com `DEBUG=False` (JS Antigo Carregado do CDN de Staging!)

> **Armadilha clássica no desenvolvimento local de `django-components` e arquivos estáticos!**

- **Sintoma:** Você abre a tela local (ex.: Nova Diagramação), **vê** o HTML novo do componente na tela (ex.: o campo novo aparece), mas ao preencher e clicar em **Salvar e visualizar**, o valor **não é salvo** no banco (ou dispara erro de função inexistente no console).
- **Por quê:** No `fiscallizeon/settings.py`:
  - Quando `DEBUG=False`, `STATIC_URL` aponta para `https://fiscallizeremote.nyc3.cdn.digitaloceanspaces.com/fiscallizeremote/static_staging/`.
  - `COMPONENTS` (`ComponentsSettings`) usa `reload_on_template_change=DEBUG`, `reload_on_file_change=DEBUG` e `template_cache_size=0 if DEBUG else 128`.
  - Com isso, o Django lê o template `.html` do disco local, mas o `<script>` do componente (ex.: `diagram_layout_list.js`) é baixado pelo navegador direto do **CDN de staging**, sem as alterações locais!
- **Como corrigir localmente:**
  1. Defina `DEBUG=True` no `.env` na raiz do `lizeedu` *(nunca commitar `.env`)*.
  2. Reinicie o `runserver`.
  3. Faça **hard refresh** (`Ctrl+Shift+R`) no navegador para limpar o cache do `.js`.

### 4.2 Migration Aplicada Apenas no Banco de Testes (`--reuse-db`)

- **Sintoma:** Os testes no `pytest` passam normalmente, mas ao testar no navegador local ocorre erro `500` (`UndefinedColumn`) ou os dados não persistem.
- **Por quê:** `pytest ... --reuse-db` aplica migrations no banco de testes, **não** no banco local usado pelo `runserver`.
- **Como corrigir:**
  1. Confira o status: `source venv/bin/activate && python manage.py showmigrations <app> | tail -n 10`.
  2. Aplique no banco local: `source venv/bin/activate && python manage.py migrate <app>`.
  3. Ao voltar para outras branches depois, consulte a regra de **Schema Drift** no `.ai_qa_acervo/AGENTS.md` (use `/qa-limpar-coluna-residual` se houver resíduo).

### 4.3 Preview de PDF Local (`ExamPdfPreviewApi`)

- O preview da Diagramação usa `print_to_file(..., local=True)` apontando para `LOCAL_PRINTING_SERVICE_BASE_URL` (no `.env`: `http://127.0.0.1:8080`) que acessa `K8S_FISCALLIZE_SERVICE_URL` (`http://127.0.0.1:8000`).
- Se o preview falhar ou ficar em erro, verifique se o serviço local de impressão está rodando (`./.ai_qa_acervo/scripts/start-pdf-service.sh`) e se `runserver` + `celery` estão ativos.

### 4.4 Teste Visual de Tamanhos de Fonte no Novo Diagramar

- Em cadernos antigos, `font_size` costuma estar salvo como código `0–7` (ex.: `7` = `SIZE_11` = `13pt`, `0` = `SIZE_12` = `15pt`), enquanto números `>= 8` digitados manualmente no campo do Diagramar são interpretados em `pt` direto (`12` = `12pt`).
- Diferenças de `13pt` para `12pt` são sutis no PDF; ao fazer smoke test visual, teste também valores contrastantes (ex.: `8` ou `22`), além de validar o estado em branco (`null`, "Igual ao enunciado").

---

## 5. Checklist Rápido Antes de Abrir o PR

- [ ] Todos os **6 fluxos ativos** aplicáveis foram revisados e testados (sem tocar arquivos mortos).
- [ ] Arquivos de teste nomeados `test_*.py` dentro de `fiscallizeon/{app}/tests/` (arquivos `tests.py` são ignorados pelo pytest), usando `CustomTransactionTestCase` + `mixer.blend()` e docstrings em português.
- [ ] Cobertura de happy path e bordas (`None`, `""`, `0`, valores inválidos, isolamento multi-tenant `Client`).
- [ ] `source venv/bin/activate && python manage.py makemigrations --check --dry-run` sem pendências.
- [ ] Ruff (`ruff check --fix`, `ruff format`) limpo.
- [ ] `./scripts/dev/predeploy.sh --no-tty` aprovado (gate 90% diff-cov).
- [ ] `.github/PULL_REQUEST_TEMPLATE.md` preenchido com ID da task ClickUp (`CU-...`).
- [ ] `.env` sem alterações commitadas (`git status` do `lizeedu` limpo de arquivos do `.ai_qa_acervo`).
