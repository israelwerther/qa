## 0. Metadata (Metadados de QA)

| Campo | Valor |
|---|---|
| **Data:** | 2026-12-03 |
| **Branch:** | `feat/texto-base-solicitacao-pas-CU-86ak8uxku` |
| **ClickUp:** | [Texto-base na solicitação PAS](https://app.clickup.com/t/86ak8uxku) (`86ak8uxku`) |
| **Natureza da Tarefa:** | `[Business Feature]` |
| **Área da Feature:** | Solicitação ao professor / Elaboração de questões / Textos-base (PAS) |
| **Nível de Risco:** | Alto (M2M novo, copy-on-edit, dados compartilhados entre coordenação e professores, isolamento multi-tenant) |
| **Qualidade da OpenSpec:** | ⭐⭐⭐⭐⭐ (proposal, design, 2 specs e tasks completos; `references/` com mockups reais. Pendente apenas a task 7.4 — `predeploy.sh`/gate 90%) |

---

## 1. Summary of Changes (Resumo das Alterações)

- **Modelo — vínculo da solicitação (`fiscallizeon/exams/models.py:3497`):**
  - Novo M2M `ExamTeacherSubject.base_texts` (`blank=True`, `related_name='exam_teacher_subjects'`) para `questions.BaseText`.
  - Migration `fiscallizeon/exams/migrations/0224_examteachersubject_base_texts.py`.
  - Sem `HistoricalRecords` neste ciclo.
- **Modelo — exclusão protegida (`fiscallizeon/questions/models.py:1101`):**
  - `BaseText.can_delete` passa a considerar também `exam_teacher_subjects` (antes só `question_set`).
- **Serializers da solicitação (`fiscallizeon/exams/serializers/exams.py`):**
  - `ExamTeacherSubjectCreateSimpleSerializer` (~L.939): aceita `base_texts` (IDs) e `new_base_text` (título + HTML), cria o `BaseText` com `created_by=request.user`, faz `instance.base_texts.set(...)` em transação.
  - `ExamTeacherSubjectUpdateSimpleSerializer` (~L.856): aceita `base_texts`/`new_base_text`, valida gate PAS, valida `created_by` e persiste o M2M no update.
  - `ExamSerializer.to_internal_value` (~L.732) mapeia `is_pas_assessment` (boolean do front) para `exam_format` (`1` = PAS, `0` = STANDARD).
- **API da solicitação (`fiscallizeon/exams/api/exams.py`):**
  - `create_exam_teacher_subject` (~L.1559) e o fluxo de múltiplas disciplinas (~L.1644) persistem `base_texts`/`new_base_text`.
  - `update_exam_teacher_subject` (~L.1769) usa o serializer de update e persiste o M2M.
  - O create do caderno passa `context={'request': self.request}` ao serializer e **re-lança** a exceção quando o payload traz `base_texts`/`new_base_text` (~L.1194), garantindo 4xx em vez de engolir o erro.
- **API de `BaseText` (`fiscallizeon/questions/api/base_texts.py`):**
  - `get_queryset` (~L.50) ampliado: dono, coordenação do mesmo `Client`, professor via `ExamTeacherSubject` PAS e via questão de caderno PAS (inclui `source_exam_teacher_subject`).
  - `update` (~L.73): quando o texto é de outro usuário ou está compartilhado com outras questões/solicitação PAS, cria cópia via `clone_base_text_for_question` e reassocia à questão; exige `question_id`/`exam_question_id` válido, senão 403.
  - `destroy` (~L.130): só o dono exclui e apenas se `can_delete`.
- **Serviço (`fiscallizeon/questions/services/base_text_service.py:4`):**
  - `clone_base_text_for_question(base_text, question, user, title, text)`: cria novo `BaseText` (`created_by=user`), remove o original da questão e adiciona a cópia. Atualiza in-place apenas quando o texto é exclusivo da questão e do próprio usuário.
- **UI coordenação (`request_question.html` + `exam_request_create_update_new.html`):**
  - Bloco **“Textos-base da solicitação”** no modal **“Solicitar ao professor”**, condicional a `exam.is_pas_assessment` (`request_question.html:915-950`).
  - Drawer “Adicionar texto base” (~L.3792+): busca por título, contador, seleção com borda/preenchimento laranja, criar/editar/excluir, TinyMCE completo (`#request-base-text-content`), bloqueio de exclusão quando `can_delete=false`, confirmação ao editar texto vinculado, erro de API mantém o modal aberto.
  - Payload de create/update da solicitação inclui `base_texts` e `new_base_text` apenas em PAS (~L.10056, 10654, 10723, 10788).
- **UI professor (`exam_request_teacher_subject_edit_new.html`):**
  - Modal `#modalBaseText` (“Adicionar texto base”) lista textos da solicitação + acervo próprio, marca **“Da solicitação da coordenação”** e permite somar texto próprio.
  - Com 1 texto na solicitação, o watch de `selectedExamQuestion` (~L.8742) pré-seleciona automaticamente; com N, o professor escolhe por questão.
  - `saveBaseText()` (~L.11124) envia `question_id` e, se a API devolver um novo ID (cópia), atualiza `baseTexts`, `preSelectedBaseTexts` e `question.baseTexts` para o novo UUID.
- **UI edição de questão (`question_edit_form_question_tab.js` + `question_edit_base_texts_drawer`):**
  - `baseTextQuestionId: cfg.objectPk` e `syncBaseTextAfterSave(response.data, originalBaseTextId)` garantem o copy-on-edit também no drawer da questão.
- **Testes automatizados adicionados/ajustados:**
  - `fiscallizeon/exams/tests/api/test_create_exam_question_pas.py` (herança 0/1/N, texto próprio, texto alheio, duplicação, gate PAS).
  - `fiscallizeon/exams/tests/test_serializers.py` (`is_pas_assessment` ↔ `exam_format`, validação de `base_texts`).
  - `fiscallizeon/exams/tests/test_exam_question_editor.py` (seleção de texto da solicitação, PAS × não PAS, delete).
  - `fiscallizeon/questions/tests/test_services.py` (`clone_base_text_for_question`, `can_delete`, conteúdo vazio).
  - `fiscallizeon/questions/tests/test_question_edit_redesign.py` (drawer e sync de cópia no editor).

---

## 2. Scope Boundaries (Diferenças de Escopo)

- **IN SCOPE:** criar e/ou selecionar um ou mais textos-base na solicitação de um caderno **PAS** (`exam_format == PAS`).
- **IN SCOPE:** reutilizar textos do acervo do próprio coordenador (`BaseText.created_by`) em outras solicitações PAS.
- **IN SCOPE:** professor receber os textos da solicitação na elaboração (1 → auto-vínculo; N → escolha por questão).
- **IN SCOPE:** professor somar texto próprio sem remover o texto da coordenação.
- **IN SCOPE:** edição de texto herdado/compartilhado pelo professor gerar **cópia** isolada, preservando o original.
- **IN SCOPE:** bloqueio de exclusão de texto ainda vinculado a questão ou solicitação.
- **IN SCOPE:** erro de API na solicitação manter o modal aberto com mensagem legível.
- **IN SCOPE:** caderno **não-PAS** não exibir o bloco de texto-base e a API rejeitar `base_texts` (4xx).
- **IN SCOPE:** isolamento por `Client` nas listagens e nos vínculos.
- **OUT OF SCOPE:** acervo compartilhado “da escola” entre coordenadores do mesmo `Client` (permanece por `created_by`).
- **OUT OF SCOPE:** alterar `Exam.base_text_location` ou a diagramação/impressão além do que já ocorre via `Question.base_texts`.
- **OUT OF SCOPE:** painel “original vs cópia” para a coordenação.
- **OUT OF SCOPE:** redesenho do modal de solicitação ou do editor de questão; a entrega é ajuste pontual nos templates existentes.
- **OUT OF SCOPE:** elaboração de questão **fora** de solicitação (continua limitada ao acervo do próprio professor).
- **OUT OF SCOPE:** `/api/v3/` (app do aluno) e novos endpoints de SPA.
- **OUT OF SCOPE:** importação CSV de textos-base e gestão em massa do acervo.
- **LACUNA CONHECIDA:** duplicação de caderno e “copiar com IA” não copiam `ExamTeacherSubject.base_texts` (ver Seção 7).
- **LACUNA CONHECIDA:** edição de texto pela tela legada de questão não envia `question_id`; para texto de outro dono a API agora responde 403 (ver Seção 7).

---

## 3. Navegação e Camada Técnica (Navigation and Technical Layer)

| Destino | Rótulo real no menu UI | URL Django | View name |
|---------|------------------------|------------|-----------|
| Lista de cadernos | Menu lateral → **“Instrumentos Avaliativos”** → **“Caderno de prova”** [verificar rótulo exato] | `/provas/?category=exam` | `exams:exams_list` (`exams_list`) |
| Criar caderno (coordenação) | Botão **“Solicite questões a professores”** [verificar] | `/provas/cadastrar/?category=exam` | `exams:exams_create` (`ExamCreateView`) |
| Editar caderno (coordenação) | Linha do caderno → **“Opções”** → **“Editar caderno”** [verificar] | `/provas/<uuid>/editar/` | `exams:exams_update` (`ExamUpdateView`) |
| Habilitar PAS no caderno | Checkbox **“Avaliação PAS”** (só aparece se o `Client` tem `has_pas_exams`) | mesma URL de criar/editar | — |
| Modal “Solicitar ao professor” | Botão **“Solicitar ao professor”** dentro do caderno | mesma URL de criar/editar (modal `#modalRequestQuestionTeacher`) | — |
| Drawer “Textos-base da solicitação” | Botão **“Textos-base da solicitação”** (metade direita do modal, só em PAS) | mesma URL de criar/editar (drawer `v-if="showRequestBaseTextDrawer"`) | — |
| Elaboração do professor | Linha da solicitação → **“Editar”** / acesso do professor ao caderno | `/provas/prova/<ets_uuid>/editar/` | `exams:exam_teacher_subject_edit_questions` (`ExamTeacherSubjectEditQuestionsView`) |
| Modal “Adicionar texto base” (professor) | Rodapé do card da questão → **“Adicionar texto base”** / **“1 texto base selecionado”** / **“N textos base selecionados”** | mesma URL da elaboração (modal `#modalBaseText`) | — |
| Editar questão (redesign) | **“Editar — versão nova”** (popup) ou `/questoes/<uuid>/editar/?v=redesign` | `/questoes/<uuid>/editar/?v=redesign` | `questions:questions_update` |
| Criar questão (redesign) | **“Nova questão”** / `/questoes/cadastrar/?v=redesign` | `/questoes/cadastrar/?v=redesign` | `questions:questions_create` |
| Drawer de texto-base da questão | Botão **“Adicionar texto base”** / **“Você selecionou N texto(s) base”** (aba Questão) | mesma URL do editor de questão | — |

**Rotas de API usadas pela tela:**

| Endpoint | Uso |
|----------|-----|
| `GET/POST /questoes/api/texto_base/listar/adicionar/` (`questions:base_text_list_create`) | Listar acervo e criar texto-base |
| `PATCH/DELETE /questoes/api/texto_base/editar/remover/<uuid>/` (`questions:base_text_retrive_update_destroy`) | Editar (copy-on-edit quando aplicável) e excluir |
| `GET /questoes/api/texto_base/prova/<uuid>` (`questions:base_text_exam`) | Textos de um caderno |
| `POST/PUT /provas/api/...` (`exams:api-exam-list`, `exams:api-exam-update-exam-teacher-subject`) | Criar/atualizar a solicitação com `base_texts`/`new_base_text` |

---

## 4. Automated Tests & Fixtures (Testes Automatizados e Setup de Dados)

**Personas obrigatórias:**

- **Coordenação:** usuário de coordenação membro de `SchoolCoordination` do `Client`, com permissões `coordination`, `add_question`, `change_question`, `view_question` e acesso ao módulo de elaboração.
- **Professor:** usuário `teacher` com `Inspector` (`inspector_type=TEACHER`), `TeacherSubject` ativo e vínculo com a coordenação; precisa do módulo de elaboração de caderno.
- **Usuário de outro cliente:** para validar isolamento multi-tenant (deve receber 403/404).

**Pré-condições de tenant e feature flags:**

1. No modelo `Client`, marcar **“Tem acesso ao modelo de provas PAS”** (`has_pas_exams`). Sem isso, o checkbox **“Avaliação PAS”** não é renderizado (`exam_request_create_update_new.html:924`) e não é possível criar o cenário.
2. Marcar **“Tem acesso à elaboração de provas”** (`has_exam_elaboration`) para o fluxo de solicitação/elaboração.
3. Caminho no Django Admin: `/admin/clients/client/` → abrir o `Client` → seção de módulos → marcar os dois checkboxes.
4. Sintoma se `has_pas_exams` estiver desmarcado: o bloco de texto-base e o próprio checkbox PAS ficam **totalmente ocultos**.

**Comandos (venv local):**

```bash
source venv/bin/activate && pytest \
  fiscallizeon/exams/tests/api/test_create_exam_question_pas.py \
  fiscallizeon/exams/tests/test_exam_question_editor.py \
  fiscallizeon/exams/tests/test_serializers.py \
  fiscallizeon/exams/tests/test_exam_shared_base_text_below.py \
  fiscallizeon/questions/tests/test_question_edit_redesign.py \
  fiscallizeon/questions/tests/test_services.py \
  --reuse-db
```

**Com Docker (fluxo de PR):**

```bash
./scripts/dev/predeploy.sh --no-tty
```

**Setup de dados (mixer) — solicitação PAS com 1 texto:**

```python
from django.contrib.auth.models import Permission
from django.utils import timezone
from mixer.backend.django import mixer

from fiscallizeon.accounts.models import User
from fiscallizeon.classes.models import Grade
from fiscallizeon.clients.models import (
    Client, CoordinationMember, SchoolCoordination, Unity,
)
from fiscallizeon.exams.models import Exam, ExamQuestion, ExamTeacherSubject
from fiscallizeon.inspectors.models import Inspector, InspectorCoordination, TeacherSubject
from fiscallizeon.questions.models import BaseText, Question, QuestionOption
from fiscallizeon.subjects.models import Subject

client = mixer.blend(
    Client,
    has_pas_exams=True,
    has_exam_elaboration=True,
    two_factor_enabled=False,
)
unity = mixer.blend(Unity, client=client)
coordination = mixer.blend(SchoolCoordination, unity=unity)
grade = mixer.blend(Grade)
subject = mixer.blend(Subject)

permissions = Permission.objects.filter(
    codename__in=['coordination', 'teacher', 'add_question', 'change_question', 'view_question']
)

coordinator = mixer.blend(User, two_factor_enabled=False, must_change_password=False)
mixer.blend(CoordinationMember, user=coordinator, coordination=coordination)
coordinator.user_permissions.set(permissions)

teacher_user = mixer.blend(User, two_factor_enabled=False, must_change_password=False)
teacher = mixer.blend(
    Inspector,
    user=teacher_user,
    inspector_type=Inspector.TEACHER,
    can_access_coordinator_profile=False,
    is_discipline_coordinator=False,
)
mixer.blend(InspectorCoordination, inspector=teacher, coordination=coordination)
teacher_subject = mixer.blend(
    TeacherSubject,
    teacher=teacher,
    subject=subject,
    active=True,
    school_year=timezone.now().year,
)
teacher_user.user_permissions.set(permissions)

exam = mixer.blend(
    Exam,
    exam_format=Exam.PAS,
    status=Exam.ELABORATING,
    review_deadline=None,
    review_start=None,
    release_elaboration_teacher=None,
    education_system=None,
    created_by=coordinator,
    elaboration_deadline=None,
)
exam.coordinations.add(coordination)

ets = ExamTeacherSubject.objects.create(
    exam=exam,
    teacher_subject=teacher_subject,
    grade=grade,
    quantity=0,
)
request_base_text = mixer.blend(BaseText, created_by=coordinator)
ets.base_texts.add(request_base_text)

question = mixer.blend(
    Question,
    grade=grade,
    subject=subject,
    category=Question.CHOICE,
    created_by=coordinator,
)
question.coordinations.add(coordination)
for i in range(4):
    mixer.blend(QuestionOption, question=question, is_correct=(i == 0))
```

Para o cenário de **N textos**, adicionar `ets.base_texts.add(bt_1, bt_2)`. Para **copy-on-edit entre dois professores**, criar dois `Inspector`/`TeacherSubject` e duas `ExamTeacherSubject` do mesmo caderno PAS, ambas com o mesmo `BaseText`.

---

## 5. Roteiro de Testes com Checkboxes (Human-Centric Test Script)

**Persona global:** coordenação de uma unidade do `Client` com `has_pas_exams` e `has_exam_elaboration`; professor da mesma coordenação para os cenários de elaboração.

### 5.0 Rastreabilidade dos critérios de aceite herdados

| Critério do plano anterior | Status anterior | Cenários que cobrem |
|---|---|---|
| Coordenação define o texto-base na solicitação | ✅ | 2, 3 |
| Reutilizar texto do acervo | ⬜ | 4, 10 |
| Professor recebe a questão já vinculada | ✅ | 11 |
| Professor soma um texto próprio | ✅ | 13 |
| Professor distribui entre vários textos | ✅ | 12 |
| Edição pelo professor não afeta os demais | ✅ | 14, 15 |
| Caderno que não é PAS | ✅ | 9 |
| Elaboração fora de solicitação segue igual | ✅ | 16 |

### 5.1 Solicitação PAS — coordenação [Automatizável ✅]

#### Cenário 1 — Passo Zero: flags de tenant e visibilidade do bloco PAS

**Ação humana:**
- [x] No Django Admin, abrir o `Client` de teste e confirmar que **“Tem acesso ao modelo de provas PAS”** e **“Tem acesso à elaboração de provas”** estão marcados.
- [x] Abrir a tela de criar/editar caderno da coordenação e conferir que o checkbox **“Avaliação PAS”** aparece.
- [x] Marcar **“Avaliação PAS”** e abrir o modal **“Solicitar ao professor”**; o bloco **“Textos-base da solicitação”** deve aparecer na metade direita.
- [x] Desmarcar **“Avaliação PAS”**; o bloco deve desaparecer imediatamente.

**Referência técnica (para automação):**
- URL: `/provas/cadastrar/?category=exam` e `/provas/<uuid>/editar/`
- Seletor: `#id_is_pas_assessment`, `#modalRequestQuestionTeacher`, `button:has-text("Textos-base da solicitação")`
- Estado esperado: bloco com `v-if="exam.is_pas_assessment"` presente apenas em PAS
- Fixture: `Client(has_pas_exams=True, has_exam_elaboration=True)`; `Exam(exam_format=Exam.PAS)`

#### Cenário 2 — Cadastrar texto novo e enviar a solicitação

**Ação humana:**
- [x] Em um caderno PAS, abrir **“Solicitar ao professor”** e clicar em **“Textos-base da solicitação”**.
- [x] Clicar em **“Cadastrar novo texto”**, preencher **“Nome do assunto”** e o **“Texto base”** no editor rico.
- [x] Clicar em **“Salvar texto”**; o drawer deve voltar para a lista com o texto selecionado e o contador **“Texto(s) base selecionado(s) para esta solicitação”** em `1`.
- [x] Clicar em **“Concluir”**, preencher os demais campos da solicitação e salvar o caderno.
- [x] Reabrir a solicitação: o texto deve continuar vinculado e disponível no acervo da coordenação.

**Referência técnica (para automação):**
- URL: `/provas/cadastrar/?category=exam` → modal `#modalRequestQuestionTeacher`
- Seletor: `#request-base-text-title`, `#request-base-text-content`, `button:has-text("Salvar texto")`, `button:has-text("Concluir")`
- Estado esperado: POST `questions:base_text_list_create` com 201; payload da solicitação com `base_texts: [<uuid>]`; contador com `v-text="selectedRequestBaseTextIds.length"`
- Fixture: coordenação dona do acervo; `Exam(exam_format=Exam.PAS)`

#### Cenário 3 — Selecionar texto existente do acervo e conferir o estado visual

**Ação humana:**
- [x] Abrir o drawer de textos-base em uma solicitação PAS com pelo menos um texto já criado pela coordenação.
- [x] Conferir que o texto aparece na lista **“Textos base disponíveis”** com título truncado e `title` nativo ao passar o mouse.
- [x] Clicar em **“Adicionar à solicitação”**; o card deve ganhar borda laranja e fundo laranja suave, o botão deve virar **“Remover da solicitação”** e o contador deve incrementar.
- [x] Clicar novamente em **“Remover da solicitação”**; o card deve voltar ao estado neutro e o contador deve decrementar.

**Referência técnica (para automação):**
- URL: mesma do Cenário 2
- Seletor: card `v-for="baseText in requestBaseTexts"`; classes `tw-border-[#FF6900] tw-bg-[#FFF7ED]`; botões `button:has-text("Adicionar à solicitação")` / `button:has-text("Remover da solicitação")`
- Estado esperado: `selectedRequestBaseTextIds` contém/não contém o UUID; borda `#FF6900` e fundo `#FFF7ED`
- Fixture: `BaseText(created_by=coordinator)` no acervo

#### Cenário 4 — Busca por título e cardinalidade 0/1/N

**Ação humana:**
- [x] No drawer, digitar parte do título de um texto existente no campo **“Buscar texto por título”**; a lista deve filtrar após a pausa de digitação.
- [x] Digitar um termo sem correspondência; deve aparecer **“Nenhum texto encontrado.”**.
- [x] Limpar a busca; a lista completa deve voltar e o contador de selecionados deve permanecer inalterado.

**Referência técnica (para automação):**
- URL: mesma do Cenário 2
- Seletor: `input[type="search"][placeholder="Buscar texto por título"]`; mensagens `Nenhum texto encontrado.` e `Não há textos-base disponíveis.`
- Estado esperado: `requestBaseTexts` filtrado; `selectedRequestBaseTextIds` preservado
- Fixture: 0, 1 e N `BaseText(created_by=coordinator)`

#### Cenário 5 — Remover da solicitação não exclui do acervo

**Ação humana:**
- [x] Em uma solicitação PAS já salva com um texto vinculado, abrir o drawer e clicar em **“Remover da solicitação”**.
- [x] Salvar a solicitação.
- [x] Reabrir o drawer e conferir que o texto continua no acervo (lista de disponíveis), apenas fora da seleção.

**Referência técnica (para automação):**
- URL: `/provas/<uuid>/editar/`
- Seletor: `button:has-text("Remover da solicitação")`, `button:has-text("Concluir")`
- Estado esperado: `ets.base_texts` sem o UUID; `BaseText` ainda existe e `can_delete=True` se não houver questão
- Fixture: `ets.base_texts.add(base_text)` antes do teste

#### Cenário 6 — Exclusão bloqueada para texto vinculado

**Ação humana:**
- [x] No drawer, posicionar o mouse sobre a lixeira de um texto vinculado a uma solicitação ou questão.
- [x] Conferir que a lixeira está desabilitada e que o tooltip explica **“Desvincule o texto das questões e solicitações antes de excluí-lo.”**.
- [x] Conferir o aviso em texto âmbar abaixo do card.
- [x] Remover o vínculo da solicitação, salvar, reabrir o drawer e conferir que a lixeira volta a funcionar se o texto não estiver em nenhuma questão.

**Referência técnica (para automação):**
- URL: mesma do Cenário 2
- Seletor: `button[aria-label="Excluir texto-base"]`, `:disabled="!baseText.can_delete"`, `span[title*="Desvincule o texto"]`
- Estado esperado: `disabled` + `tw-cursor-not-allowed tw-opacity-40`; `can_delete=False`
- Fixture: `BaseText` em `ets.base_texts` e/ou `question.base_texts`

#### Cenário 7 — Editar texto vinculado exige confirmação

**Ação humana:**
- [x] No drawer, clicar no ícone de lápis de um texto vinculado.
- [x] Conferir o aviso **“Este texto está vinculado a solicitações ou questões. As alterações serão refletidas em todos os usos do texto original.”**.
- [x] Alterar o título ou o conteúdo e clicar em **“Salvar alterações”**; deve aparecer um diálogo de confirmação.
- [x] Cancelar: nada deve mudar. Confirmar: o texto deve ser atualizado e refletido nos usos.

**Referência técnica (para automação):**
- URL: mesma do Cenário 2
- Seletor: `button[aria-label="Editar texto-base"]`, `button:has-text("Salvar alterações")`, SweetAlert `button:has-text("Cancelar")`
- Estado esperado: `can_delete=False` dispara `Swal.fire` com título **“Alterar texto-base vinculado?”**; PATCH em `base_text.urls.api_update`
- Fixture: `BaseText` compartilhado entre `ets.base_texts` e/ou `question.base_texts`

#### Cenário 8 — Erro de API mantém o modal aberto

**Ação humana:**
- [x] Provocar um erro ao salvar a solicitação PAS (ex.: simular 4xx no endpoint de update, ou usar um texto de outro usuário via DevTools).
- [x] Conferir que o modal **“Solicitar ao professor”** permanece aberto e exibe uma mensagem de erro legível.
- [x] Conferir que os dados preenchidos não são perdidos.

**Referência técnica (para automação):**
- URL: `/provas/<uuid>/editar/`
- Seletor: `#modalRequestQuestionTeacher`; `openAlert`/SweetAlert
- Estado esperado: modal com classe `show`; mensagem de erro; nenhum redirecionamento
- Fixture: interceptar `PUT` de `api-exam-update-exam-teacher-subject` e responder 400

#### Cenário 9 — Caderno não-PAS: sem bloco e API rejeita payload

**Ação humana:**
- [x] Abrir a solicitação em um caderno **não-PAS** e conferir que o bloco **“Textos-base da solicitação”** não existe.
- [x] Conferir que o modal se comporta como antes da entrega.

**Referência técnica (para automação):**
- URL: `/provas/cadastrar/?category=exam` com `is_pas_assessment=false`
- Seletor: ausência de `button:has-text("Textos-base da solicitação")`
- Estado esperado: 400 com `{"base_texts": ["Textos-base só podem ser vinculados a solicitações PAS."]}`
- Fixture: `Exam(exam_format=Exam.STANDARD)`; `BaseText(created_by=coordinator)`

#### Cenário 10 — Reutilizar texto em outro caderno PAS

**Ação humana:**
- [x] Criar um caderno PAS A com um texto novo na solicitação.
- [x] Criar um caderno PAS B e abrir o drawer de textos-base.
- [x] Conferir que o texto criado em A aparece na lista de disponíveis e pode ser adicionado a B sem redigitação.

**Referência técnica (para automação):**
- URL: `/provas/cadastrar/?category=exam` (dois cadernos)
- Seletor: `button:has-text("Adicionar à solicitação")`
- Estado esperado: `BaseText` único reaproveitado; `ets_b.base_texts` contém o mesmo UUID
- Fixture: `BaseText(created_by=coordinator)` criado no fluxo do caderno A

### 5.2 Elaboração do professor — herança e distribuição [Automatizável ✅]

#### Cenário 11 — Um texto na solicitação: vínculo automático

**Ação humana:**
- [x] Logar como o professor da solicitação PAS que tem exatamente 1 texto-base.
- [x] Abrir a elaboração do pedido e criar uma questão.
- [x] Conferir que o rodapé do card já mostra **“1 texto base selecionado”** e que o texto aparece como **“Da solicitação da coordenação”**.
- [x] Salvar e reabrir a questão; o vínculo deve persistir.

**Referência técnica (para automação):**
- URL: `/provas/prova/<ets_uuid>/editar/`
- Seletor: `#modalBaseText`, `text=Da solicitação da coordenação`, `text=1 texto base selecionado`
- Estado esperado: `Question.base_texts` contém o texto da ETS; watch de `selectedExamQuestion` pré-seleciona quando `requestBaseTexts.length === 1`
- Fixture: `ets.base_texts.add(base_text)` único; `ExamTeacherSubject` do professor

#### Cenário 12 — Vários textos na solicitação: escolha por questão

**Ação humana:**
- [x] Em uma solicitação PAS com 2 ou mais textos, criar a questão 1 e escolher o texto A.
- [x] Criar a questão 2 e escolher o texto B.
- [x] Conferir que cada questão mantém o texto escolhido e que o modal mostra os textos da solicitação.
- [x] Salvar e reabrir; as escolhas devem persistir.

**Referência técnica (para automação):**
- URL: `/provas/prova/<ets_uuid>/editar/`
- Seletor: `#modalBaseText`, `button:has-text("Selecionar")`, `button:has-text("Concluir seleção")`
- Estado esperado: `question_1.base_texts=[A]`, `question_2.base_texts=[B]`
- Fixture: `ets.base_texts.add(bt_a, bt_b)`

#### Cenário 13 — Somar texto próprio mantém o da coordenação

**Ação humana:**
- [x] Em uma questão que já tem o texto da coordenação, abrir **“Adicionar texto base”**.
- [x] Clicar em **“Criar novo texto base”**, cadastrar um texto próprio e selecioná-lo.
- [x] Conferir que a questão passa a exibir os dois textos (coordenação + próprio) e que o texto da coordenação não foi removido.

**Referência técnica (para automação):**
- URL: `/provas/prova/<ets_uuid>/editar/`
- Seletor: `text=Criar novo texto base`, `button:has-text("Concluir seleção")`
- Estado esperado: `question.base_texts` contém o UUID da coordenação e o novo UUID; nenhum clone é criado apenas pela associação
- Fixture: `ets.base_texts.add(request_bt)`; professor cria `BaseText(created_by=teacher)`

#### Cenário 14 — Edição do professor cria cópia isolada (dois professores)

**Ação humana:**
- [x] Preparar duas solicitações PAS do mesmo caderno com o mesmo texto-base, uma para o professor 1 e outra para o professor 2.
- [x] Logar como professor 1, abrir a questão e editar o texto herdado (título ou conteúdo), salvando.
- [x] Conferir que a questão do professor 1 passa a apontar para uma cópia (o texto editado).
- [x] Logar como professor 2 e conferir que ele continua vendo o texto original, sem alteração.

**Referência técnica (para automação):**
- URL: `/provas/prova/<ets_uuid>/editar/`
- Seletor: `#modalBaseText`, `button:has-text("Editar")`, `#inputBaseTexts`, `button:has-text("Salvar alterações")`
- Estado esperado: PATCH com `question_id`; resposta com novo UUID; `question_1.base_texts=[copia]`; `question_2.base_texts=[original]`
- Fixture: dois professores e duas ETS PAS com o mesmo `BaseText`

#### Cenário 15 — Texto exclusivo já clonado atualiza in-place

**Ação humana:**
- [x] Em uma questão cujo texto é uma cópia exclusiva criada pelo próprio professor, editar o texto novamente.
- [x] Conferir que a edição atualiza o mesmo registro (sem criar uma nova cópia a cada salvamento).

**Referência técnica (para automação):**
- URL: `/provas/prova/<ets_uuid>/editar/`
- Seletor: `button:has-text("Editar")`, `button:has-text("Salvar alterações")`
- Estado esperado: o UUID do `BaseText` não muda; `created_by=teacher`; `question_set.count()==1`
- Fixture: `BaseText(created_by=teacher)` vinculado apenas à questão do professor

#### Cenário 16 — Elaboração fora de solicitação permanece limitada

**Ação humana:**
- [x] Logar como professor e criar/editar uma questão sem vínculo com solicitação PAS.
- [x] Abrir **“Adicionar texto base”** e conferir que a lista contém apenas textos do próprio professor.
- [x] Conferir que não há marcação **“Da solicitação da coordenação”**.

**Referência técnica (para automação):**
- URL: `/provas/prova/<ets_uuid>/editar/` sem ETS PAS ou `/questoes/<uuid>/editar/?v=redesign`
- Seletor: `#modalBaseText`; ausência de `text=Da solicitação da coordenação`
- Estado esperado: `getAvailableRequestBaseTexts()` vazio; `getBaseTexts()` filtrado por `created_by`
- Fixture: `Exam(exam_format=Exam.STANDARD)` ou `Question` sem `ExamTeacherSubject` PAS

### 5.3 Segurança multi-tenant e permissões [Automatizável ✅]

#### Cenário 17 — Texto de outro usuário é rejeitado

**Ação humana:**
- [x] Como coordenação A, tentar vincular à solicitação um texto criado pela coordenação B (via DevTools/API).
- [x] Conferir que a API retorna erro de validação e que o vínculo não é alterado.

**Referência técnica (para automação):**
- URL: `POST/PUT` de `api-exam-list` / `api-exam-update-exam-teacher-subject`
- Seletor: payload `base_texts: ["<uuid_de_outro_dono>"]`
- Estado esperado: 400 com **“Só é possível vincular textos-base criados pelo usuário atual.”**
- Fixture: `BaseText(created_by=outro_usuario)`

#### Cenário 18 — Usuário de outro `Client` não lê nem vincula

**Ação humana:**
- [x] Autenticar como usuário de outro `Client` e tentar abrir/editar a solicitação PAS alheia ou listar seus textos.
- [x] Conferir que a tela/API nega o acesso (403/404) e não expõe título nem conteúdo.

**Referência técnica (para automação):**
- URL: `/provas/prova/<ets_uuid>/editar/` e `GET /questoes/api/texto_base/listar/adicionar/`
- Seletor: resposta HTTP 403/404
- Estado esperado: nenhum `BaseText` do outro tenant no JSON
- Fixture: dois `Client` distintos com coordenação/professor próprios

### 5.4 Regressão de consumidores e pontos cegos [Automatizável ✅]

#### Cenário 19 — Duplicar caderno PAS preserva ou não os textos da solicitação

**Ação humana:**
- [x] Criar um caderno PAS com uma solicitação que tem texto-base vinculado.
- [x] Duplicar o caderno pela ação **“Duplicar caderno”** (ou **“Copiar com IA”**).
- [x] Abrir a solicitação do caderno duplicado e conferir se o texto-base foi copiado.
- [x] Registrar o resultado na Seção 7 (ponto cego conhecido).

**Referência técnica (para automação):**
- URL: ação de duplicação de caderno (`ExamDuplicateView`); `copy_exam_with_ia`
- Seletor: `ExamTeacherSubject.base_texts` do caderno novo
- Estado esperado: **atualmente não copiado** (`pk=None; save()` não copia M2M); validar e reportar
- Fixture: `Exam(exam_format=Exam.PAS)` + `ets.base_texts.add(base_text)`

---

## 6. Visual and Layout Validation (Validação Visual e de Layout)

- [ ] Print do drawer de textos-base da coordenação (lista + estado selecionado + modo de cadastro).
- [ ] Print do modal de textos-base do professor (1 texto pré-selecionado e N textos).
- [ ] Comparação lado a lado com os mockups de `openspec/changes/texto-base-solicitacao-pas-86ak8uxku/references/`.
- [ ] Conferir tokens do design system: laranja `#FF6900`, fundo suave `#FFF7ED`, cinza de texto `#6A7282`, borda `#E5E7EB`.
- [ ] Conferir truncate dos títulos longos e tooltip nativo.
- [ ] Conferir que o editor TinyMCE tem toolbar acima do campo e altura consistente com o drawer da questão.
- [ ] Conferir que o modal de solicitação **não fecha** em erro de API e que a mensagem é legível.
- [ ] Conferir responsividade em 1333x1080 e viewport móvel.

---

## 7. Problemas Encontrados e Observações (Bugs and Observations)

### ⚠️ [ALERTA] [Ponto Cego / Consumidor Omitido no Diff] Duplicação de caderno não copia os textos da solicitação

- **Título:** Ao duplicar um caderno PAS (ou copiar com IA), a nova `ExamTeacherSubject` não herda `base_texts`.
- **Contexto / Causa Raiz:** `ExamDuplicateView` copia a ETS com `pk=None; save(skip_hooks=True)` (`fiscallizeon/exams/views/exams.py` ~L.4491-4520) e `copy_exam_with_ia.py` (~L.161) recria a ETS; em nenhum dos fluxos há `new_ets.base_texts.set(old_ets.base_texts.all())`. M2M não é copiado por `pk=None`.
- **Comportamento Esperado:** O caderno duplicado deveria manter os textos da solicitação (ou a limitação deveria ser explicitamente documentada na spec). (inferência de UX — Lacuna na Especificação)
- **Contorno Temporário:** Reabrir cada solicitação do caderno duplicado e selecionar novamente os textos no drawer.
- **Evidência:** validar no Cenário 19.

---

### ⚠️ [ALERTA] [Ponto Cego / Consumidor Omitido no Diff] Edição de texto pela tela legada de questão pode retornar 403

- **Título:** A tela legada de edição de questão (`question_create_update.html` / `question_create_update_new.html`) faz PATCH de texto-base **sem** `question_id`; para texto de outro dono a API agora responde 403.
- **Contexto / Causa Raiz:** `questions/api/base_texts.py` (~L.73-118) calcula `needs_copy` quando `created_by != request.user` e, sem `question_id` válido, retorna 403 **“O texto não pertence à questão informada.”**. Os templates legados montam a URL de update em `question_create_update.html:3105` e `question_create_update_new.html:3121` sem enviar `question_id`.
- **Comportamento Esperado:** O fluxo legado deveria clonar o texto para a questão (como no redesign) ou esconder a edição de texto de outro dono. (inferência de UX — Lacuna na Especificação)
- **Contorno Temporário:** Usar **“Editar — versão nova”** (`?v=redesign`) para editar textos herdados.
- **Evidência:** reprodução manual na tela legada (sem roteiro automatizado).

---

### ⚠️ [ALERTA] [UX/UI] Professor consegue abrir “Editar” em texto da solicitação ainda não selecionado na questão

- **Título:** No modal do professor, o botão **“Editar”** aparece para qualquer texto da solicitação, mesmo que ele ainda não esteja vinculado à questão atual; ao salvar, a API responde 403.
- **Contexto / Causa Raiz:** `exam_request_teacher_subject_edit_new.html` (~L.3370-3380) exibe **“Editar”** para todos os `foundedBaseTexts`; `saveBaseText()` envia o `question_id` atual; `questions/api/base_texts.py` (~L.108-118) exige que o texto esteja em `question.base_texts` para criar a cópia.
- **Comportamento Esperado:** O botão deveria ficar oculto/desabilitado até o texto ser selecionado na questão, ou a edição deveria auto-selecionar o texto antes de salvar. (inferência de UX — Lacuna na Especificação)
- **Contorno Temporário:** Selecionar o texto na questão antes de editá-lo.
- **Evidência:** validar no Cenário 12 (editar antes de selecionar).

---

### ⚠️ [ALERTA] [Lacuna na Especificação] Textos criados no drawer antes de salvar o caderno

- **Título:** O drawer cria o `BaseText` imediatamente (`POST base_text_list_create`), antes de o caderno/solicitação ser salvo. Se o caderno falhar ao salvar, o texto permanece no acervo sem vínculo.
- **Contexto / Causa Raiz:** `saveRequestBaseText()` (`exam_request_create_update_new.html` ~L.10232) persiste o texto na hora; o vínculo com a ETS só ocorre no submit do caderno.
- **Comportamento Esperado:** Definir se o texto órfão deve ser mantido (reutilizável) ou removido em caso de falha. (inferência de UX — Lacuna na Especificação)
- **Contorno Temporário:** Nenhum bloqueio; o texto fica disponível no acervo para reutilização.
- **Evidência:** validar no Cenário 8 (erro ao salvar a solicitação).

---

## 8. Melhorias Futuras e Dívida Técnica (Future Improvements & Tech Debt)

### 📝 [MELHORIA] [Backend] Copiar `ExamTeacherSubject.base_texts` na duplicação de caderno e no “copiar com IA”

- **Descrição:** Incluir `new_ets.base_texts.set(old_ets.base_texts.all())` nos fluxos de duplicação para manter o texto da solicitação no caderno novo.
- **Impacto:** Evita retrabalho manual de re-seleção e perda silenciosa do vínculo.
- **Prioridade:** Média.

### 📝 [MELHORIA] [Backend] Centralizar o copy-on-edit no serializer de `BaseText`

- **Descrição:** Hoje a regra vive no `update` da view (`questions/api/base_texts.py`), com caminhos legados que não enviam `question_id`. Avaliar mover a decisão para um serviço único e ajustar os templates legados.
- **Impacto:** Reduz risco de 403 em fluxos antigos e de cópia indevida.
- **Prioridade:** Média.

### 📝 [MELHORIA] [UX/UI] Ação de edição de texto da solicitação no modal do professor

- **Descrição:** Ocultar/desabilitar **“Editar”** até o texto estar selecionado na questão, com tooltip explicativo.
- **Impacto:** Evita erro 403 e frustração no fluxo de elaboração.
- **Prioridade:** Alta.

### 📝 [MELHORIA] [UI] Identificador estável no drawer de texto-base da questão

- **Descrição:** O componente `question_edit_drawer` não expõe um `id` único; adicionar um `id` estável (ex.: `#question-edit-base-texts-drawer`) para seletores Playwright.
- **Impacto:** Robustez da automação futura.
- **Prioridade:** Baixa.

### 📝 [NOTA] [Produto] Acervo “da escola” e painel original × cópia

- **Descrição:** Itens conscientemente fora do ciclo (proposal): acervo compartilhado por `Client`, painel de rastreio original/cópia e importação CSV de textos-base.
- **Impacto:** Reavaliar em ciclos futuros conforme adoção do PAS.
- **Prioridade:** Baixa.

---

## 8.1. Knowledge Base Notes (Mapeamento Contínuo de Usabilidade)

- [x] O arquivo de mapeamento foi nomeado refletindo exatamente o template HTML (Django) ou rota/componente (SPA Aluno), e não a View.
- 🔗 **[Ver Mapeamento da tela de caderno/solicitação](docs/tests/usability/exam_request_create_update_new.md)**
- 🔗 **[Ver Mapeamento da elaboração do professor](docs/tests/usability/exam_request_teacher_subject_edit_new.md)**
- 🔗 **[Ver Mapeamento do editor de questão (redesign)](docs/tests/usability/question_create_update_redesign.md)**
- 🔗 **[Ver Mapeamento do drawer de texto-base da questão](docs/tests/usability/question_edit_base_texts_drawer.md)** *(criado nesta entrega)*

**Observações de acervo:**

- Os três mapeamentos existentes foram atualizados nesta entrega com as seções de **textos-base PAS** (seletores do drawer da solicitação, modal `#modalBaseText` e rotas de API).
- `docs/tests/usability/question_edit_base_texts_drawer.md` foi criado nesta entrega para cobrir o drawer do editor de questão.
- `exam_request_create_update_new.md` já documentava `base_text_location`; agora também cobre `base_texts`/`new_base_text` (Seções 3 e 4).
- `exam_request_teacher_subject_edit_new.md` agora lista `#modalBaseText`, `baseTextSelectionLabel` e o copy-on-edit (Seção 3) e as rotas de API (Seção 4).
- `question_create_update_redesign.md` já listava `base_texts` como hidden dinâmico e as rotas `questions:base_text_*`; o detalhamento do drawer está no novo arquivo dedicado.

**Snippet de automação (setup + UI):**

```python
# pytest + Playwright (esqueleto)
# Persona: coordenação com has_pas_exams=True e has_exam_elaboration=True
# 1) Setup via mixer (ver Seção 4) criando Exam(exam_format=Exam.PAS) e ETS.
# 2) Login: client.force_login(coordinator)
# 3) Navegar: page.goto(f"/provas/{exam.pk}/editar/")
# 4) Abrir modal: page.click("button:has-text('Solicitar ao professor')")
# 5) Abrir drawer: page.click("button:has-text('Textos-base da solicitação')")
# 6) Criar texto: page.fill("#request-base-text-title", "Texto PAS")
#    page.fill("#request-base-text-content", "<p>Conteúdo</p>")
#    page.click("button:has-text('Salvar texto')")
# 7) Conferir contador: expect(page.locator("text=Texto(s) base selecionado(s)")).to_be_visible()
# 8) Concluir e salvar; validar ETS.base_texts no banco.
```

---

## 9. QA Retrospective (Retrospectiva de QA)

- **Principal gargalo durante os testes:** _(preencher)_
- **Houve muitos vai-e-vem com o desenvolvedor?** _(preencher)_
- **Como o fluxo de desenvolvimento/QA desta tarefa poderia ter sido melhor?** _(preencher)_
- **Cobertura automatizada:** os testes de `test_create_exam_question_pas.py` e `test_services.py` cobrem o núcleo; os pontos cegos da Seção 7 precisam de decisão de produto antes de virar teste.

---

## 10. Sugestões de Melhorias para o Prompt V2 (Anotações para Discussão Futura)

<!-- Anotações de melhorias -->
- Considerar um checklist fixo de "consumidores de M2M" (duplicação, cópia com IA, importação CSV) para evitar pontos cegos como o da Seção 7.
- Padronizar no Prompt V2 a exigência de `id` estável em drawers/modais para automação.
- Incluir no template de plano uma seção de "rastreabilidade dos critérios de aceite herdados" (como a 5.0) para não perder o histórico de validação.
