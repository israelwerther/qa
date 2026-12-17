# Mapeamento de usabilidade — `question_edit_base_texts_drawer.html`

Drawer **“Adicionar texto base”** do editor de questão (redesign, `?v=redesign`). Componente de conteúdo renderizado dentro de `question_edit_shell`; o casco (overlay, painel de 739px, header e rodapé) vem de `question_edit_drawer`. Estado e ações vivem em `question_edit_form_question_tab.js` (escopo Alpine da página).

## 1. URLs e Navegação

| Modo | URL Django | View name | Query params relevantes |
|------|------------|-----------|-------------------------|
| Criar questão (drawer) | `/questoes/cadastrar/?v=redesign` | `questions:questions_create` | — |
| Editar questão (drawer) | `/questoes/<uuid>/editar/?v=redesign` | `questions:questions_update` | — |
| Editar questão (popup) | `/questoes/<uuid>/editar/?v=redesign&is_popup=1&exam_question_id=<uuid>` | `questions:questions_update` | `is_popup=1`, `exam_question_id` |
| Criar com ETS | `/questoes/cadastrar/?v=redesign&exam_teacher=<uuid>` | `questions:questions_create` | `exam_teacher` |

**Navegação típica:**

1. Abrir o editor (`/questoes/<uuid>/editar/?v=redesign`).
2. Aba **“Questão”** → botão **“Adicionar texto base”** (ou **“Você selecionou N texto(s) base”**).
3. Drawer abre à direita via `openBaseTextsDrawer()`; fecha por `closeBaseTextsDrawer()`, `Esc` ou clique no overlay.

**Default sem `v=redesign`:** o editor legado usa o modal de texto-base antigo (`question_create_update.html`), **sem** `question_id` no PATCH — ver Seção 6.

## 2. Pré-requisitos para Automação (Fixtures e Permissões)

Padrão de `fiscallizeon/questions/tests/test_question_edit_redesign.py` (`_QuestionEditRedesignMixin`):

```python
from django.contrib.auth.models import Permission
from mixer.backend.django import mixer

from fiscallizeon.accounts.models import User
from fiscallizeon.clients.models import (
    Client, CoordinationMember, SchoolCoordination, Unity,
)
from fiscallizeon.classes.models import Grade
from fiscallizeon.inspectors.models import Inspector, InspectorCoordination, TeacherSubject
from fiscallizeon.questions.models import BaseText, Question, QuestionOption
from fiscallizeon.subjects.models import Subject

permissions = Permission.objects.filter(
    codename__in=['coordination', 'teacher', 'add_question', 'change_question', 'view_question']
)

client_obj = mixer.blend(
    Client,
    has_exam_elaboration=True,
    two_factor_enabled=False,
    use_internal_question_code=False,
)
unity = mixer.blend(Unity, client=client_obj)
coordination = mixer.blend(SchoolCoordination, unity=unity)
grade = mixer.blend(Grade)
subject = mixer.blend(Subject)

teacher_user = mixer.blend(User, two_factor_enabled=False, must_change_password=False)
teacher = mixer.blend(Inspector, user=teacher_user, inspector_type=Inspector.TEACHER)
mixer.blend(InspectorCoordination, inspector=teacher, coordination=coordination)
mixer.blend(TeacherSubject, teacher=teacher, subject=subject, active=True)
teacher_user.user_permissions.set(permissions)

question = mixer.blend(Question, grade=grade, subject=subject, created_by=teacher_user)
question.coordinations.add(coordination)
for i in range(4):
    mixer.blend(QuestionOption, question=question, is_correct=(i == 0))

base_text = mixer.blend(BaseText, created_by=teacher_user)
question.base_texts.add(base_text)
```

**Permissões:** `add_question`/`change_question`/`view_question`; o `BaseText` é isolado por `Client` e por `created_by`.

## 3. Seletores e Componentes de UI

### Gatilho no editor
- **Botão “Adicionar texto base” / “Você selecionou N texto(s) base”:** na aba **Questão** (`question_edit_tab_questao.html:116`); ação `openBaseTextsDrawer()`.
- **Contador:** derivado de `selectedBaseTexts.length`.

