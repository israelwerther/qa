## 0. Metadata (Metadados de QA)

| Campo                      | Valor                                  |
| -------------------------- | -------------------------------------- |
| **Data:**                  | 2026-12-11                             |
| **Natureza da Tarefa:**    | `[Business Feature]`                   |
| **Área da Feature:**       | Exams / OMR (Cadernos e Malotes SEDUC) |
| **Nível de Risco:**        | Médio                                  |
| **Qualidade da OpenSpec:** | ⭐⭐⭐                                 |

## 1. Summary of Changes (Resumo das Alterações)

A branch `feat/ajustes-seduc-dez-2026-17tu7rpd9vg` implementa ajustes para o cliente SEDUC, com foco em dois eixos principais detalhados na seção "Testes" da task:

**Backend / Banco de Questões e Cadernos**

- Rastreio de questões duplicadas entre cadernos via campo `Question.source_question` ("Questão original").
- Rastreio de alternativas duplicadas via campo `QuestionOption.source_question_option` ("Alternativa original"), preenchido ao clonar alternativas (`QuestionOption.clone()`) na duplicação de caderno com `copy-questions` e `randomize_alternatives`.
- O campo `source_question_option` aparece como somente leitura no Django Admin (inline da questão e tela da alternativa).
- Histórico de edição/ação do usuário (`simple_history`) no processo de impressão/exportação de malote SEDUC, com motivo "Malote gerado" e usuário logado (`exam._change_reason = 'Malote gerado'`, `exam._history_user = request.user`).
- `Exam` já possui `HistoricalRecords` (auditoria).

**Impressão de Malotes SEDUC (OMR)**

- Tela: Listagem de Cadernos (`/provas/`, `exam_list_new.html`), modal `#exportSeducBag` ("Exportar malote SEDUC").
- Opção de área de etiqueta (`label_area`): checkbox "Cartão resposta com área para etiqueta" no modal; padrão `label_area=1`.
- Template `omr/mockups/answer_sheet_seduc.html`: com `show_label_area=True` exibe a caixa "Cole aqui sua etiqueta" ao lado de "Orientações"; com `False` oculta a caixa e centraliza o bloco "Orientações" (`instructions-centered`).
- View `ExportSeducBagView` / `ExportSeducModel` repassam `label_area` via query string e definem `show_label_area` no contexto do gabarito.

Itens do checklist da task não detalhados na seção "Testes" (fora do escopo deste plano, ver Seção 2): restauração de envio de resposta comentada, parâmetro de obrigatoriedade em lote, parâmetro de embaralhamento em lote, histórico de sincronizações.

## 2. Scope Boundaries (Diferenças de Escopo)

**IN SCOPE (válidos para esta validação de QA):**

- Duplicar caderno com `copy-questions`: alternativas idênticas (texto, gabarito, ordem) e `source_question_option` preenchido apontando para a alternativa original.
- Duplicar caderno com `randomize_alternatives`: ordem das alternativas embaralhada, sem perda nem duplicação, cada cópia apontando para sua alternativa original via `source_question_option`.
- Duplicar/Adaptar questão no Banco de Questões: cópia mantém as mesmas alternativas e vínculo com a original.
- Copiar questão pública (Banco de Questões Públicas, perfil Professor): redireciona para edição com alternativas preservadas e vinculadas à original.
- Django Admin: campo "Alternativa original" (`source_question_option`) somente leitura no inline da questão e na tela da alternativa.
- Exportar malote SEDUC: modal pergunta sobre área de etiqueta; padrão com etiqueta (`label_area=1`) exibe "Cole aqui sua etiqueta"; sem etiqueta (`label_area=0`) oculta a caixa e centraliza "Orientações".
- Histórico do caderno (`simple_history` / Admin): evento "Malote gerado" com usuário logado após gerar o malote.

**OUT OF SCOPE (não coberto por este plano):**

- [25] Restaurar envio de resposta comentada (campo "Resposta esperada").
- [27] Parâmetro de obrigatoriedade no caderno (ação em lote).
- [28] Parâmetro de embaralhamento de alternativas em lote (já existe em `_mount_question_json`).
- [4] Log de edição/ação do usuário no processo de impressão (além do já coberto pelo histórico de malote).
- [29] Histórico de sincronizações com data, horário e usuário.
- Supressão de área de etiqueta no cartão de respostas (itens genéricos do checklist fora da seção "Testes").
- Qualquer mudança visual/redesign não listada acima.
- App do aluno (SPA `/api/v3/`, `lize-student`) — não envolvido nesta task.

