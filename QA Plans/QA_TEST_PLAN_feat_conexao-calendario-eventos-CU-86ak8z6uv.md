## 0. Metadata (Metadados de QA)

| Campo | Valor |
|---|---|
| **Data:** | 2026-11-09 |
| **Natureza da Tarefa:** | `[Business Feature]` |
| **Área da Feature:** | Calendário / Prazos de cadernos e aplicações |
| **Nível de Risco:** | Alto |
| **Qualidade da OpenSpec:** | ⭐⭐⭐⭐ (4/5) — proposta, design, duas specs e tasks bem detalhadas; porém os critérios de aceite do ClickUp (ligar/desligar tipos de prazo pela coordenação, alcance por unidade, ano seguinte) foram reduzidos a não-objetivos sem registro de aceite formal de Produto, e a regra de exibição de exceções de elaboração por professor segue como open question. |

---

## 1. Summary of Changes (Resumo das Alterações)

### Backend
- **Feed unificado mensal** em `fiscallizeon/calendar/api2/calendar_feed.py`: eventos manuais (`CalendarEvent`) + grupos de prazos derivados de `Exam`, `Application` e `ExamReviewDeadline`, calculados a cada requisição (sem persistência e sem Celery).
- **Serviço de projeção** `fiscallizeon/calendar/services/notebook_deadlines.py`:
  - Tipos: `elaboration_end`, `review_end`, `release_elaboration`, `student_results`, `correction`, `response_letters`, `application_date` e `situation_{exam_status}`.
  - Escopo coordenação (`Exam.coordinations`) e professor (`Exam.teacher_subjects__teacher = user.inspector`).
  - Filtros server-side: origem, categoria, etapa de ensino, disciplina, professor, unidade, série, turma, caderno (exam) e tipo de prazo.
  - `event_count` = eventos manuais + cada ocorrência de prazo (não o número de grupos visuais).
  - Detalhe read-only com metadados do caderno/aplicação, `source_note`, `open_exam_url`, `open_application_url`, `open_action_label`.
- **Novos endpoints `/api/v2/`** (registrados em `fiscallizeon/api2/urls.py`):
  - `GET /api/v2/calendar/month/` (`api2:calendar-month-feed`) — feed mensal + `event_count`.
  - `GET /api/v2/calendar/timeline/` (`api2:calendar-timeline-feed`) — feed paginado por linha de dia (aba Eventos).
  - `GET /api/v2/calendar/filter-options/?kind=exam` (`api2:calendar-filter-options`) — busca remota de cadernos.
  - `GET /api/v2/calendar/deadline-groups/?date=&deadline_type=` (`api2:calendar-deadline-groups`) — popover “Ver cadernos”.
  - `GET /api/v2/calendar/deadlines/<exam_uuid>/<deadline_type>/` (`api2:calendar-deadline-detail`) — modal read-only.
- **Permissões**: reutiliza `CalendarEventPermission`, `calendar.view_calendarevent`, gate `Client.has_calendar` e visibilidade por coordenação/unidade já existentes. Sem migrations de banco.

