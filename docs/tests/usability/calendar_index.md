# Mapeamento de Usabilidade e Elementos DOM — Módulo de Calendário Escolar

> **Template associado:** `fiscallizeon/calendar/templates/calendar/calendar_index.html`
> **Componentes associados:**
> - `fiscallizeon/calendar/components/calendar_module_header/calendar_module_header.html`
> - `fiscallizeon/calendar/components/calendar_events_timeline/calendar_events_timeline.html`
> - `fiscallizeon/calendar/components/calendar_dates_grid/calendar_dates_grid.html`
> - `fiscallizeon/calendar/components/calendar_event_drawer/calendar_event_drawer.html`
> - `fiscallizeon/calendar/components/calendar_event_detail_modal/calendar_event_detail_modal.html`
> - `fiscallizeon/calendar/components/calendar_async_state/`
> - `fiscallizeon/calendar/components/calendar_shared/calendar_shared.js`

---

## 1. URLs e Navegação

| Tela / Recurso | URL exata | Método | Permissões / Gate |
|---|---|---|---|
| Módulo Calendário (Web) | `/calendario/` | GET | `LoginRequired2FAMixin`, `CheckHasPermission(COORDINATION, TEACHER)`, `client.has_calendar=True`, `calendar.view_calendarevent` |
| Deep Link de Evento Manual | `/calendario/?event=<uuid>` | GET | Mesmas permissões da página web + permissão de leitura do evento |
| Deep Link de Prazo | `/calendario/?view=eventos&year=YYYY&month=MM&event=<exam_uuid>:<deadline_type>` | GET | Mesmas permissões da página web + escopo de visibilidade do caderno |
| Filtro de Visualização | `/calendario/?view=eventos` ou `/calendario/?view=datas` | GET | Mesmas permissões web |
| Período | `/calendario/?year=YYYY&month=MM` | GET | Mesmas permissões web |
| API Feed Mensal Unificado | `/api/v2/calendar/month/?year=YYYY&month=MM` | GET | `CsrfExemptSessionAuthentication`, `CalendarEventPermission`, `view_calendarevent`, `client.has_calendar=True`; aplica filtros e escopo coordenação/professor |
| API Feed da Timeline | `/api/v2/calendar/timeline/?year=YYYY&month=MM&limit=20&offset=0` | GET | Mesmas permissões do feed mensal |
| API Opções de Filtro (busca remota) | `/api/v2/calendar/filter-options/?kind=exam&q=<termo>` | GET | Mesmas permissões do feed mensal |
| API Grupo de Prazos (popover) | `/api/v2/calendar/deadline-groups/?date=YYYY-MM-DD&deadline_type=<tipo>&limit=25&offset=0` | GET | Mesmas permissões do feed mensal |
| API Detalhe de Prazo | `/api/v2/calendar/deadlines/<exam_uuid>/<deadline_type>/` | GET | Mesmas permissões do feed mensal; para tipos de aplicação aceita `?application_id=<uuid>` |
| API Listagem de Eventos Manuais | `/api/v2/calendar-events/?year=YYYY&month=MM` | GET | `view_calendarevent`, `client.has_calendar=True` |
| API Criação de Evento Manual | `/api/v2/calendar-events/` | POST | `add_calendarevent` (ou professor com `view_calendarevent` criando evento pessoal) |
| API Detalhes de Evento Manual | `/api/v2/calendar-events/<uuid>/` | GET | `view_calendarevent`, evento do mesmo cliente e com visibilidade permitida |
| API Atualização de Evento Manual | `/api/v2/calendar-events/<uuid>/` | PUT / PATCH | `change_calendarevent`, restrito ao autor (`created_by == request.user`) |
| API Exclusão de Evento Manual | `/api/v2/calendar-events/<uuid>/` | DELETE | `delete_calendarevent`, restrito ao autor (`created_by == request.user`) |
| Página de edição de prazos do caderno | `/provas/<uuid>/editar/` → seção **Prazos** → **Prazos das etapas** | GET/POST | Permissões de edição do caderno |
| Página de edição da aplicação | `/aplicacoes/<uuid>/editar` | GET/POST | Permissões de edição da aplicação |

