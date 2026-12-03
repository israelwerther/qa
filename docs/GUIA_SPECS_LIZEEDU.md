# Guia de Criação de Specs, Mapeamento de Arquivos e Troubleshooting (`lizeedu`)

> **Como usar:** Ao iniciar uma nova OpenSpec (`/openspec-propose`, `/openspec-new-change`, `/openspec-explore`) neste workspace, peça para o agente ler este guia **antes** de propor mudanças, junto com `AGENTS.md` e `docs/problemas-e-solucoes.md` do repositório principal (`lizeedu`).
>
> Este documento consolida os aprendizados práticos das tasks `CU-86ak8t23v` e `CU-86ak8vemv` para garantir cobertura completa já na primeira versão da spec — evitando esquecer telas/APIs, editar arquivos mortos ou deixar lacunas entre backend, frontend e impressão.

---

## 1. Protocolo de Descoberta (Antes de Fechar `proposal.md`, `design.md` e `tasks.md`)

Para não deixar nenhum local de fora nem tocar código em desuso, siga estes 4 passos antes de aprovar a spec:

1. **Rastrear o campo irmão em todo o repositório:**
   Quando a feature adiciona uma nova opção ao lado de outra já existente (ex.: nova configuração de prova, cabeçalho, fonte, alternativa, aplicação), rode um `grep` completo antes de fechar a spec:
   ```bash
   grep -rnE "<campo_snake>|<campo_camel>" fiscallizeon/
   ```
   Cada ocorrência encontrada precisa de decisão explícita: *"o novo campo entra aqui também ou fica fora de escopo?"*
2. **Validar se o arquivo encontrado está ativo nas `views.py` e `urls.py`:**
   Nunca confie apenas no nome do template. Sempre confira em `views.py` / `urls.py` qual template é realmente renderizado hoje (ex.: `application_list_new.html` vs `application_list.html`; `v2/exam_print.html` / `v2/exam_print_new.html` vs `v2/exam_print_old.html`).
3. **Inspecionar componentes e accordions existentes antes de criar mockups (`references/`):**
   Leia os templates reais de destino (ex.: `diagram_layout_edit.html`, `exam_configs_form.html`, `modal_print.html`) antes de desenhar referências HTML ou sugerir onde um campo novo vai morar.
4. **Mapear a jornada completa de ponta a ponta (7 camadas):**
   Só feche `tasks.md` depois de checar todas as 7 camadas da Seção 2 abaixo: Model/Migration → APIs de config → Impressão/Preview → Malotes → Todos os Frontends Ativos → Templates de Saída → Testes de ponta a ponta.

---

## 2. Mapa Ponta-a-Ponta: Onde Alterar em Features de Configuração / Diagramação / Impressão

Sempre que uma feature adicionar ou alterar um campo em `ExamPrintConfig` (ou no fluxo de impressão/malote), confira **todos os arquivos abaixo**:

### 2.1 Camadas de Backend, APIs e Renderização (Checklist Completo)