### Frontend
- **Header** (`calendar_module_header`): filtros **Categoria**, **Origem**, **Etapa de ensino**, **Disciplina**, **Professor** + botão **Filtros** avançado (**Tipo**, **Unidade**, **Série**, **Turma**, **Caderno**), chips de filtros aplicados e contador `{N} eventos em {mês}`.
- **Aba Eventos** (`calendar_events_timeline`): cartões tracejados para grupos de prazo, ícone de “vem do caderno”, subtítulo **Ver cadernos**, popover paginado com cadernos.
- **Aba Datas** (`calendar_dates_grid`): badges/chips de prazo por dia com tipo, cor e contagem; popover de grupo e overflow `+N mais`.
- **Modal de detalhe** (`calendar_event_detail_modal`): ramo read-only para prazo, oculta editar/duplicar/excluir, exibe copy “vem do caderno”, metadados e CTA **Abrir caderno**/**Abrir aplicação**; deep link `?event={exam_uuid}:{deadline_type}`.
- **`calendar_shared.js`**: orquestra o feed unificado, paginação, filtros, deep link e evento `calendar-events-changed`.
- **View `/calendario/`**: continua bloqueada sem `has_calendar`; contexto expandido com opções de filtro (etapas, disciplinas, professores, unidades, séries, turmas, tipos de prazo).

### Testes
- `fiscallizeon/calendar/tests/test_calendar_feed.py`, `test_notebook_deadlines_coverage.py`, `test_calendar_filters.py`, `test_filter_option_labels.py`, `test_timeline_feed.py`, `test_calendar_module_header.py` e ajustes em `test_views.py`.

---

## 2. Scope Boundaries (Diferenças de Escopo)

- **IN SCOPE:**
  - Feed unificado do mês com eventos manuais + prazos automáticos de cadernos e aplicações.
  - Tipos de prazo: fim de elaboração (com exceção por professor), fim de revisão, liberação da elaboração, divulgação de resultados, prazo de correção, envio de cartões, data da prova e prazos por situação (`ExamReviewDeadline`, ex.: Diagramação, Revisão de PDF).
  - Reflexo automático de alteração de data no caderno/aplicação ao recarregar o mês.
  - Filtros do header e filtros avançados, com contador e chips.
  - Agregação visual na timeline e na grade, popover “Ver cadernos” e modal read-only com CTA para o caderno/aplicação.
  - Deep link estável `?event={exam_uuid}:{deadline_type}` e manutenção do `?event=<uuid>` para eventos manuais.
  - Escopo de coordenação vs professor e isolamento por `Client`/coordenações.
  - Eventos manuais preservados (criar, editar, duplicar, excluir, filtrar).
  - Gate de módulo: clientes sem `has_calendar` não são afetados.
  - Calendário de entregas do painel do professor permanece inalterado.

- **OUT OF SCOPE:**
  - **Ligar/desligar tipos de prazo por escola/unidade** (configuração solicitada na descrição original do ClickUp). A OpenSpec classifica explicitamente como não-objetivo (`proposal.md`, seção “Não-Objetivos”, L.39). **Não trate a ausência como bug desta branch sem decisão de Produto.**
  - Persistir prazos como `CalendarEvent`, sincronização manual ou jobs Celery.
  - Template de planejamento pedagógico.
  - Botão “Enviar alerta aos professores” no modal.
  - Alterar `fiscallizeon/analytics/api/calendar.py` (calendário de entregas do painel) ou a API v1 de analytics.
  - Redesign do shell do calendário; a entrega estende componentes existentes.
  - App do aluno (`lize-student`) e `/api/v3/`.

---

## 3. Navegação e Camada Técnica (Navigation and Technical Layer)

| Destino | Rótulo real no menu UI | URL Django | View/Rota name |
|---|---|---|---|
| Módulo Calendário | Sidebar **“Calendário”** (ícone de calendário) | `/calendario/` | `calendar:index` |
| Aba de visualização | **“Datas”** / **“Eventos”** | `/calendario/?view=datas` ou `?view=eventos` | `calendar:index` |
| Período | Setas **“Mês anterior”** / **“Próximo mês”** | `/calendario/?year=YYYY&month=MM` | `calendar:index` |
| Feed mensal | — | `/api/v2/calendar/month/?year=YYYY&month=MM` | `api2:calendar-month-feed` |
| Feed da timeline | Aba **“Eventos”** | `/api/v2/calendar/timeline/?year=YYYY&month=MM&limit=&offset=` | `api2:calendar-timeline-feed` |
| Opções remotas de caderno | Filtros → **“Caderno”** | `/api/v2/calendar/filter-options/?kind=exam&q=` | `api2:calendar-filter-options` |
| Popover de grupo | **“Ver cadernos”** | `/api/v2/calendar/deadline-groups/?date=YYYY-MM-DD&deadline_type=` | `api2:calendar-deadline-groups` |
| Detalhe de prazo | Modal de prazo automático | `/api/v2/calendar/deadlines/<exam_uuid>/<deadline_type>/` | `api2:calendar-deadline-detail` |
| Eventos manuais (CRUD) | **“Adicionar evento”** / menu do card | `/api/v2/calendar-events/` | `api2:calendar-events-*` |
| Abrir caderno | CTA **“Abrir caderno”** no modal | `/provas/<uuid>/detalhes/` | `exams:exams_detail_new` |
| Editar prazos do caderno | Caderno → **“Prazos”** → **“Prazos das etapas”** | `/provas/<uuid>/editar/` | `exams:exams_update` |
| Abrir aplicação | CTA **“Abrir aplicação”** no modal | `/aplicacoes/<uuid>` | `applications:applications_detail` |
| Editar aplicação | Aplicação → editar | `/aplicacoes/<uuid>/editar` | `applications:applications_update` |
| Lista de cadernos | **“Instrumentos Avaliativos”** (coordenação) / **“Todos os cadernos”** (professor) | `/provas/?category=exam` | `exams:exams_list` |
| Calendário de entregas | **“Calendário de entregas”** no painel do professor | `/dashboard/` | `core:redirect_dashboard` |

> **[verificar]** O rótulo lateral **“Calendário”** foi confirmado em `sidebar-items/coordination.html` e `sidebar-items/teacher.html`, ambos condicionados a `user.client_has_calendar and user|has_perm:'calendar.view_calendarevent'`.
>
> **[verificar]** O CTA **“Abrir caderno”** aponta para a tela de **detalhes** do caderno (`exams_detail_new`), não diretamente para a etapa **Prazos**. Se o QA esperava cair na edição de prazos, validar a decisão de UX com Produto.
>
> **[verificar]** O caderno não expõe, na tela de edição, todos os prazos por situação (Diagramação, Revisão de texto etc.); parte deles é criada por importação/`ExamReviewDeadline`. Para o roteiro manual, use fixture/mixer para gerar esse cenário.

---

## 4. Automated Tests & Fixtures (Testes Automatizados e Setup de Dados)

### Comandos

```bash
# Docker (recomendado no fluxo do repositório)
./scripts/tests/run-tests.sh --no-tty fiscallizeon/calendar/tests/

# Local (Cloud Lab / sem container tests)
source venv/bin/activate
pytest fiscallizeon/calendar/tests/ --reuse-db

# Foco por arquivo
source venv/bin/activate
pytest fiscallizeon/calendar/tests/test_calendar_feed.py \
       fiscallizeon/calendar/tests/test_notebook_deadlines_coverage.py \
       fiscallizeon/calendar/tests/test_calendar_filters.py \
       fiscallizeon/calendar/tests/test_timeline_feed.py --reuse-db
```

### Personas

- **Coordenação de unidade X**: `user_type='coordination'`, `CoordinationMember` em `SchoolCoordination` da `Unity`, permissões `calendar.view_calendarevent` (+ `add/change/delete` quando o roteiro exigir CRUD manual), e `Client.has_calendar=True`.
- **Professor de turma/caderno Y**: `user_type='teacher'`, `Inspector` vinculado ao usuário e à coordenação, com `calendar.view_calendarevent`; deve ver apenas prazos de cadernos em que participa (`teacher_subjects`).
- **Usuário sem módulo**: mesmo perfil de coordenação, mas `Client.has_calendar=False` (gate de regressão).
- **Usuário sem permissão**: coordenação sem `calendar.view_calendarevent` (redirect na web / 403 na API).

### Mixer setup (estado inicial mínimo)

```python
import datetime
from django.contrib.auth.models import Permission
from mixer.backend.django import mixer

from fiscallizeon.accounts.models import User
from fiscallizeon.applications.models import Application
from fiscallizeon.calendar.models import CalendarEvent
from fiscallizeon.clients.models import Client, CoordinationMember, SchoolCoordination, Unity
from fiscallizeon.exams.enums import ExamEnums
from fiscallizeon.exams.models import Exam, ExamReviewDeadline
from fiscallizeon.inspectors.models import Inspector

client = mixer.blend(Client, has_calendar=True)
unity = mixer.blend(Unity, client=client, name='Unidade Central')
coordination = mixer.blend(SchoolCoordination, unity=unity)

coordinator = mixer.blend(User, two_factor_enabled=False)
mixer.blend(CoordinationMember, user=coordinator, coordination=coordination)
for codename in (
    'view_calendarevent', 'add_calendarevent',
    'change_calendarevent', 'delete_calendarevent',
):
    coordinator.user_permissions.add(Permission.objects.get(codename=codename))

teacher = mixer.blend(User, two_factor_enabled=False)
teacher.user_permissions.add(Permission.objects.get(codename='view_calendarevent'))
inspector = mixer.blend(Inspector, user=teacher, name='Prof. Teste')
inspector.coordinations.add(coordination)

exam = mixer.blend(
    Exam,
    name='Simulado Agosto',
    elaboration_deadline=datetime.date(2024, 8, 10),
    review_deadline=datetime.date(2024, 8, 15),
    release_elaboration_teacher=datetime.date(2024, 8, 5),
)
exam.coordinations.add(coordination)
# Para o professor ver o caderno, vincule-o via TeacherSubject/ExamTeacherSubject;
# para o cenário de exceção, crie ExamDeadlineElaborationException.

application = mixer.blend(
    Application,
    exam=exam,
    date=datetime.date(2024, 8, 20),
    deadline_for_correction_of_responses=datetime.date(2024, 8, 25),
    deadline_for_sending_response_letters=datetime.date(2024, 8, 30),
)

# Prazo de produção por situação (ex.: Diagramação)
mixer.blend(
    ExamReviewDeadline,
    client=client,
    exam=exam,
    exam_status=ExamEnums.SEND_REVIEW,
    start_date=datetime.date(2024, 8, 1),
    end_date=datetime.date(2024, 8, 18),
)

event = mixer.blend(
    CalendarEvent,
    client=client,
    created_by=coordinator,
    title='Reunião pedagógica',
    category=CalendarEvent.Category.PEDAGOGICAL,
    start_date=datetime.date(2024, 8, 12),
    end_date=datetime.date(2024, 8, 12),
    participants=[CalendarEvent.Participant.COORDINATION],
    is_personal=False,
)
event.unities.add(unity)
```

**Observação sobre réplica:** após alterar prazos no caderno/aplicação, o feed pode demorar a refletir em ambientes com réplica de leitura. Repita o carregamento/avançe e volte de mês antes de classificar como bug.

---

## 5. Roteiro de Testes com Checkboxes (Human-Centric Test Script)

> **Persona ativa:** Coordenação da unidade X, salvo indicação contrária. Use o período **agosto/2024** (ou o mês em que os fixtures foram criados) para todos os cenários.

### 5.1 Feed unificado e contador [Automatizável ✅]

#### Cenário 1 — Prazos automáticos e eventos manuais na mesma visão

**Ação humana:**
- [x] Acessar **“Calendário”** na sidebar e abrir a aba **“Eventos”**.
- [x] Navegar até o mês do fixture (agosto/2024) pelas setas **“Mês anterior”**/**“Próximo mês”**.
- [x] Confirmar que aparece o evento manual **“Reunião pedagógica”** (cartão sólido).
- [x] Confirmar que aparece ao menos um cartão tracejado de prazo (com **“Ver cadernos”** quando o grupo tiver mais de um caderno).
- [x] Confirmar que o contador no topo exibe **“N eventos em agosto”** com N maior que o número de cartões visíveis (há agregação).