### Tipos de prazo (`deadline_type`)

`elaboration_end`, `review_end`, `release_elaboration`, `student_results`, `correction`, `response_letters`, `application_date` e `situation_<exam_status>` (prazos de `ExamReviewDeadline`).

- Tipos de aplicação (modal abre **“Abrir aplicação”**): `application_date`, `student_results`, `correction`, `response_letters`.
- Tipos de caderno (modal abre **“Abrir caderno”**): os demais.

### Query string do feed

`year`, `month`, `category`, `origin` (`school` ou `notebook_deadlines`), `stage`, `subject`, `teacher`, `deadline_type`, `unity`, `grade`, `school_class`, `exam`.

---

## 2. Pré-requisitos para Automação (Fixtures e Permissões)

### Permissões Necessárias
1. **Gate Comercial (`Client.has_calendar`):** O `Client` vinculado ao usuário MUST estar com `has_calendar = True`. Sem isso, a sidebar esconde **“Calendário”** e a view redireciona com a mensagem de módulo indisponível.
2. **Permissões de Modelo Django:**
   - Visualização: `calendar.view_calendarevent` (obrigatória também para os endpoints de prazos).
   - Criação: `calendar.add_calendarevent` (professores com `view_calendarevent` criam eventos pessoais).
   - Edição: `calendar.change_calendarevent` (autor do evento).
   - Exclusão: `calendar.delete_calendarevent` (autor do evento).
3. **Membro de Coordenação ou Professor:**
   - Coordenador: `CoordinationMember` vinculado a `SchoolCoordination` da `Unity` do cliente.
   - Professor: `Inspector` vinculado ao `User`; os prazos vêm de `teacher_subjects__teacher`/`ExamTeacherSubject` do usuário.
   - O filtro **“Professor”** só aparece para coordenação (não para professor).

### Setup de Dados em Python (Mixer)
```python
import datetime
from django.contrib.auth.models import Permission
from mixer.backend.django import mixer

from fiscallizeon.accounts.models import User
from fiscallizeon.applications.models import Application
from fiscallizeon.calendar.models import CalendarEvent
from fiscallizeon.clients.models import Client, Unity, SchoolCoordination, CoordinationMember
from fiscallizeon.exams.enums import ExamEnums
from fiscallizeon.exams.models import Exam, ExamReviewDeadline
from fiscallizeon.inspectors.models import Inspector

# 1. Cliente com Módulo Calendário Habilitado
client = mixer.blend(Client, has_calendar=True)
unity = mixer.blend(Unity, client=client, name="Unidade Central")
coordination = mixer.blend(SchoolCoordination, unity=unity)

# 2. Usuário Coordenador com Permissões de Calendário
coordinator = mixer.blend(User, two_factor_enabled=False)
mixer.blend(CoordinationMember, user=coordinator, coordination=coordination)
for codename in ('view_calendarevent', 'add_calendarevent', 'change_calendarevent', 'delete_calendarevent'):
    coordinator.user_permissions.add(Permission.objects.get(codename=codename))

# 3. Professor com escopo de caderno
teacher = mixer.blend(User, two_factor_enabled=False)
teacher.user_permissions.add(Permission.objects.get(codename='view_calendarevent'))
inspector = mixer.blend(Inspector, user=teacher)
inspector.coordinations.add(coordination)

# 4. Caderno com prazos automáticos
exam = mixer.blend(
    Exam,
    name="Simulado Agosto",
    elaboration_deadline=datetime.date(2024, 8, 10),
    review_deadline=datetime.date(2024, 8, 15),
    release_elaboration_teacher=datetime.date(2024, 8, 5),
)
exam.coordinations.add(coordination)

# 5. Aplicação com datas de aplicação/correção/cartões
application = mixer.blend(
    Application,
    exam=exam,
    date=datetime.date(2024, 8, 20),
    deadline_for_correction_of_responses=datetime.date(2024, 8, 25),
    deadline_for_sending_response_letters=datetime.date(2024, 8, 30),
)

# 6. Prazo de produção por situação (ExamReviewDeadline)
mixer.blend(
    ExamReviewDeadline,
    client=client,
    exam=exam,
    exam_status=ExamEnums.SEND_REVIEW,
    start_date=datetime.date(2024, 8, 1),
    end_date=datetime.date(2024, 8, 18),
)

# 7. Evento Institucional da Coordenação
today = datetime.date(2024, 8, 12)
event_coord = mixer.blend(
    CalendarEvent,
    client=client,
    created_by=coordinator,
    title="Reunião Geral Pedagógica",
    category="pedagogical",
    start_date=today,
    end_date=today,
    start_time=datetime.time(14, 0),
    end_time=datetime.time(16, 0),
    participants=["coordination", "teachers"],
    is_personal=False,
    location="Auditório Principal",
    description="Alinhamento pedagógico sobre o cronograma de avaliações do bimestre."
)
event_coord.unities.add(unity)
```