## 3. Navegação e Camada Técnica (Navigation and Technical Layer)

Canonical Navigation Map. Itens marcados com `[verificar]` são inferidos do código-fonte (`urls.py`, `views.py`, templates) e devem ser confirmados contra o visual real antes de automação.

| Destino                      | Rótulo real no menu UI                       | URL Django                         | View name / Template                                             |
| ---------------------------- | -------------------------------------------- | ---------------------------------- | ---------------------------------------------------------------- |
| Listagem de cadernos         | [verificar]                                  | `/provas/`                         | `exams_list` / `exam_list_new.html`                              |
| Duplicar caderno             | [verificar]                                  | `/provas/<pk>/duplicar/`           | `exams:exams_copy`                                               |
| Modal Exportar malote SEDUC  | "**Exportar malote SEDUC**"                  | `omr:export_seduc_bag`             | `ExportSeducBagView` / `#exportSeducBag` em `exam_list_new.html` |
| Checkbox área de etiqueta    | "**Cartão resposta com área para etiqueta**" | (modal, sem URL)                   | `exam_list_new.html` linha ~1795-1802                            |
| Botão Exportar (modal)       | "**Exportar**"                               | (modal)                            | `exam_list_new.html` linha ~1806                                 |
| Gabarito do malote SEDUC     | [verificar]                                  | `omr:export_seduc_model` (interno) | `ExportSeducModel`                                               |
| Django Admin - Questões      | [verificar]                                  | `/admin/questions/question/`       | `QuestionAdmin` (inline com `source_question_option`)            |
| Django Admin - Alternativas  | [verificar]                                  | `/admin/questions/questionoption/` | `QuestionOptionAdmin` (campo `source_question_option` readonly)  |
| Histórico do caderno (Admin) | [verificar]                                  | `/admin/exams/exam/<pk>/history/`  | `simple_history` (`Exam.history`)                                |

Detalhes técnicos relevantes:

- `Question.source_question` (FK `Question`, verbose_name="Questão original", `null=True`, `blank=True`) — preenchido em `duplicate_question()` e `duplicate_question_with_conditions()`.
- `QuestionOption.source_question_option` (FK `self`, verbose_name="Alternativa original", `null=True`, `blank=True`) — preenchido em `clone()`.
- `Exam.history = HistoricalRecords(excluded_fields=['created_at', 'updated_at'])` — auditoria do caderno.
- `label_area` padrão: quando o parâmetro está ausente, `show_label_area=True` (mantém a área de etiqueta).

## 4. Automated Tests & Fixtures (Testes Automatizados e Setup de Dados)

**Comando para rodar os testes automatizados existentes que cobrem esta funcionalidade:**

```bash
source venv/bin/activate && pytest fiscallizeon/exams/tests/views/test_exam_copy_alternatives.py fiscallizeon/omr/tests/test_export_seduc_bag_label_area.py --reuse-db
```

**Personas:**

- Coordenação da unidade SEDUC (com permissão `can_duplicate_exam` e `coordination`).
- Professor (perfil para Banco de Questões Públicas).
- Usuário logado no momento da exportação do malote (fica gravado em `simple_history` via `exam._history_user`).

**Pré-condições de Tenant & Feature Flags:**

- O cliente deve ser o SEDUC (ou ter os módulos/flags que habilitam a ação de malote SEDUC) para que o botão/ação de exportar malote apareça na listagem de cadernos.
- Caminho no Django Admin: `/admin/clients/client/` → marcar o checkbox do módulo/cliente SEDUC correspondente (conforme regra de negócio do cliente).
- Sintoma caso desmarcado: a opção de exportar malote SEDUC fica oculta na listagem de cadernos.

**Setup de dados (mixer) para reproduzir o estado inicial:**