**Referência técnica (para automação):**
- URL: `/calendario/?view=eventos&year=2024&month=8`
- Seletor: `#calendar-events-timeline [role="button"]:has-text("Ver cadernos")`
- Estado esperado: cartão de prazo com `tw-border-dashed`; evento manual com menu de ações `aria-label="Opções do evento"`.
- Fixture: `mixer.blend(Exam, elaboration_deadline=...)` + `mixer.blend(CalendarEvent, ...)`.

#### Cenário 2 — Contador soma ocorrências, não grupos agregados

**Ação humana:**
- [x] Criar dois cadernos com **fim da elaboração** na mesma data (ou usar fixture com dois cadernos).
- [x] Abrir **“Eventos”** no mês e localizar o grupo de fim da elaboração.
- [x] Confirmar que o cartão mostra **“2 fins da elaboração”** e que o contador aumentou em **2**, não em 1.
- [x] Abrir **“Datas”** e confirmar a contagem no badge do dia.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/month/?year=2024&month=8`
- Seletor: resposta JSON `event_count`; DOM: `#calendar-module-header p[aria-live="polite"]`
- Estado esperado: `event_count == manuais + ocorrências`; grupo com `count: 2`.
- Fixture: dois `Exam` com a mesma `elaboration_deadline`.

#### Cenário 3 — Troca de mês recarrega o feed

**Ação humana:**
- [x] Em **“Eventos”**, clicar em **“Próximo mês”**.
- [x] Confirmar que o rótulo do período muda e a lista é recarregada.
- [x] Voltar ao mês anterior e confirmar que os prazos/eventos reaparecem.
- [x] Repetir na aba **“Datas”**.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/month/?year=2024&month=9`
- Seletor: `#calendar-module-header button[aria-label="Próximo mês"]`
- Estado esperado: requisição disparada e `periodLabel` alterado no `h2`.
- Fixture: qualquer caderno com prazo no mês alvo.

### 5.2 Filtros do header [Automatizável ✅]

#### Cenário 4 — Origem “Prazos de cadernos” oculta eventos manuais

**Ação humana:**
- [x] Abrir o filtro **“Origem”** e marcar **“Prazos de cadernos”**.
- [x] Confirmar que o evento manual **“Reunião pedagógica”** desaparece.
- [x] Confirmar que os cartões tracejados de prazo continuam.
- [x] Confirmar que surgiu um chip de filtro aplicado.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/month/?year=2024&month=8&origin=notebook_deadlines`
- Seletor: `#calendar-module-header .calendar-module-header-filter-trigger[aria-label^="Origem"]`
- Estado esperado: nenhum item `kind == "manual"` no JSON; chip `.calendar-module-header-chip`.
- Fixture: `CalendarEvent` + `Exam` com prazo.