| Camada | Arquivo Exato | O que verificar / alterar |
|---|---|---|
| **1. Model & Migration** | `fiscallizeon/clients/models.py` (`ExamPrintConfig`) + `fiscallizeon/clients/migrations/02XX_*.py` | Adicionar campo (preferir `null=True, blank=True, default=None` quando opcional para evitar backfill/lock). Conferir dependência no último *leaf* de `migrations/` e rodar `makemigrations --check --dry-run` + `migrate` local. |
| **2. API Padrões de Impressão** | `fiscallizeon/clients/api/print_configs.py` (`ExamPrintConfigViewSet`) | Conferir `OutputSerializer`, `UpdateSerializer` e `SimplePrintConfigSerializer` (se precisar aparecer na listagem simplificada). Manter isolamento por `client`. |
| **3. API Diagramação** | `fiscallizeon/exams/apis.py` (`ExamPrintConfigUpdateApi`, `ExamPdfPreviewApi`) | Adicionar campo no `BaseSerializer` e em `InputSerializer.update()`. Conferir se `ExamPdfPreviewApi` (usa `using('default')`) propaga o filtro corretamente. |
| **4. Query string de Impressão** | `fiscallizeon/exams/models.py` (`Exam.get_filters_to_print()`) | Incluir a chave no dicionário retornado. **Importante:** se o valor for `None`, serializar como `''` (senão `urlencode()` gera `chave=None`). |
| **5. Views de Diagramação e Impressão** | `fiscallizeon/exams/views/exams.py` (`ExamPrintV2View`, `ExamPrintView`) | • `ExamPrintV2View.get_context_data()`: expor chave camelCase em `exam_print_config_data` (JSON inicial do Diagramador).<br>• `ExamPrintView.get_context_data()`: ler `self.request.GET.get(..., default)` **e também inicializar no bloco `except Exception:`** de fallback! |
| **6. APIs de Malotes** | `fiscallizeon/applications/api/exams_bag.py` e `fiscallizeon/distribution/api/exams_bag.py` | Repassar `'campo_snake': raw_exam_params.get('campoCamel', default)` em `exam_params` mantendo **sempre** o default explícito no `.get(...)` igual aos campos irmãos. |
| **7. Geração Offline de Malotes (OMR)** | `fiscallizeon/omr/mockup_utils.py` (`print_mockup_exam()`) | Ler `print_params.get('campo_snake', default)` e injetar no `context` de `exam_print.html` usando os **mesmos helpers puros** de `ExamPrintView` (sem duplicar lógica). |
| **8. Template de Impressão / PDF** | `fiscallizeon/exams/templates/dashboard/exams/exam_print.html` + `includes/exam/{not_separate,separate_subjects,separate_category}.html` | • Regras CSS dentro de `@media print` (e fora, se necessário) preservando `TestExamPrintFontCascade` e fórmulas (`.katex`, `.MathJax`).<br>• Injetar no `printConfig` do Vue de `exam_print.html` se for config usada nos templates de questão. |
| **9. Testes Automatizados** | `clients/tests/test_print_configs_api.py`, `exams/tests/`, `omr/tests/test_print_mockup_exam_ordering.py` | Cobrir: `ExamPrintConfigViewSet`, `ExamPrintConfigUpdateApi`, `get_filters_to_print()`, `ExamPrintView`, `ExamPrintV2View`, `exams_bag` (`applications` e `distribution`), `print_mockup_exam()` e renderização de templates/CSS. |

### 2.2 Todos os 6 Fluxos Ativos de Frontend (Onde Exibir, Inicializar e Enviar)

Ao mexer em configurações de impressão/diagramação, verifique **todos os 6 fluxos ativos** — é muito comum esquecer o state inicial (`examPrintConfigObject`) em telas de listagem/malote:

| # | Fluxo Ativo | Arquivos a Alterar / Conferir | O que NÃO esquecer em cada arquivo |
|---|---|---|---|
| **1** | **Padrões de Impressão (CRUD)** | `fiscallizeon/clients/templates/clients/print_defaults_create_update.html` + `fiscallizeon/exams/templates/dashboard/exams/v2/exam_configs_form.html` | Inicializar a chave em `examPrintConfig` (Vue) no `print_defaults_create_update.html` e adicionar o controle no `exam_configs_form.html`. |
| **2** | **Diagramar Caderno (Novo - Alpine)** | `fiscallizeon/exams/templates/dashboard/exams/v2/exam_print_new.html` → `fiscallizeon/exams/components/diagram/diagram_layout/diagram_layout_*.html` + `diagram_layout_list.js` | • UI no componente parcial correto (`diagram_layout_font.html`, `diagram_layout_alternatives.html`, etc.).<br>• Em `diagram_layout_list.js`: adicionar em `examPrintConfig` (default), em `sectionFieldsMap.<secao>` (bolinha laranja), tratar fallback em `applyRemotePrintConfig()` e enviar no `body` do `PATCH` em `saveLayoutSettings()`. |
| **3** | **Diagramar Caderno (Legado - Vue 2)** | `fiscallizeon/exams/templates/dashboard/exams/v2/exam_print.html` + `exam_configs_form.html` | • Inicializar em `examPrintConfigObject` a partir de `object.exam_print_config.<campo>`.<br>• Enviar no `PATCH` dentro de `handleSubmitExamPrintConfig()`.<br>• No `exam_configs_form.html`, botões `<label class="btn">` **precisam** de `<input type="radio">` interno para disparar `@change` do `<form>` e habilitar o botão **Salvar**! |
| **4** | **Imprimir Caderno (Avulso)** | `fiscallizeon/exams/templates/dashboard/exams/exam_list_new.html` + `fiscallizeon/exams/templates/dashboard/exams/includes/exam/print/modal_print.html` | • Inicializar em `examPrintConfigObject` no `exam_list_new.html`.<br>• No `modal_print.html`, manter `<input name="campo_snake">` compatível com submit `GET` do form **e** `@click` sincronizando o state Vue `examPrintConfig`. |
| **5** | **Malotes de Aplicações** | `fiscallizeon/applications/templates/dashboard/applications/application_list_new.html` + `exam_configs_form.html` | • Inicializar em `examPrintConfigObject` no `application_list_new.html` (atende unitário e em lote `selectedToManyBags`).<br>• Conferir se o controle fica visível quando `exam_configs_form.html` é incluído com `only_presets=True`! |
| **6** | **Malotes de Ensalamento** | `fiscallizeon/distribution/templates/distribution/distribution_list.html` + `modal_print.html` | • Inicializar em `examPrintConfigObject` no `distribution_list.html` (reutiliza `modal_print.html`).<br>• Quando `useCustomParams == 0`, usa `Exam.get_filters_to_print()`; quando customizado, envia `exam_params` JSON. |

### 2.3 Arquivos Legados em Desuso (NÃO Alterar)

Confirmados nas views (`fiscallizeon/applications/views.py` e `fiscallizeon/exams/views/exams.py`):
- `fiscallizeon/applications/templates/dashboard/applications/application_list.html` → substituído por `application_list_new.html` (`views.py:375`).
- `fiscallizeon/exams/templates/dashboard/exams/v2/exam_print_old.html` → substituído por `v2/exam_print_new.html` e `v2/exam_print.html` (`ExamPrintV2View`, `views.py:4917-4919`).
- `fiscallizeon/exams/templates/dashboard/exams/reviews.html` → não gera impressão.

### 2.4 Não-Objetivos Padrão (Separar Explicitamente na `proposal.md`)

- **Prova online / App do aluno (`/api/v3/`, `lize-student`):** não alterar quando a task for de impressão/diagramação.
- **Migração de shell:** não migrar telas legadas (`print_defaults_create_update.html`, `v2/exam_print.html`, `modal_print.html`) para `redesign/base_component.html` em ajustes incrementais.
- **`ExamHomeworkPrintView`:** só incluir se a task pedir lista de exercícios / homework explicitamente.
- **Não alterar o campo irmão original nem adicionar controles não pedidos:** se a task pede uma opção nova (ex.: tamanho só das alternativas), não mexa em validações/UX do campo original (enunciado) nem invente controles extras (ex.: tipo de fonte independente).

---

## 3. Armadilhas Técnicas Recorrentes na Implementação

### 3.1 Padrões de Código e Simetria (`AGENTS.md`)

