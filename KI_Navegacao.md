# KI Navegação: Sidebar e Menus Principais

> **Status:** Em construção contínua
> **Objetivo:** Mapear os rótulos REAIS da interface (Sidebar) para os respectivos caminhos/URLs no sistema, eliminando a adivinhação da IA na hora de instruir o QA humano ou criar testes Playwright.

---

## 📚 Menu: Cadernos
*(Mapeado a partir do perfil de Professor/Coordenador)*

Quando o usuário clica no item principal **Cadernos** na barra lateral, o dropdown revela as seguintes opções exatas:

| Rótulo Real na UI (Texto do link) | Ação / Destino Lógico | Observações |
|-----------------------------------|-----------------------|-------------|
| **Todos os cadernos** | Listagem geral de provas/cadernos disponíveis para o perfil. | Acesso primário para visualizar/editar cadernos globais. |
| **Listas de exercícios** | Listagem específica de listas de exercícios (homeworks). | URL geralmente usa `category=homework`. |
| **Solicitações de elaboração** | Fluxo de pedidos de criação de questões/provas. | |
| **Para você revisar** | Cadernos/Questões que aguardam revisão do usuário atual. | |
| **Revisões** | Histórico ou painel geral de revisões. | |

---

## 📝 Menu: Instrumentos Avaliativos
*(Mapeado a partir do perfil de Coordenador)*

| Rótulo Real na UI (Texto do link) | Ação / Destino Lógico | Observações |
|-----------------------------------|-----------------------|-------------|
| **Instrumentos Avaliativos** | Listagem principal de provas da escola (`/provas/?category=exam`). | Rótulo real usado para Coordenadores (o equivalente a "Todos os cadernos"). |

---

## 🏫 Menu: Aplicações
*(Mapeado a partir do perfil de Coordenador — validado no plano QA `feat/lista-ensalamento-por-turma-86ajvb3ka`)*

| Rótulo Real na UI (Texto do link) | Ação / Destino Lógico | Observações |
|-----------------------------------|-----------------------|-------------|
| **Ensalamento** | Listagem de ensalamentos (`/ensalamento/`) | Requer `client_has_distribution`. Dropdown da linha: **"Opções"** ➔ seção **"IMPRESSÃO"** ➔ **"Imprimir lista de pátio"** abre modal `#patioPrintConfig` (switch **"Separar lista por turma"**). |

Detalhe de seletores: `.ai_qa_acervo/docs/tests/usability/distribution_list.md` e `patio_list_by_class.md`.

---

## 📢 Menu: Notificações e Pesquisas NPS/CSAT
*(Mapeado a partir do perfil de Staff — validado na task ClickUp `CU-86akhtqav` / branch `feat/melhoria-relatorios-nps-csat-CU-86akhtqav`)*

| Rótulo Real na UI (Texto do link) | Ação / Destino Lógico | Observações |
|-----------------------------------|-----------------------|-------------|
| **Pesquisas NPS/CSAT** | Listagem de pesquisas de feedback (`/notificacoes/`) | Somente `user.is_staff`. Item do grupo "Gerenciamento" da sidebar (`sidebar-items/coordination.html`). Ativa em `notifications_list`, `nps_csat_create`, `nps_csat_update`, `notification_feedback_detail`. |
| **Nova Pesquisa** | Wizard de criação (`/notificacoes/nova/`) | 6 passos: Identidade → Público → Período → Disparo → Visualização → Revisão. |
| **Editar Pesquisa** | Wizard de edição (`/notificacoes/<uuid>/editar/`) | Restaura dados do wizard ao abrir. |
| **Feedbacks / Detalhes** | Lista de respostas de uma pesquisa (`/notificacoes/<uuid>/feedbacks/`) | Exibe KPIs, busca, filtros por nota/período/cliente, atalhos NPS (detratores/passivos/promotores), leitura e cópia do comentário, exportação CSV em `brand-600`. |

**Rotas da API (staff only):**
- `GET /notificacoes/api/admin/nps_csat/` — listagem de pesquisas (`notifications:api-admin-nps-csat-list`)
- `GET .../options/` — catálogo de opções (`api-admin-nps-csat-options`)
- `GET .../<uuid>/stats/` — estatísticas NPS/CSAT (`api-admin-nps-csat-stats`)
- `GET /notificacoes/api/admin/notification_feedback/<uuid>/` — respostas com filtros `q`, `rating_min`, `rating_max`, `created_from`, `created_to`, `with_feedback`, `client_id`, `year`, `ordering` (`api-notification-feedback-list`)
- `GET .../<uuid>/export/` — CSV streaming (`api-notification-feedback-export`)
- `GET .../<uuid>/kpis/nps/` e `.../kpis/csat/` — indicadores no recorte filtrado (`api-notification-feedback-nps-kpis`, `api-notification-feedback-csat-kpis`)