#### Cenário 5 — Origem “Eventos da escola” oculta prazos

**Ação humana:**
- [x] No filtro **“Origem”**, desmarcar **“Prazos de cadernos”** e marcar **“Eventos da escola”**.
- [x] Confirmar que somente eventos manuais aparecem.
- [x] Confirmar que o contador reflete apenas os manuais.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/month/?year=2024&month=8&origin=school`
- Seletor: `#calendar-module-header .calendar-module-header-ms-checkbox`
- Estado esperado: todos os itens com `kind == "manual"`; `event_count` igual ao número de manuais.
- Fixture: mesma do cenário anterior.

#### Cenário 6 — Categoria “Prazos de cadernos” e categorias manuais

**Ação humana:**
- [x] No filtro **“Categoria”**, marcar **“Prazos de cadernos”** e confirmar que só prazos aparecem.
- [x] Trocar para **“Pedagógico”** e confirmar que só o evento manual pedagógico aparece.
- [x] Combinar **“Origem”** e **“Categoria”** de forma redundante (ambas “Prazos de cadernos”) e confirmar que o resultado continua coerente.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/month/?year=2024&month=8&category=notebook_deadlines`
- Seletor: `#calendar-module-header .calendar-module-header-filter-trigger[aria-label^="Categoria"]`
- Estado esperado: `category=notebook_deadlines` restringe aos grupos; `category=pedagogical` restringe aos manuais.
- Fixture: evento pedagógico + caderno com prazo.

#### Cenário 7 — Etapa de ensino e Disciplina

**Ação humana:**
- [x] Abrir **“Etapa de ensino”** e selecionar a etapa do caderno; confirmar que somente prazos daquela etapa permanecem.
- [x] Abrir **“Disciplina”** e selecionar a disciplina vinculada ao caderno; confirmar o mesmo comportamento.
- [x] Limpar cada filtro individualmente pelo chip e confirmar o retorno.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/month/?year=2024&month=8&stage=<uuid>&subject=<uuid>`
- Seletor: `#calendar-module-header .calendar-module-header-ms-checkbox`
- Estado esperado: grupos restritos ao caderno que possui `teaching_stage`/`teacher_subjects__subject`.
- Fixture: caderno com `teaching_stage` e `TeacherSubject` da disciplina.

#### Cenário 8 — Filtros avançados: Tipo, Unidade, Série, Turma e Caderno

**Ação humana:**
- [x] Clicar em **“Filtros”** (botão com ícone de linhas).
- [x] Em **“Tipo”**, selecionar **“Fim da elaboração”** e confirmar que só esse tipo aparece.
- [x] Em **“Caderno”**, digitar parte do nome (ex.: “Simulado”) e confirmar a busca remota.
- [x] Selecionar **“Unidade”**, **“Série”** e **“Turma”** e confirmar a redução do resultado.
- [x] Clicar em **“Limpar filtros avançados”** e confirmar a restauração.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/filter-options/?kind=exam&q=Simulado`
- Seletor: `.calendar-module-header-filter-advanced`; painel `.calendar-module-header-ms-panel--advanced`; opções em `.calendar-module-header-adv-trigger`
- Estado esperado: `deadline_type=elaboration_end`, `exam=<uuid>`, `unity=<uuid>`, `grade=<uuid>`, `school_class=<uuid>` na query.
- Fixture: caderno com `Application`/`SchoolClass` e vínculo de professor/série.

#### Cenário 9 — Chips de filtros e “Limpar filtros”

**Ação humana:**
- [x] Aplicar dois ou mais filtros.
- [x] Confirmar que cada filtro aparece como chip com “×”.
- [x] Remover um chip e confirmar que apenas aquele critério é limpo.
- [x] Clicar em **“Limpar filtros”** e confirmar que todos os critérios são removidos.

**Referência técnica (para automação):**
- URL: `/calendario/?view=eventos&year=2024&month=8`
- Seletor: `.calendar-module-header-chip__remove`, `.calendar-module-header-chips-clear`
- Estado esperado: chips refletem o estado; contador e listas são recarregados.
- Fixture: qualquer combinação de evento + prazo.

#### Cenário 10 — Contador alinhado ao backend após filtros

**Ação humana:**
- [x] Aplicar filtro **“Tipo = Fim da elaboração”**.
- [x] Confirmar que o contador do header é igual ao número de prazos retornados (considerando ocorrências, não grupos).
- [x] Remover o filtro e confirmar que o contador volta ao total.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/month/?year=2024&month=8&deadline_type=elaboration_end`
- Seletor: `#calendar-module-header p[aria-live="polite"]`
- Estado esperado: texto `N eventos em agosto` com N == `event_count` da API.
- Fixture: dois cadernos com tipos distintos.

### 5.3 Aba Eventos (timeline) [Automatizável ✅ / visual 👁]

#### Cenário 11 — Grupo agregado com “Ver cadernos”

**Ação humana:**
- [x] Em **“Eventos”**, localizar um grupo de prazo tracejado.
- [x] Confirmar o título no padrão **“N <tipo>”** e o subtítulo **“Ver cadernos”**.
- [x] Confirmar o ícone de corrente ao lado do título e a cor de destaque da borda esquerda.
- [x] Clicar no cartão do grupo.

**Referência técnica (para automação):**
- URL: `/calendario/?view=eventos&year=2024&month=8`
- Seletor: `#calendar-events-timeline [role="button"]:has-text("Ver cadernos")`
- Estado esperado: `tw-border-dashed`, `calendar-events-group-card--open` ao abrir o popover.
- Fixture: dois cadernos com o mesmo `deadline_type` e data.

#### Cenário 12 — Popover lista cadernos do grupo