```python
from mixer.backend.django import mixer
from django.contrib.auth.models import Permission
from fiscallizeon.accounts.models import User
from fiscallizeon.clients.models import Client, Unity, SchoolCoordination, CoordinationMember
from fiscallizeon.exams.models import Exam, ExamQuestion, ExamTeacherSubject, TeacherSubject
from fiscallizeon.inspectors.models import Inspector
from fiscallizeon.questions.models import Question, QuestionOption
from fiscallizeon.subjects.models import Subject

client_obj = mixer.blend(Client, has_exam_elaboration=True, two_factor_enabled=False)
unity = mixer.blend(Unity, client=client_obj)
coordination = mixer.blend(SchoolCoordination, unity=unity)
user = mixer.blend(User, two_factor_enabled=False, must_change_password=False)
mixer.blend(CoordinationMember, user=user, coordination=coordination)
permissions = Permission.objects.filter(
    codename__in=['coordination', 'teacher', 'can_duplicate_exam']
)
user.user_permissions.set(permissions)

exam = mixer.blend(Exam, name='Caderno original SEDUC')
exam.coordinations.add(coordination)

teacher = mixer.blend(Inspector)
teacher_subject = mixer.blend(TeacherSubject, teacher=teacher, subject=mixer.blend(Subject))
exam_teacher_subject = ExamTeacherSubject(
    exam=exam, teacher_subject=teacher_subject, quantity=1, order=0
)
exam_teacher_subject.save(skip_hooks=True)

question = mixer.blend(Question, category=Question.CHOICE)
for index in range(1, 6):
    mixer.blend(
        QuestionOption,
        question=question,
        text=f'Texto {index}',
        is_correct=(index == 1),
        index=index,
    )
ExamQuestion(
    exam=exam,
    exam_teacher_subject=exam_teacher_subject,
    question=question,
    order=0,
).save(skip_hooks=True)
```

Fixtures existentes a reaproveitar: `fiscallizeon/exams/tests/views/test_exam_copy_alternatives.py` (cenários de `copy-questions` e `randomize_alternatives`) e `fiscallizeon/omr/tests/test_export_seduc_bag_label_area.py` (cenários de `label_area`).

## 5. Roteiro de Testes com Checkboxes (Human-Centric Test Script)

**Persona ativa:** Coordenação de testes (cliente SEDUC), logada no portal do coordenador. Alguns cenários exigem o perfil Professor.

### 5.1 Correspondência entre alternativas embaralhadas — Duplicar caderno (copy-questions) [Automatizável ✅]

**Ação humana:**

- [x] Na listagem de cadernos (`/provas/`), localizar um caderno existente e acionar a ação de **duplicar caderno**.
- [x] Escolher a opção "Duplicar copiando questões" (**copy-questions**) e confirmar a duplicação.
- [x] Abrir o caderno copiado e confirmar que as novas alternativas são exatamente idênticas às originais (mesmo texto, mesmo gabarito, mesma ordem).
- [x] No Django Admin, abrir a questão copiada e confirmar que o campo "**Questão original**" (`source_question`) está preenchido com a questão de origem.
- [x] No Django Admin, abrir cada alternativa copiada e confirmar que o campo "**Alternativa original**" (`source_question_option`) aponta para a respectiva alternativa original.

**Referência técnica (para automação):**

- URL: `/provas/` (listagem) → ação duplicar → `exams:exams_copy` com `duplicate_option='copy-questions'`
- Seletor: botão de ação de duplicar na linha do caderno (confirmar rótulo real no DOM)
- Estado esperado: questão copiada com `source_question_id` preenchido; alternativas com `source_question_option_id` igual ao `pk` das alternativas originais
- Fixture: `mixer.blend(Question, category=Question.CHOICE)` + 5 `QuestionOption` + `ExamQuestion`

### 5.2 Correspondência entre alternativas embaralhadas — Duplicar caderno (randomize_alternatives) [Automatizável ✅]

**Ação humana:**

- [x] Na listagem de cadernos (`/provas/`), acionar a ação de **duplicar caderno**.
- [x] Escolher a opção "Duplicar copiando questões" (**copy-questions**) com a marca de "**Embaralhar alternativas**" (`randomize_alternatives`).
- [x] Confirmar que a ordem das alternativas é embaralhada corretamente.
- [x] Confirmar que nenhuma alternativa foi duplicada nem perdida (mesma quantidade de alternativas da original).
- [x] Confirmar que cada alternativa embaralhada aponta para sua respectiva alternativa original via campo "**Alternativa original**" (`source_question_option`) no Django Admin.