### Casco do drawer (`question_edit_drawer`)
- **Root:** `div[x-show="showBaseTextsDrawer"][role="dialog"][aria-modal="true"]`, `tw-fixed tw-inset-0 tw-z-50` — **sem `id` estável** (dívida técnica).
- **Overlay:** `div.tw-absolute.tw-inset-0.tw-bg-gray-900/40` (`@click="closeBaseTextsDrawer()"`).
- **Painel:** `div.tw-max-w-[739px]` com `x-transition` de slide.
- **Header:** `h2` com texto **“Adicionar texto base”**; botão de fechar (ícone X).
- **Corpo:** `div.tw-flex-1.tw-overflow-y-auto.tw-px-8.tw-py-8`.
- **Rodapé:** visível quando `addBaseText` (estado de formulário).

### Estado “selecionar” (`x-show="!addBaseText"`)
- **Título:** `h3` **“Textos base disponíveis”**.
- **Criar:** `button:has-text("Cadastrar novo texto")` → `startCreationNewBaseText()`.
- **Busca:** `input[type="search"][placeholder="Buscar texto por título"]`, `x-model="searchBaseText"`, `@input.debounce.800ms="searchBaseTexts()"` (só busca com 2+ caracteres).
- **Selecionados sem resultado de busca:** bloco **“Texto(s) base utilizado(s) nesta questão”** com badge contando `selectedBaseTexts.length`; botão **“Não usar este texto”** → `selectBaseText(baseText)`.
- **Lista:** `template x-for="baseText in baseTextsDrawerList()"`; título `x-text="baseText.title"`, preview `baseTextPlainPreview`, **“Exibir texto completo”** quando `baseTextHasLongContent`.
- **Ações por item:** `button[title="Editar"]` → `selectToEditBaseText`; `button[title="Excluir"]` (só quando `baseText.can_delete`) → `deleteBaseText`; aviso **“Desvincule o texto das questões e solicitações antes de excluí-lo.”** quando `can_delete === false`.
- **Alternar seleção:** `button:has-text("Adicionar na questão")` / **“Não usar este texto”**; classes condicionais `tw-bg-[#FF6900]` (não selecionado) vs `tw-border tw-bg-white`.
- **Vazio:** `Não há textos base disponíveis`.
- **Indicador de já vinculado:** ícone check `tw-text-emerald-600` quando `baseTextCheckExist(baseText)`.

### Estado “cadastrar/editar” (`x-show="addBaseText"`)
- **Título:** `x-text="editBaseText ? 'Editar texto base' : 'Cadastrar novo texto'"`.
- **Nome do assunto:** `#base-title` (máx. 100), `x-model="newBaseText.title"`.
- **Alerta de obrigatórios:** bloco âmbar **“Todos os campos são obrigatórios!”** quando `alertRequiredFieldBaseText`.
- **Conteúdo:** `{{ form_base_texts.text }}` → textarea `#id_new_base_text`, inicializado como TinyMCE (`ensureNewBaseTextEditor`).
- **Rodapé:** **“Voltar para a lista”** (`btnCancelBaseText()`), **“Salvar texto”** (`createBaseText()`, `x-show="!editBaseText"`), **“Atualizar”** (`updateBaseTextEdit()`, `x-show="editBaseText"`); ambos desabilitados quando `!validValueBaseText()`.

### Estado reativo (Alpine)
- `selectedBaseTexts`, `originalSelectedBaseTexts`, `baseTextQuestionId` (= `cfg.objectPk`), `baseTexts`, `baseTextFounds`, `newBaseText`, `searchBaseText`, `addBaseText`, `editBaseText`, `alertRequiredFieldBaseText`, `showBaseTextsDrawer`.
- **Sync pós-salvamento:** `syncBaseTextAfterSave(updated, originalId)` troca o item em `baseTexts`, `baseTextFounds`, `selectedBaseTexts` e `currentData.baseTexts` pelo UUID retornado (copy-on-edit).

## 4. API Routes, Eventos e Comportamento de Lifecycle