- **Defaults explícitos sempre:** em `exams_bag.py`, `mockup_utils.py` e `ExamPrintView`, todas as leituras `.get(...)` de dicionários/params devem declarar o 2º argumento explícito igual às linhas vizinhas (`.get('chave', None)` ou `.get('chave', 0)`).
- **Helper puro compartilhado vs duplicação:** lógica compartilhada entre `ExamPrintView` e `omr/mockup_utils.py` deve ficar em módulo dedicado (ex.: `fiscallizeon/clients/print_fonts.py`), nunca copiada nos dois arquivos.
- **Constantes e imports:** constantes em `constants.py` do app ou no model; imports sempre no topo do arquivo; evitar `.get()` solto em queries sujeitas a duplicidade multi-tenant (preferir `.filter(...).order_by(...).first()`).
- **Primary vs Réplicas:** escrita sempre no primary; `ExamPdfPreviewApi` já lê com `Exam.objects.using('default')` para evitar lag de réplica logo após `PATCH`.

### 3.2 Accordions, Formulários e Reatividade (Alpine.js & Vue 2)

- **Accordions existentes em `diagram_layout_edit.html`:** `Estrutura`, `Espaçamentos e Margens`, `Fonte`, `Exibição de informações`, `Presets do cabeçalho da questão`, `Layout de alternativas`, `Impressão`, `Aplicação em massa`.
- **Novo Diagramar (Alpine.js):**
  - JS sempre em arquivo `.js` separado (`diagram_layout_list.js`), nunca inline.
  - Em `<input type="number" x-model.number="...">`, apagar o campo gera `""` ou `NaN`: normalize no `@input` e antes do `PATCH` em `saveLayoutSettings()` para `null`.
  - Não colocar `min="8"` no `<input>` de fonte quando o campo também aceita códigos enum `0–7` herdados de Padrões de Impressão (bloquearia o submit do `<form>`).
- **Diagramar Legado (`v2/exam_print.html`, Vue 2):**
  - Botões `<label class="btn">` precisam de `<input type="radio">` interno para disparar `@change` do `<form>` e habilitar **Salvar**.
- **Erro silencioso no Preview (`diagram_preview.js`):**
  - Em `saveAndRefresh()`, se `saveLayoutSettings()` falhar (`400`/`500`), o toast dura só `2s` e o `loadPdfPreview()` ainda é disparado com os dados antigos do banco — sempre confira Network/banco se parecer que salvou sem efeito.

### 3.3 Impressão (`exam_print.html`) e Paridade Visual com Conteúdo Real

- **Preservar `TestExamPrintFontCascade`:** não altere os seletores existentes da regra base `.question`.
- **Paridade 1:1 com a regra original (inclusive `0` e fórmulas):**
  - Quando uma nova opção complementa ou herda da opção original, ela deve seguir **exatamente** as mesmas regras da opção original — incluindo valores especiais (ex.: `0` não-explícito com seletor `>`) e exatamente os mesmos seletores de exclusão (`:not(.katex *):not(.MathJax *)`).
  - Se o seletor novo divergir do seletor base em relação a `.MathJax` / `.katex`, o caso **"campo preenchido igual ao pai"** (`24 × 24`) vai renderizar diferente do caso **"campo em branco / herdado"** (`24 × vazio`) em questões com fórmulas!
- **Marcadores e elementos auxiliares:** lembrar de verificar elementos acoplados (ex.: `.question .alternatives span.question-number` para o círculo `A..E` acompanhar o tamanho configurado).
- **Utilitários Bootstrap com `!important` em `exam-print.css` e tabelas irmãs dentro de `.alternatives`:** classes como `.py-0` (`padding-top/bottom: 0 !important`) bloqueiam CSS sem `!important`; para estilizar as linhas de alternativas sem afetar a tabela de resposta comentada/feedback (`table.mt-3` quando `print_correct_answers` está ativo), prefira seletores específicos como `div.question .alternatives table tr.d-flex > td`.
- **Cuidado com `0` vs `None`:** nunca usar `if valor:` para checar presença de campo inteiro opcional onde `0` é válido (`is not None` / `!== null`).