> **Réplica de leitura:** o feed é recalculado a cada GET. Em ambiente com réplicas, alterações recém-gravadas no caderno/aplicação podem não aparecer imediatamente. Recarregue/avançe e volte de mês antes de registrar bug.

---

## 3. Seletores DOM e Ações

### 3.1. Navegação e Header do Módulo (`calendar_module_header`)
- **Container Principal:** `#calendar-module-header`
- **Rótulo do Período:** `#calendar-module-header h2` (ex.: “Agosto 2024”) — observação: é `h2`, não `h1`.
- **Botão Mês Anterior:** `#calendar-module-header button[aria-label="Mês anterior"]`
- **Botão Próximo Mês:** `#calendar-module-header button[aria-label="Próximo mês"]`
- **Contador:** `#calendar-module-header p[aria-live="polite"]` (texto `"{N} evento(s) em {mês}"`)
- **Alternador de Visualização (Toggle):**
  - **Aba “Datas”:** `#calendar-module-header button:has-text("Datas")` (estado em `aria-pressed`)
  - **Aba “Eventos”:** `#calendar-module-header button:has-text("Eventos")` (estado em `aria-pressed`)
- **Botão Adicionar Evento:** fica no cabeçalho da **página** (`calendar_index.html`), não no header do módulo: botão laranja com texto **“Adicionar evento”** (visível quando `can_add=True`).

#### Filtros primários (multi-select)
- **Gatilho por filtro:** `.calendar-module-header-filter-trigger` com `aria-label` iniciando por `Categoria:`, `Origem:`, `Etapa de ensino:`, `Disciplina:` ou `Professor:`.
- **Painel aberto:** `.calendar-module-header-ms-panel` (`role="dialog"`); variante alinhada à direita: `.calendar-module-header-ms-panel--right`.
- **Busca interna:** `.calendar-module-header-ms-search__input`
- **Opção/checkbox:** `.calendar-module-header-ms-checkbox`; rótulo `.calendar-module-header-ms-option__label`; linha `.calendar-module-header-ms-option`
- **Rodapé do painel:** `.calendar-module-header-ms-footer`; limpar o filtro atual: `.calendar-module-header-ms-clear`

#### Filtros avançados
- **Gatilho “Filtros”:** `.calendar-module-header-filter-advanced` (estado ativo: `--active`)
- **Painel:** `.calendar-module-header-ms-panel--advanced` (`aria-label="Filtros avançados"`)
- **Campo:** `.calendar-module-header-adv-field`; rótulo `.calendar-module-header-adv-field__label`; gatilho `.calendar-module-header-adv-trigger`
- **Caixa de opções:** `.calendar-module-header-adv-box`
- **Dica de busca/lista vazia:** `.calendar-module-header-adv-hint` (“Buscando cadernos...”, “Nenhum resultado”)
- **Limpar todos os avançados:** `.calendar-module-header-filter-clear-all` (texto “Limpar filtros avançados”)