**Ação humana:**
- [x] Após clicar no grupo, confirmar o popover com título do tipo/data e subtítulo **“N cadernos · <data>”**.
- [x] Confirmar que cada item mostra nome do caderno, disciplina/série e professores.
- [x] Rolar até o fim e confirmar o carregamento incremental (“Carregando mais cadernos…”), se houver mais de 25.
- [x] Clicar em um caderno e confirmar que o modal de prazo abre.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/deadline-groups/?date=2024-08-10&deadline_type=elaboration_end&limit=25&offset=0`
- Seletor: `#calendar-events-group-popover .calendar-group-popover__item`
- Estado esperado: `items[].title`, `items[].subjects`, `items[].teachers`; `has_more`.
- Fixture: 30 cadernos com o mesmo prazo (para testar paginação).

#### Cenário 13 — Grupo com um único caderno abre direto no modal

**Ação humana:**
- [x] Em um dia/tipo com apenas um caderno, clicar no cartão de prazo.
- [x] Confirmar que o popover **não** abre e o modal de detalhe do prazo abre diretamente.
- [x] Confirmar que o nome do caderno aparece no cartão (sem contador).

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/deadlines/<exam_uuid>/elaboration_end/`
- Seletor: `#calendar-event-detail-modal`
- Estado esperado: `groupMeta.isSingle == true`; modal com `kind == "deadline"`.
- Fixture: um único caderno no dia/tipo.

#### Cenário 14 — Eventos manuais continuam editáveis na timeline

**Ação humana:**
- [x] Localizar o evento manual **“Reunião pedagógica”** e clicar nele.
- [x] Abrir **“Editar”** e confirmar o modal CRUD original.
- [x] Fechar e confirmar que os prazos automáticos **não** exibem essa opção.

**Referência técnica (para automação):**
- URL: `/calendario/?view=eventos&year=2024&month=8`
- Seletor: `.calendar-event-actions-trigger[aria-label="Opções do evento"]`, `.calendar-event-actions-item--edit`
- Estado esperado: menu presente somente em `kind == "manual"`; prazos têm `read_only: true`.
- Fixture: `CalendarEvent` criado pelo usuário logado.

### 5.4 Aba Datas (grade mensal) [Automatizável ✅ / visual 👁]

#### Cenário 15 — Badges de prazo por dia

**Ação humana:**
- [x] Alternar para **“Datas”** e localizar o dia com prazos.
- [x] Confirmar um badge por tipo de prazo, com ponto colorido, rótulo curto (ex.: **“Elaboração”**, **“Revisão”**, **“Prova”**) e contagem quando houver mais de um caderno.
- [x] Em um dia com um único caderno, confirmar que o nome do caderno aparece no badge.

**Referência técnica (para automação):**
- URL: `/calendario/?view=datas&year=2024&month=8`
- Seletor: `#calendar-dates-grid .calendar-dates-group-badge`
- Estado esperado: `aria-label` contém tipo e “Ver os cadernos”; `groupMeta.short` e `count`.
- Fixture: cadernos com tipos distintos no mesmo dia.

#### Cenário 16 — Overflow “+N mais”

**Ação humana:**
- [x] Criar um dia com mais eventos/prazos do que o limite visual da célula.
- [x] Confirmar o botão **“+N mais”**.
- [x] Clicar e confirmar o popover com a lista extra.
- [x] Clicar em um item e confirmar a abertura do modal correto.

**Referência técnica (para automação):**
- URL: `/calendario/?view=datas&year=2024&month=8`
- Seletor: `.calendar-dates-overflow-trigger`; popover `#calendar-dates-overflow-popover`
- Estado esperado: `aria-label="Ver mais N eventos"`; itens `.calendar-dates-overflow-popover__item`.
- Fixture: múltiplos eventos manuais + prazos no mesmo dia.

#### Cenário 17 — Popover de grupo na grade

**Ação humana:**
- [x] Clicar em um badge de grupo com contagem > 1.
- [x] Confirmar o popover de cadernos (`N cadernos · data`).
- [x] Clicar em um caderno e confirmar o modal de prazo.
- [x] Fechar clicando fora e confirmar que o popover fecha sem fechar a página.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/deadline-groups/?date=...&deadline_type=...`
- Seletor: `#calendar-dates-group-popover .calendar-group-popover__item`
- Estado esperado: popover com role `dialog`; itens com `title`, contexto e professores.
- Fixture: dois cadernos no mesmo dia/tipo.

### 5.5 Modal de prazo e deep link [Automatizável ✅]

#### Cenário 18 — Modal read-only de prazo

**Ação humana:**
- [x] Em **“Eventos”**, clicar em um grupo de **um** caderno (ou em um item do popover).
- [x] Confirmar que o modal exibe:
  - [x] Título do prazo/subtítulo **“Prazos de cadernos · vem do caderno”**.
  - [x] Nome do caderno, data e **“até 23:59”** (ou hora quando o prazo for datetime).
  - [x] Disciplina, Série, Turmas, Professores e Unidade (quando preenchidos).
  - [x] Texto **“A data vem do caderno, na etapa Prazos. Para mudar, edite lá: o calendário acompanha.”**
- [x] Confirmar que **não** existem botões **“Editar”**, **“Duplicar”** ou **“Excluir”**.
- [x] Confirmar o botão laranja **“Abrir caderno”**.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/deadlines/<exam_uuid>/elaboration_end/`
- Seletor: `#calendar-event-detail-modal`; `#calendar-event-detail-title`; link `a:has-text("Abrir caderno")`
- Estado esperado: `read_only: true`, `can_edit: false`, `can_delete: false`, `source_note`, `open_action_url`.
- Fixture: caderno com `elaboration_deadline`.

#### Cenário 19 — Deep link de prazo

**Ação humana:**
- [x] Copiar a URL `/calendario/?view=eventos&year=2024&month=8&event=<exam_uuid>:elaboration_end`.
- [x] Abrir em nova aba autenticada.
- [x] Confirmar que o mês correto carrega e o modal do prazo abre automaticamente.
- [x] Confirmar que recarregar a página mantém o modal aberto.

**Referência técnica (para automação):**
- URL: `/calendario/?view=eventos&year=2024&month=8&event=<uuid>:elaboration_end`
- Seletor: `#calendar-event-detail-modal` visível
- Estado esperado: `initial_event_id` no contexto e chamada GET ao endpoint de detalhe.
- Fixture: prazo existente na data/mês.