---

## 4. Troubleshooting Recorrente de Ambiente Local

### 4.1 `.env` com `DEBUG=False` (JS Antigo Carregado do CDN de Staging)

- **Sintoma:** você vê o **HTML novo** do componente na tela (ex.: campo novo aparece no Diagramar), mas ao salvar o valor **não é enviado/persistido** no banco (ou dá erro de função ausente no console).
- **Causa:** em `fiscallizeon/settings.py`, com `DEBUG=False`, `STATIC_URL` aponta para `https://fiscallizeremote.nyc3.cdn.digitaloceanspaces.com/fiscallizeremote/static_staging/` e `COMPONENTS` desativa `reload_on_file_change`. O Django serve o `.html` local, mas o browser baixa o `.js` (ex.: `diagram_layout_list.js`) do **CDN de staging**.
- **Solução:** ajustar `DEBUG=True` no `.env` *(nunca commitar `.env`)*, reiniciar o `runserver` e dar **hard refresh** (`Ctrl+Shift+R`).

### 4.2 Migration Aplicada Apenas no Banco de Testes (`pytest --reuse-db`)

- **Sintoma:** testes passam no `pytest`, mas no navegador local ocorre erro `500` (`UndefinedColumn`) ou campo não salva.
- **Causa:** `--reuse-db` migra apenas o banco de testes, não o banco local do `runserver`.
- **Solução:** conferir `python manage.py showmigrations <app> | tail -n 10` e rodar `python manage.py migrate <app>`. (Ao trocar de branch com resíduo de outras features, seguir a regra de *Schema Drift* em `.ai_qa_acervo/AGENTS.md`.)

### 4.3 Preview de PDF Local (`ExamPdfPreviewApi`)

- `print_to_file(..., local=True)` usa `LOCAL_PRINTING_SERVICE_BASE_URL` (`http://127.0.0.1:8080`) chamando `K8S_FISCALLIZE_SERVICE_URL` (`http://127.0.0.1:8000`). Confirme que `./.ai_qa_acervo/scripts/start-pdf-service.sh`, `runserver` e `celery` estão ativos.

### 4.4 Checklist Rápido de Smoke Visual no Preview

Sempre validar **com questões reais (texto + MathJax/KaTeX)**:
1. **Padrão vazio vs valor igual ao padrão (`0 × vazio` vs `0 × 0`):** resultado idêntico.
2. **Valor explícito igual (`N × vazio` vs `N × N`, ex.: `24 × vazio` vs `24 × 24`):** resultado idêntico em texto, marcadores e fórmulas.
3. **Valores distintos contrastantes (ex.: `5 × 15` ou `8 × 22`):** verificar que enunciado, marcadores e conteúdo (texto e fórmulas) obedecem isoladamente cada configuração.

---

## 5. Checklist Rápido Antes de Abrir o PR

- [ ] `grep` do campo irmão revisado e todos os **6 fluxos ativos** + **malotes/OMR** cobertos (sem arquivos mortos).
- [ ] Arquivos de teste iniciando com `test_*.py` em `fiscallizeon/{app}/tests/` (`CustomTransactionTestCase` + `mixer.blend()`, docstrings em português), cobrindo happy path, bordas (`None`, `""`, `0`, negativos) e multi-tenant (`Client`).
- [ ] `source venv/bin/activate && python manage.py makemigrations --check --dry-run` sem pendências (e migration auditada).
- [ ] Ruff (`ruff check --fix`, `ruff format`) limpo.
- [ ] `./scripts/dev/predeploy.sh --no-tty` aprovado (gate 90% diff-cov).
- [ ] `.github/PULL_REQUEST_TEMPLATE.md` preenchido com ID da task ClickUp (`CU-...`).
- [ ] `.env` sem alterações commitadas (`git status` do `lizeedu` limpo de arquivos do `.ai_qa_acervo`).