**Referência técnica (para automação):**

- URL: `exams:exams_copy` com `duplicate_option='copy-questions'` e `randomize_alternatives='on'`
- Seletor: checkbox/marcador de embaralhar alternativas no modal de duplicar (confirmar rótulo real no DOM)
- Estado esperado: mesma quantidade de alternativas; conjunto de `source_question_option_id` igual ao conjunto de `pk` das alternativas originais; ordem dos índices alterada
- Fixture: mesmo setup da Seção 4 com `randomize_alternatives='on'`

### 5.3 Listagem de Questões — Duplicar questão [Apenas Manual 👁]

**Ação humana:**

- [x] Logar como usuário com a permissão `questions.can_duplicate_question` (ex.: Professor ou Coordenação).
- [x] Acessar a listagem de questões em `/questoes/`.
- [x] Na linha de uma questão objetiva, abrir o dropdown "**Opções**" (ícone de engrenagem ⚙️ ao final da linha).
- [x] Clicar em "**Duplicar questão**" (ícone de cópia 📋).
- [x] Confirmar que a tela redireciona para a edição da questão copiada.
- [x] Confirmar que a questão copiada mantém exatamente as mesmas alternativas da original (mesmo texto, gabarito e ordem).
- [x] No Django Admin (`/admin/questions/question/`), confirmar que o campo "**Questão original**" (`source_question`) está preenchido com a questão de origem.
- [x] No Django Admin (`/admin/questions/questionoption/`), confirmar que cada alternativa copiada tem o campo "**Alternativa original**" (`source_question_option`) apontando para a respectiva alternativa de origem.

**Referência técnica (para automação):**

- URL: `/questoes/` (listagem) → ação duplicar aponta para `questions:question_copy_detail_view` (`/questoes/api/<uuid:pk>/copiar-selecionar/?adapted=true`)
- Seletor: dropdown "**Opções**" → item "**Duplicar questão**" (aparece apenas se o usuário tem `questions.can_duplicate_question`)
- Estado esperado: nova questão com `source_question_id` preenchido; alternativas com `source_question_option_id` igual ao `pk` das alternativas originais
- Fixture: `mixer.blend(Question)` + alternativas; usuário com permissão `questions.can_duplicate_question`

### 5.4 Banco de Questões Públicas — Copiar questão pública (perfil Professor) [Apenas Manual 👁]

**Ação humana:**

- [x] Logar como perfil Professor e acessar o Banco de Questões Públicas.
- [x] Copiar uma questão pública (botão de copiar na listagem/edição).
- [x] Confirmar que a cópia redireciona para a tela de edição.
- [x] Confirmar que todas as alternativas estão preservadas na cópia.
- [x] Confirmar que cada alternativa está vinculada à alternativa original (campo "**Alternativa original**").

**Referência técnica (para automação):**

- URL: rota de cópia de questão pública `[verificar]`
- Seletor: botão de copiar questão pública `[verificar]`
- Estado esperado: redirecionamento para edição; alternativas preservadas com `source_question_option`
- Fixture: questão pública (`is_public=True`) + alternativas; usuário com permissão de professor

### 5.5 Django Admin — Campo source_question_option somente leitura [Automatizável ✅]

**Ação humana:**

- [x] Acessar o Django Admin → Questões.
- [x] Abrir o inline de alternativas de uma questão e confirmar que o campo "**Alternativa original**" (`source_question_option`) aparece como **somente leitura**.
- [x] Acessar o Django Admin → Alternativas e abrir uma alternativa.
- [x] Confirmar que o campo "**Alternativa original**" (`source_question_option`) aparece como **somente leitura** na tela da alternativa.

**Referência técnica (para automação):**

- URL: `/admin/questions/question/` e `/admin/questions/questionoption/`
- Seletor: campo de formulário `source_question_option` com atributo `readonly` ou disabled
- Estado esperado: campo presente mas não editável (somente leitura)
- Fixture: questão e alternativa com `source_question_option` preenchido; usuário staff/superuser

### 5.6 Impressão de Malotes SEDUC — Opção label_area (com etiqueta) [Apenas Manual 👁]

**Ação humana:**