#### Cenário 20 — Prazo de aplicação usa “Abrir aplicação”

**Ação humana:**
- [x] Abrir o detalhe de **Data da prova** (ou Divulgação de resultados/Correção/Envio de cartões) de um caderno com aplicação.
- [x] Confirmar o subtítulo **“Avaliação · vem da aplicação”**.
- [x] Confirmar o CTA **“Abrir aplicação”** e que ele leva à aplicação correta.
- [x] Confirmar o texto de origem **“A data vem do cadastro da aplicação…”**.
- [x] Para “Divulgação de resultados”, confirmar a hora real (ex.: “até 12:00”) quando o campo for datetime.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/deadlines/<exam_uuid>/application_date/?application_id=<application_uuid>`
- Seletor: CTA `a:has-text("Abrir aplicação")`
- Estado esperado: `header_subtitle`, `open_application_url`, `open_action_label`, `deadline_time_label`.
- Fixture: `Application` com `date`, `student_stats_permission_date`, `deadline_for_correction_of_responses`, `deadline_for_sending_response_letters`.

#### Cenário 21 — Erro de prazo inexistente mantém o modal aberto

**Ação humana:**
- [x] Abrir manualmente `/api/v2/calendar/deadlines/<uuid-inexistente>/elaboration_end/` ou um deep link inválido.
- [x] Confirmar que o modal exibe mensagem de erro legível e **não** fecha a página.
- [x] Confirmar que é possível fechar o modal e continuar navegando.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/deadlines/<uuid-inexistente>/elaboration_end/`
- Seletor: `#calendar-event-detail-modal` com texto de erro; status HTTP 404
- Estado esperado: `loadError = "Prazo não encontrado ou sem permissão para visualizar."`
- Fixture: nenhum (UUID aleatório).

### 5.6 Reflexo de alterações e escopo [Automatizável ✅]

#### Cenário 22 — Alterar prazo no caderno reflete no calendário

**Ação humana:**
- [x] Como coordenação, abrir `/provas/<uuid>/editar/`, seção **“Prazos”** → **“Prazos das etapas”**.
- [x] Alterar **“Elaboração”** → data **“até”** de 10/08/2024 para 28/08/2024 e salvar.
- [x] Voltar ao **“Calendário”** no mesmo mês e recarregar.
- [x] Confirmar que o grupo de fim da elaboração mudou para 28/08 e que 10/08 não exibe mais o prazo.
- [x] Navegar para julho e confirmar que não há prazo em julho.

**Referência técnica (para automação):**
- URL API: `/api/v2/calendar/month/?year=2024&month=8`
- Seletor: `#calendar-events-timeline` (data do grupo)
- Estado esperado: `elaboration_deadline` alterado no banco; feed reflete no próximo GET.
- Fixture: caderno com `elaboration_deadline` inicial.

#### Cenário 23 — Alterar data da aplicação e prazos de aplicação

**Ação humana:**
- [x] Abrir `/aplicacoes/<uuid>/editar` e alterar **“Data da aplicação”**.
- [x] Alterar também o prazo de correção e o envio de cartões, se disponíveis.
- [x] Voltar ao calendário e confirmar as novas datas nos tipos correspondentes.
- [x] Confirmar que os textos de origem apontam para a aplicação.

**Referência técnica (para automação):**
- URL API: `/api/v2/calendar/month/?year=2024&month=8`
- Seletor: grupos `deadline_type` em `application_date`, `correction`, `response_letters`
- Estado esperado: datas novas nos grupos; sem duplicação de eventos manuais.
- Fixture: `Application` com os três campos preenchidos.

#### Cenário 24 — Professor vê apenas prazos dos cadernos em que participa

**Ação humana:**
- [x] Logar como **professor** (`cloud.teacher@lize.local` no Cloud Lab) e abrir **“Calendário”**.
- [x] Confirmar que aparece o prazo de elaboração do caderno em que ele é professor.
- [x] Confirmar que **não** aparece o prazo de um caderno de outro professor/unidade.
- [x] Confirmar que o filtro **“Professor”** não é exibido para o perfil professor.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/month/?year=2024&month=8`
- Seletor: `#calendar-module-header .calendar-module-header-filter-trigger[aria-label^="Professor"]` ausente
- Estado esperado: apenas exames com `teacher_subjects__teacher == user.inspector`.
- Fixture: `Inspector(user=teacher)` + `TeacherSubject`/`ExamTeacherSubject`; segundo caderno sem vínculo.

#### Cenário 25 — Exceção de elaboração por professor

**Ação humana:**
- [x] No caderno, abrir a exceção de elaboração (ícone **“+”** ao lado do campo de elaboração) e definir uma data diferente para o professor.
- [x] Logar como esse professor e abrir o calendário: confirmar que ele vê a data da exceção.
- [x] Logar como coordenação e confirmar a exibição do prazo (uma ocorrência por professor com data distinta, conforme implementação atual).
- [x] Registrar em **Problemas Encontrados** se a leitura de negócio for “apenas a data mais distante” ou “um único prazo por caderno”.

**Referência técnica (para automação):**
- URL API: `/api/v2/calendar/deadlines/<exam_uuid>/elaboration_end/`
- Estado esperado: professor → `start_date == exception.date`; coordenação → `elaboration_deadline` global ou ocorrência por data de exceção.
- Fixture: `ExamDeadlineElaborationException(exam=exam, teacher=inspector, date=...)`.

### 5.7 Regressão e gates [Automatizável ✅]

#### Cenário 26 — CRUD de eventos manuais inalterado

**Ação humana:**
- [x] Como coordenação, clicar em **“Adicionar evento”**, preencher título/categoria/datas/participantes e salvar.
- [x] Confirmar que o evento aparece na timeline/grade.
- [x] Editar o evento, duplicar e excluir.
- [x] Confirmar que nenhum campo de “tipo de prazo de caderno” aparece no drawer.