#### Chips de filtros aplicados
- **Chip:** `.calendar-module-header-chip`; texto `.calendar-module-header-chip__text`; remover `.calendar-module-header-chip__remove` (`aria-label="Remover filtro ..."`)
- **Limpar todos:** `.calendar-module-header-chips-clear` (texto “Limpar filtros”)

### 3.2. Visualização Linha do Tempo (`calendar_events_timeline`)
- **Container Principal:** `#calendar-events-timeline`
- **Estado Vazio:** texto **“Nenhum evento neste período”** dentro de `#calendar-events-timeline`; inclui botão **“Adicionar evento”** quando `can_add`.
- **Grupo de Data (Cabeçalho do Dia):** primeiro `div.tw-space-y-3` de cada dia; rótulo `.tw-text-base.tw-font-medium` dentro da timeline.
- **Cards de Evento Manual:** `#calendar-events-timeline [role="button"]` (cards sem `isDeadlineGroup`)
- **Cards de Prazo (tracejados):** `#calendar-events-timeline [role="button"]` com classe `tw-border-dashed`; ícone de corrente com `aria-label="vem do caderno"` ou `"vem da aplicação"`.
- **Subtítulo “Ver cadernos”:** `p` com texto **“Ver cadernos”** dentro do card de grupo (`count > 1`).
- **Grupo aberto:** `.calendar-events-group-card--open` no card.
- **Popover “Ver cadernos”:** `#calendar-events-group-popover` (`role="dialog"`)
  - Título: `.calendar-group-popover__title`
  - Subtítulo (`N cadernos · data`): `.calendar-group-popover__subtitle`
  - Estados: `.calendar-group-popover__state` (carregando/erro)
  - Lista: `.calendar-group-popover__list`; item `.calendar-group-popover__item`; nome `.calendar-group-popover__item-name`; contexto/professores `.calendar-group-popover__item-line`
  - Rodapé de paginação: `.calendar-group-popover__list-footer`
- **Menu de Ações do Card Manual (3 Pontos):**
  - Gatilho: `.calendar-event-actions-trigger` (`aria-label="Opções do evento"`)
  - Menu: `.calendar-event-actions-menu`
  - Item “Visualizar”: `.calendar-event-actions-item:has-text("Visualizar")`
  - Item “Editar”: `.calendar-event-actions-item--edit`
  - Item “Duplicar”: `.calendar-event-actions-item:has-text("Duplicar")`
  - Item “Excluir”: `.calendar-event-actions-item--delete`
  - Prazos automáticos **não** exibem esse menu (read-only).
- **Paginação da timeline:** spinner em `#calendar-events-timeline` quando `hasMoreTimeline` (gatilho por scroll).

### 3.3. Visualização Grade Mensal (`calendar_dates_grid`)
- **Container Principal:** `#calendar-dates-grid`
- **Células dos Dias:** `#calendar-dates-grid .tw-grid-cols-7 > div`
- **Eventos Manuais:** `button.tw-block.tw-w-full` dentro da célula (com `title` do tooltip)
- **Badge de Prazo:** `.calendar-dates-group-badge`
  - Wrapper: `.calendar-dates-group-badge-wrap` (aberto: `--open`)
  - Ponto colorido: `.calendar-dates-group-badge__dot`
  - Rótulo curto: `.calendar-dates-group-badge__label` (ex.: “Elaboração”, “Revisão”, “Prova”)
  - Contagem: `.calendar-dates-group-badge__count` (quando `count > 1`)
  - Nome do caderno: `.calendar-dates-group-badge__exam` (quando `isSingle`)
  - `aria-label`: `"{N} {plural}. Ver os cadernos"` ou `"{label}: {caderno}"`