- [x] Passo Zero: validar no Django Admin (`/admin/clients/client/`) que o cliente SEDUC tem o módulo/flag de malote SEDUC habilitado; caso contrário o botão de exportar não aparece.
- [x] Na listagem de cadernos (`/provas/`, logado como cliente SEDUC), acionar a ação de **gerar/exportar malote SEDUC**.
- [x] No modal "**Exportar malote SEDUC**", confirmar que é perguntado se o cartão deve reservar espaço para a etiqueta (checkbox "**Cartão resposta com área para etiqueta**").
- [x] Com a opção marcada (padrão, `label_area=1`), acionar o botão "**Exportar**".
- [x] Abrir o PDF gerado e confirmar que exibe a caixa "**Cole aqui sua etiqueta**" ao lado de "**Orientações**".
- [x] Confirmar que o layout não quebra (caixa de etiqueta e Orientações lado a lado).

**Referência técnica (para automação):**

- URL: `omr:export_seduc_bag` com `label_area=1` (ou sem parâmetro, padrão)
- Seletor: checkbox `#exportSeducBag` v-model `seducBag.withLabelArea`; botão "**Exportar**" (`@click="confirmExportSeducBag"`)
- Estado esperado: URL de exportação contém `label_area=1`; contexto do gabarito com `show_label_area=True`; HTML renderiza `sheet-heading">Cole aqui sua etiqueta` e `sheet-heading">Orientações` sem a classe `instructions-centered`
- Fixture: `Exam` com questões; `ExportSeducBagView.get_answer_sheet()` / `ExportSeducModel.get_context_data()`

### 5.7 Impressão de Malotes SEDUC — Opção label_area (sem etiqueta) [Apenas Manual 👁]

**Ação humana:**

- [x] Na listagem de cadernos (`/provas/`), acionar a ação de **gerar/exportar malote SEDUC**.
- [x] No modal "**Exportar malote SEDUC**", desmarcar o checkbox "**Cartão resposta com área para etiqueta**" (`label_area=0`).
- [x] Acionar o botão "**Exportar**".
- [x] Abrir o PDF gerado e confirmar que a caixa de etiqueta "**Cole aqui sua etiqueta**" NÃO aparece.
- [x] Confirmar que o bloco de "**Orientações**" fica centralizado no gabarito, sem quebra de layout.

**Referência técnica (para automação):**

- URL: `omr:export_seduc_bag` com `label_area=0`
- Seletor: checkbox desmarcado; botão "**Exportar**"
- Estado esperado: URL contém `label_area=0`; `show_label_area=False`; HTML NÃO contém "Cole aqui sua etiqueta"; contém a classe `table-enrollment table-intructions instructions-centered` e `align-items: center`
- Fixture: mesmo setup do cenário 5.6 com `label_area=0`

### 5.8 Impressão de Malotes SEDUC — Histórico do caderno (Malote gerado) [Automatizável ✅]

**Ação humana:**

- [x] Após gerar o malote SEDUC, acessar o histórico do caderno no Django Admin (`simple_history`).
- [x] Confirmar que foi registrado um evento com o motivo "**Malote gerado**".
- [x] Confirmar que o evento registra o usuário logado que realizou a exportação.

**Referência técnica (para automação):**

- URL: `/admin/exams/exam/<pk>/history/` (simple_history do Exam)
- Seletor: linha de histórico com `change_reason` = "Malote gerado" e `history_user` = usuário logado
- Estado esperado: registro em `Exam.history` com `_change_reason = 'Malote gerado'` e `_history_user = request.user`
- Fixture: `Exam` com `HistoricalRecords`; chamada à view de exportação que define `exam._change_reason` e `exam._history_user` (omr/views.py linhas ~2912-2913)

## 6. Visual and Layout Validation (Validação Visual e de Layout)

A tarefa envolve mudanças de UI (modal de exportação de malote SEDUC e renderização do PDF do gabarito). O QA deve tirar prints/prints de tela das seguintes telas e comparar lado a lado com o esperado (não há Figma nesta task, então a referência é o comportamento descrito na task e nos testes automatizados existentes):