**Referência técnica (para automação):**
- URL: `POST /api/v2/calendar-events/`, `PATCH/DELETE /api/v2/calendar-events/<uuid>/`
- Seletor: `#calendar-event-drawer`; `#calendar-event-title`
- Estado esperado: payload apenas com campos de `CalendarEvent`; resposta 201/204.
- Fixture: usuário com `add/change/delete_calendarevent`.

#### Cenário 27 — Cliente sem módulo de calendário

**Ação humana:**
- [x] Usar um cliente com `has_calendar=False`.
- [x] Confirmar que **“Calendário”** não aparece na sidebar.
- [x] Acessar `/calendario/` diretamente e confirmar o redirecionamento com a mensagem **“Cliente não possui este módulo”**.
- [x] Chamar `/api/v2/calendar/month/` e confirmar a recusa de acesso.

**Referência técnica (para automação):**
- URL: `/calendario/`; `/api/v2/calendar/month/?year=2024&month=8`
- Estado esperado: redirect 302 para `core:redirect_dashboard`; API 403.
- Fixture: `mixer.blend(Client, has_calendar=False)` + usuário com permissão.

#### Cenário 28 — Calendário de entregas do painel do professor inalterado

**Ação humana:**
- [x] Logar como professor e acessar o painel (`/dashboard/`).
- [x] Localizar a seção **“Calendário de entregas”**.
- [x] Navegar pelos meses e confirmar que as atividades e os deadlines aparecem como antes.
- [x] Confirmar que a tela não mudou de layout nem de comportamento.

**Referência técnica (para automação):**
- URL: `/dashboard/` (painel do professor)
- Seletor: seção com título **“Calendário de entregas”**
- Estado esperado: `analytics/api/calendar.py` e `routine_calendar` intocados; sem regressão visual.
- Fixture: professor com `Inspector` e atividades.

#### Cenário 29 — Permissões de calendário

**Ação humana:**
- [x] Como coordenação **sem** `calendar.view_calendarevent`, acessar `/calendario/` e confirmar a mensagem de permissão e o redirect.
- [x] Chamar `/api/v2/calendar/month/` e confirmar 403.
- [x] Como professor com apenas `view`, confirmar que não vê ações de criação/edição de eventos de coordenação.

**Referência técnica (para automação):**
- URL: `/api/v2/calendar/month/?year=2024&month=8`
- Estado esperado: 403 para usuário sem permissão; `canAdd=false` no contexto quando aplicável.
- Fixture: usuário sem permissões (`user_permissions.clear()`).

---

## 6. Visual and Layout Validation (Validação Visual e de Layout)