- **Gatilho de Mais Eventos (Overflow):** `.calendar-dates-overflow-trigger` (texto `+N mais`, `aria-label="Ver mais N eventos"`)
- **Popover de Overflow:** `#calendar-dates-overflow-popover` (itens `.calendar-dates-overflow-popover__item`)
- **Popover de Grupo na Grade:** `#calendar-dates-group-popover` (mesma estrutura `.calendar-group-popover__*`)

### 3.4. Drawer Lateral de Criação e Edição (`calendar_event_drawer`)
- **Container Principal:** `#calendar-event-drawer`
- **Painel do Drawer:** `#calendar-event-drawer-panel`
- **Título do Drawer:** `#calendar-event-drawer-title` (“Novo evento” ou “Editar evento”)
- **Botão Fechar:** `#calendar-event-drawer button[aria-label="Fechar"]`
- **Campos de Formulário:**
  - **Título:** `input#calendar-event-title`
  - **Checkbox Evento Pessoal:** `input#calendar-event-is-personal` (apenas coordenação)
  - **Select de Unidades:** `select#calendar-event-unities` (visível apenas com múltiplas unidades)
  - **Categoria (Select):** `select#calendar-event-category` (Pedagógico, Administrativo, Avaliação, Feriado)
  - **Data e Hora Inicial:** `input#calendar-event-start-datetime`
  - **Data e Hora Final:** `input#calendar-event-end-datetime`
  - **Público / Participantes (Checkboxes):**
    - Professores: `input.calendar-event-drawer-checkbox-input[value="teachers"]`
    - Coordenação: `input.calendar-event-drawer-checkbox-input[value="coordination"]`
    - Alunos: `input.calendar-event-drawer-checkbox-input[value="students"]`
    - Responsáveis: `input.calendar-event-drawer-checkbox-input[value="guardians"]`
  - **Local:** `input#calendar-event-location`
  - **Descrição:** `textarea#calendar-event-description`
- **Botão de Submissão:** `#calendar-event-drawer button[type="submit"]` (“Adicionar Evento” ou “Salvar evento”)

### 3.5. Modal de Detalhes (`calendar_event_detail_modal`)
- **Container Principal:** `#calendar-event-detail-modal`
- **Título:** `#calendar-event-detail-title`
- **Subtítulo (prazo):** `p` no cabeçalho com texto **“Prazos de cadernos · vem do caderno”** ou **“Avaliação · vem da aplicação”**
- **Botão Fechar:** `#calendar-event-detail-modal button[aria-label="Fechar modal de evento"]`
- **Erro de carregamento:** bloco `#calendar-event-detail-modal .tw-border-red-200` (texto “Prazo não encontrado ou sem permissão para visualizar.” / “Prazo inválido.”)
- **Estado de carregamento:** texto **“Carregando evento...”**

#### Prazo automático (read-only)
- **Metadados:** `Disciplina`, `Série`, `Turmas`, `Professores`, `Unidade` em `dl` com `dt`/`dd`
- **Data:** ícone de calendário + `formatDateShort`; **Hora-limite:** `deadline_time_label` (ex.: “até 23:59” ou “até 12:00”)
- **Nota de origem:** `p` com `event.source_note`
- **CTA:** link laranja `#calendar-event-detail-modal a.tw-bg-orange-500` com texto **“Abrir caderno”** ou **“Abrir aplicação”** (`aria-disabled` quando sem URL)
- **Ações ocultas:** **“Duplicar”**, **“Excluir”**, **“Editar”**, **“Compartilhar”** não aparecem para prazos.

#### Evento manual
- **Botão Compartilhar:** `#calendar-event-detail-modal button:has-text("Compartilhar")` (muda para “Link copiado!”)
- **Botão Editar:** `#calendar-event-detail-modal button:has-text("Editar")` (visível para o autor)
- **Duplicar:** `#calendar-event-detail-modal button[aria-label="Duplicar evento"]`
- **Excluir:** `#calendar-event-detail-modal button[aria-label="Excluir evento"]`