**Setup via mixer (fixture inicial para renderizar as telas):**
```python
from mixer.backend.django import mixer
from fiscallizeon.notifications.models import Notification

# Permissão obrigatória para ver qualquer tela do módulo: user.is_staff = True
notificacao = mixer.blend(
    Notification,
    category='survey',
    survey_type='nps',   # ou 'csat'
    trigger='create',
    model_name='study_material',
)
```

Detalhe de seletores DOM e ações da tela de feedbacks: `.ai_qa_acervo/docs/tests/usability/notification_user_feedback_list.md`.

*Nota para a IA:* Sempre que encontrar uma divergência entre o nome da View (`exams_list`) e o rótulo da UI, consulte este documento antes de pedir para o usuário clicar em "Provas" ou "Exames".

---

## 🎨 Menu: Configurações → Provas → Padrões de Impressão (Cabeçalho de Questão)

> **Status:** Registrado a partir da task ClickUp `CU-86ak8t23v` / branch `feat/estilos-questao-disciplina-area-CU-86ak8t23v` — validado no plano QA `QA_TEST_PLAN_feat_estilos-questao-disciplina-area-CU-86ak8t23v.md`.

| Rótulo Real na UI (Texto do link) | Ação / Destino Lógico | Observações |
|-----------------------------------|-----------------------|-------------|
| **Padrões de impressão** | Criar/editar padrão de impressão (`ExamPrintConfig`) com presets de cabeçalho de questão, cor institucional e ajustes granulares. | URLs: `/membros/padrao/configuracao/`, `/membros/padrao/configuracao/cadastrar/`, `/membros/padrao/configuracao/atualizar/<uuid:pk>/`. Views: `clients:print-configs-list/create/update`. |

### Fluxo validado (estilos visuais de cabeçalho de questão)

1. **Configurações → Provas → Padrões de impressão** → criar/editar padrão → seção *"Estilo Visual de Questão, Disciplina e Área"* (presets + cor + ajustes granulares).
2. **Instrumentos Avaliativos → Visualizar** (`/provas/<uuid>/visualizar`) → **Usar modelo** no Diagramador (`/provas/<uuid>/v2/diagramacao/`).
3. **Impressão** (`/provas/<uuid>/v2/imprimir/`) e malotes (`/aplicacoes/`, `/distribuicao/`) → herdam o estilo configurado.

---

## 📅 Menu: Calendário

> **Status:** Registrado a partir da task ClickUp `CU-86ak8z6uv` / branch `feat/conexao-calendario-eventos-CU-86ak8z6uv` — detalhe em `.ai_qa_acervo/docs/tests/usability/calendar_index.md`.

| Rótulo Real na UI (Texto do link) | Ação / Destino Lógico | Observações |
|-----------------------------------|-----------------------|-------------|
| **Calendário** | Módulo de eventos e prazos (`/calendario/`). | Visível apenas com `user.client_has_calendar` **e** `calendar.view_calendarevent` (sidebar de coordenação e professor). |
| **Datas** / **Eventos** | Alterna grade mensal e linha do tempo no header do módulo. | Query `?view=datas` / `?view=eventos`; preserva `year` e `month`. |
| **Adicionar evento** | Abre o drawer de evento manual (canto superior da página). | Não fica dentro de `#calendar-module-header`; requer `add_calendarevent`. |

**Rotas da API v2 (feed unificado):**
- `GET /api/v2/calendar/month/?year=&month=` — feed mensal + `event_count` (`api2:calendar-month-feed`)
- `GET /api/v2/calendar/timeline/?year=&month=&limit=&offset=` — timeline paginada (`api2:calendar-timeline-feed`)
- `GET /api/v2/calendar/filter-options/?kind=exam&q=` — busca remota de cadernos (`api2:calendar-filter-options`)
- `GET /api/v2/calendar/deadline-groups/?date=&deadline_type=` — popover “Ver cadernos” (`api2:calendar-deadline-groups`)
- `GET /api/v2/calendar/deadlines/<exam_uuid>/<deadline_type>/` — modal read-only (`api2:calendar-deadline-detail`)

**Deep link de prazo:** `/calendario/?view=eventos&year=YYYY&month=MM&event=<exam_uuid>:<deadline_type>` (manual continua `?event=<uuid>`).