- **Listar/buscar:** `GET /questoes/api/texto_base/listar/adicionar/` (`questions:base_text_list_create`), opcional `?search=<termo>`.
- **Criar:** `POST /questoes/api/texto_base/listar/adicionar/` com `{title, text}`; resposta inclui o `BaseText` criado (já entra em `selectedBaseTexts`).
- **Editar:** `PUT /questoes/api/texto_base/editar/remover/<uuid>/` (`questions:base_text_retrive_update_destroy`) com `{title, text, question_id}`; `question_id = baseTextQuestionId` aciona o copy-on-edit quando o texto é de outro dono/compartilhado.
- **Excluir:** `DELETE /questoes/api/texto_base/editar/remover/<uuid>/`; falha se `can_delete === false` (vinculado a questão/solicitação).
- **Eventos de UI:** SweetAlert de sucesso/erro em create/update/delete; erro de update exibe **“Não foi possível atualizar o texto-base. Verifique se ele está vinculado a esta questão.”**
- **Persistência na questão:** a seleção só é persistida no submit do formulário da questão (`selectedBaseTexts` → `base_texts`), não a cada toggle.

## 5. Grafo de Dependências e Impacto Cruzado (Upstream & Downstream)

- **⬆️ Entrada:** o drawer lê o acervo do usuário e os textos vinculados à questão (`cfg.selectedBaseTexts`). O mesmo `BaseText` pode estar em `ExamTeacherSubject.base_texts` (solicitação PAS) e em `Question.base_texts`.
- **⬇️ Consumidores diretos:**
  - 🔗 [question_create_update_redesign.md](./question_create_update_redesign.md) — tela que hospeda o drawer.
  - 🔗 [exam_request_teacher_subject_edit_new.md](./exam_request_teacher_subject_edit_new.md) — modal `#modalBaseText` do professor (mesmo copy-on-edit, `question_id`).
  - 🔗 [exam_request_create_update_new.md](./exam_request_create_update_new.md) — drawer da solicitação PAS (cria/edita o `BaseText` de origem).
  - 🔗 [exam_print.md](./exam_print.md) / [exam_preview.md](./exam_preview.md) — impressão e preview consomem `Question.base_texts`.
- **🚫 Telas irmãs descontinuadas:** `question_create_update.html` (legado, sem `v=redesign`) — **não replicar alterações nem incluir em diffs de QA**, exceto o cenário de regressão documentado na Seção 6.

## 6. Armadilhas Conhecidas e Cruzamentos Obrigatórios de QA (Histórico de Reviews)

- **[CU-86ak8uxku — Copy-on-edit sem `question_id`]:** o editor **legado** (`question_create_update.html:3105`, `question_create_update_new.html:3121`) faz PATCH de `BaseText` **sem** `question_id`. Para texto de outro dono, a API agora responde **403 “O texto não pertence à questão informada.”**. No redesign o `question_id` é enviado (`baseTextQuestionId`) e a cópia é sincronizada — testar sempre pelo `?v=redesign`.
- **[CU-86ak8uxku — `baseTextQuestionId` em criação]:** ao **criar** questão, `cfg.objectPk` é vazio; editar um texto de outro dono nesse estado deve falhar com 403 (comportamento esperado). Validar que a mensagem é legível.
- **[CU-86ak8uxku — `can_delete`]:** a lixeira só aparece com `baseText.can_delete`; o backend exige `not question_set.exists() and not exam_teacher_subjects.exists()`. Testar exclusão bloqueada com o texto vinculado a uma solicitação PAS.
- **[CU-86ak8uxku — Root sem `id`]:** o drawer compartilhado não expõe `id` estável; automação deve ancorar em `role="dialog"` + `h2:has-text("Adicionar texto base")`. Dívida técnica registrada no plano de QA.
- **[Review CU-86akta6jf — Escopo mínimo]:** não reorganizar o drawer nem alterar estilos de outros drawers ao mexer neste componente; o casco é compartilhado.
- **[Review CU-86akta6jf — Purga do Tailwind]:** confirmar classes em `fiscallizeon/core/static/tw/tw.css` antes de usar utilitários novos (ex.: variantes `sm:` inexistentes quebram o grid).