- [ ] Capturar screenshot do header com filtros **Categoria/Origem/Etapa de ensino/Disciplina/Professor** e contador.
- [ ] Capturar screenshot da aba **Eventos** com pelo menos um cartão manual sólido e um grupo de prazo tracejado.
- [ ] Capturar screenshot da aba **Datas** com badges de tipos diferentes no mesmo dia.
- [ ] Capturar screenshot do popover **“Ver cadernos”** com nomes longos de cadernos.
- [ ] Capturar screenshot do modal de prazo read-only e do modal de evento manual, lado a lado.
- [ ] Comparar com a referência visual do [lize-design #21](https://github.com/dioney/lize-design/pull/21) e com a seção **“UI / Referências”** de `design.md`.
- [ ] Testar em resolução intermediária **1333×1080** e em largura menor (ex.: 1280px e 1024px).
- [ ] Confirmar truncate em nomes de cadernos, disciplinas, professores e unidades nos cartões, chips e popover.
- [ ] Confirmar contraste e legibilidade das bordas tracejadas e cores de tipo.
- [ ] Confirmar que o contador e os filtros não quebram o header em telas estreitas.

---

## 7. Bugs and Observations (Problemas Encontrados)

> Registre os problemas com os alerts abaixo. Categorias: `[UX/UI]`, `[Backend Logic]`, `[Database]`, `[Spec Gap]`.

### Formato obrigatório de bug

1. **Title:** descrição clara da falha.
2. **Context/Root Cause:** por que acontece tecnicamente.
3. **Expected Behavior:** o que a UI/API deveria fazer.
4. **Workaround:** contorno temporário para não bloquear o roteiro.

> **[UX/UI] Exibição do popover de overflow de eventos não exibido como esperado**



### Pontos de atenção identificados antes da execução (validar, não presumir)

> [!WARNING]
> **[Spec Gap] Exceção de elaboração por professor não tem regra de produto fechada**
> - **Context/Root Cause:** a implementação gera ocorrência por professor no calendário quando há exceções com datas distintas. A OpenSpec deixou em aberto se o calendário deve mostrar um prazo por professor ou o mais distante. 

![](../evidencias/professores.png)
![](../evidencias/prazo_global.png)
![](../evidencias/exceção.png)
![](../evidencias/calendario.png)

> - **Expected Behavior:** depende de decisão de Produto (open question em `design.md`).
> - **Workaround:** usar o cenário 25 para documentar o comportamento real e decidir com Produto.
>
> [!WARNING]
> **[Database] Antes de registrar erro de schema, verifique o `models.py` da branch**
> - Se aparecer `IntegrityError`, `NotNullViolation` ou `UndefinedColumn`, confirme se o campo existe no modelo atual. Caso não exista, trate como **schema drift** de outra branch e **não** registre como bug desta feature. Não execute `DROP COLUMN` por conta própria.

---

## 8. Future Improvements & Tech Debt (Melhorias Futuras)

> [!NOTE]
> **Configuração por tipo de prazo (escola/unidade):** reavaliar com Produto se a ativação/desativação de tipos será uma nova capability. Hoje está fora do escopo (`proposal.md`, “Não-Objetivos”).

> [!NOTE]
> **Escopo temporal e planejamento do ano seguinte:** a OpenSpec não fechou se o calendário deve permitir navegar para o ano seguinte; o calendário de entregas do painel se limita ao ano corrente. Validar com Produto para o fluxo de planejamento.

> [!NOTE]
> **“Abrir caderno” direto na etapa Prazos:** hoje o CTA abre o detalhe do caderno (`exams_detail_new`). Se o objetivo é editar a data em um clique, avaliar deep link para a etapa **Prazos** (`exams_update`).

> [!NOTE]
> **Deduplicação de eventos manuais que repetem prazos automáticos:** a convivência é intencional, mas a escola pode querer identificar e limpar duplicatas. Avaliar um aviso no drawer/modal em ciclo futuro.

> [!NOTE]
> **Contagem distinta de cadernos vs ocorrências:** `event_count` soma ocorrências (por professor/aplicação), enquanto o grupo visual mostra contagem de ocorrências. Se Produto espera “N cadernos”, avaliar a distinção no copy do contador.

> [!NOTE]
> **Prazos por situação fora da tela de caderno:** parte dos `ExamReviewDeadline` (Diagramação, Revisão de texto etc.) só é criada por importação/rotina. Avaliar exposição na configuração do caderno.

---

## 8.1. Knowledge Base Notes (Mapeamento Contínuo de Usabilidade)

- [x] O arquivo de mapeamento foi nomeado refletindo exatamente o template HTML (Django) ou rota/componente (SPA Aluno), e não a View.

🔗 **[Ver Mapeamento de Tela](../docs/tests/usability/calendar_index.md)** · **[Ver KI Navegação (menu Calendário)](../KI_Navegacao.md)**

**Arquivos atualizados nesta sessão:**
- `.ai_qa_acervo/docs/tests/usability/calendar_index.md` — inclui endpoints do feed unificado, filtros do header, seletores de grupo/popover, modal read-only, deep links e fixtures de coordenação/professor.
- `.ai_qa_acervo/KI_Navegacao.md` — seção **Menu: Calendário** com rótulo real, gate de permissão, abas e rotas da API v2.

### Snippet de automação (Setup + UI)

```python
# tests/usability/test_calendar_notebook_deadlines.py
import datetime

from django.contrib.auth.models import Permission
from mixer.backend.django import mixer
from playwright.sync_api import Page, expect

from fiscallizeon.accounts.models import User
from fiscallizeon.calendar.models import CalendarEvent
from fiscallizeon.clients.models import Client, CoordinationMember, SchoolCoordination, Unity
from fiscallizeon.exams.models import Exam


def criar_cenario_calendario():
    client = mixer.blend(Client, has_calendar=True)
    unity = mixer.blend(Unity, client=client, name='Unidade Central')
    coordination = mixer.blend(SchoolCoordination, unity=unity)
    coordinator = mixer.blend(User, two_factor_enabled=False)
    mixer.blend(CoordinationMember, user=coordinator, coordination=coordination)
    for codename in (
        'view_calendarevent', 'add_calendarevent',
        'change_calendarevent', 'delete_calendarevent',
    ):
        coordinator.user_permissions.add(Permission.objects.get(codename=codename))

    exam = mixer.blend(
        Exam,
        name='Simulado QA',
        elaboration_deadline=datetime.date(2024, 8, 10),
    )
    exam.coordinations.add(coordination)

    event = mixer.blend(
        CalendarEvent,
        client=client,
        created_by=coordinator,
        title='Reunião QA',
        category=CalendarEvent.Category.PEDAGOGICAL,
        start_date=datetime.date(2024, 8, 12),
        end_date=datetime.date(2024, 8, 12),
        participants=[CalendarEvent.Participant.COORDINATION],
        is_personal=False,
    )
    event.unities.add(unity)
    return coordinator, exam


def test_prazo_de_caderno_no_calendario(page: Page, live_server, django_user_model):
    coordinator, exam = criar_cenario_calendario()
    page.goto(f'{live_server.url}/conta/login/')
    page.fill('input[name="username"]', coordinator.email)
    page.fill('input[name="password"]', '123456')
    page.click('button[type="submit"]')

    page.goto(f'{live_server.url}/calendario/?view=eventos&year=2024&month=8')
    expect(page.locator('#calendar-events-timeline')).to_contain_text('Ver cadernos')
    expect(page.locator('#calendar-module-header p[aria-live="polite"]')).to_contain_text('eventos em agosto')

    page.locator('#calendar-events-timeline [role="button"]:has-text("Ver cadernos")').first.click()
    expect(page.locator('#calendar-events-group-popover')).to_be_visible()
    expect(page.locator('#calendar-events-group-popover')).to_contain_text('Simulado QA')

    page.locator('#calendar-events-group-popover .calendar-group-popover__item').first.click()
    expect(page.locator('#calendar-event-detail-modal')).to_be_visible()
    expect(page.locator('#calendar-event-detail-modal')).to_contain_text('vem do caderno')
    expect(page.locator('#calendar-event-detail-modal a:has-text("Abrir caderno")')).to_be_visible()
```

> **Nota:** ajuste o seletor de login e a senha conforme o ambiente (Cloud Lab usa `CLOUD_LAB_PASSWORD` ou o default do template). O snippet acima assume login por e-mail/senha e 2FA desativado para o usuário de teste.

---

## 9. QA Retrospective (Retrospectiva de QA)

- **Principal gargalo durante o teste:**
- **Houve muitos vai-e-vem com o desenvolvedor?**
- **Como o fluxo de desenvolvimento/QA desta task poderia ter sido melhor?**
- **A OpenSpec antecipou os cenários que o ClickUp pedia?**
- **Os seletores e fixtures do mapeamento foram suficientes para automatizar?**

---

## 10. Sugestões de Melhorias para o Prompt V2 (Anotações para Discussão Futura)

- Reforçar no prompt a necessidade de comparar **critérios de aceite do ClickUp × não-objetivos da OpenSpec** e gerar automaticamente uma seção de divergência de escopo.
- Exigir que todo plano destaque `open questions` da OpenSpec que impactam teste manual (ex.: exceção de elaboração por professor).
- Padronizar a instrução de validação de pluralização/copy dinâmica em componentes de agregação.
- Incluir um checklist fixo de “réplica de leitura” para features que leem dados recém-editados.

<!-- Anotações de melhorias -->
```