- [x] Modal "**Exportar malote SEDUC**" aberto: título, checkbox "**Cartão resposta com área para etiqueta**", botões "**Cancelar**" e "**Exportar**" (template `exam_list_new.html`, modal `#exportSeducBag`). ![](../evidencias/modal.png)
- [x] PDF do malote SEDUC **com etiqueta** (`label_area=1`): caixa "**Cole aqui sua etiqueta**" ao lado de "**Orientações**", sem quebra de layout (template `omr/mockups/answer_sheet_seduc.html`, `show_label_area=True`). ![](../evidencias/pdf_com_etiqueta.png)
- [x] PDF do malote SEDUC **sem etiqueta** (`label_area=0`): caixa de etiqueta ausente; bloco "**Orientações**" centralizado (`instructions-centered`). ![](../evidencias/pdf_sem_etiqueta.png)

> [!NOTE] Como não há Figma/OpenSpec mockup para estas telas, a validação visual foca na conformidade com o descrito na task e nos testes de template existentes (`test_export_seduc_bag_label_area.py`).

## 7. Bugs and Observations (Problemas Encontrados)

Reserve esta seção para documentar bugs ou problemas de UX encontrados durante a execução manual. Use alertas GitHub-style (`> [!WARNING]`, `> [!BUG]`).

Exemplo de formato (preencher apenas se houver bugs reais):

> [!BUG] Título: descrição da falha
>
> - **Context/Root Cause:** por que acontece tecnicamente.
> - **Expected Behavior:** o que a UI/API deveria ter feito.
> - **Workaround:** gambiarra temporária para continuar o fluxo.

Nenhum bug foi identificado nesta geração de plano (o plano é pré-execução). Registrar aqui durante a execução manual dos testes.

## 8. Future Improvements & Tech Debt (Melhorias Futuras)

> [!NOTE] Estender o campo `source_question_option` readonly para outras telas de edição de questão (além do Django Admin), se houver edição de alternativas no frontend.
> [!NOTE] Cobrir com testes automatizados os itens do checklist da task que ficaram fora do escopo deste plano ([25] resposta comentada, [27] obrigatoriedade em lote, [29] histórico de sincronizações).
> [!NOTE] Validar se a ação de duplicar caderno respeita a permissão `can_duplicate_exam` também no frontend (botão oculto sem permissão).

## 8.1. Knowledge Base Notes (Mapeamento Contínuo de Usabilidade)

Para cada tela testada, verificar/criar o arquivo de mapeamento em `.ai_qa_acervo/docs/tests/usability/<template_name>.md` (nome batendo exatamente com o template HTML):

- `- [x] O arquivo de mapeamento foi nomeado refletindo exatamente o template HTML (Django) ou rota/componente (SPA Aluno), e não a View.`
- `🔗 **[Ver Mapeamento de Tela](docs/tests/usability/exam_list_new.md)**`
- `🔗 **[Ver Mapeamento de Tela](docs/tests/usability/answer_sheet_seduc.md)**`

Arquivos de mapeamento a criar/atualizar:

1. `exam_list_new.md` — URLs: `/provas/` (listagem), modal `#exportSeducBag`, ação duplicar (`exams:exams_copy`); seletores: checkbox `seducBag.withLabelArea`, botão "Exportar"; pré-requisitos: cliente SEDUC com flag de malote, permissão `can_duplicate_exam`.
2. `answer_sheet_seduc.md` — URLs: `omr:export_seduc_bag` (`label_area` query param), `omr:export_seduc_model`; seletores: `show_label_area` no contexto, classes `instructions-centered` / `align-items: center`, texto "Cole aqui sua etiqueta" e "Orientações"; pré-requisitos: `Exam` com questões, `show_label_area` padrão `True`.

Snippet de automação sugerido (UI + data setup via mixer):

```python
# Exemplo de setup para o cenário de malote SEDUC com etiqueta
exam = mixer.blend(Exam, name='Caderno SEDUC')
# ... criar ExamQuestion com questões e alternativas ...
# Definir usuário e reason de histórico antes de exportar
exam._history_user = request.user
exam._change_reason = 'Malote gerado'
# Chamar ExportSeducBagView com label_area=1 e verificar show_label_area=True no contexto do gabarito
```

## 9. QA Retrospective (Retrospectiva de QA)

- Qual foi o principal gargalo durante os testes?
- Houve muitos idas e vindas com o desenvolvedor?
- Como o fluxo de desenvolvimento ou QA desta tarefa específica poderia ser melhorado?

## 10. Sugestões de Melhorias para o Prompt V2 (Anotações para Discussão Futura)

<!-- Anotações de melhorias -->
