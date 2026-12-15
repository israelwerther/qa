# Mapeamento de Usabilidade — exam_list_new.html

## 1. URLs e Navegação

| Ação | URL / Rota | Como chegar |
|---|---|---|
| Listagem de cadernos | `/provas/` | Menu do coordenador/professor (rótulo real `[verificar]`) |
| Duplicar caderno | `exams:exams_copy` (POST) | Botão/linha de ação na listagem de cadernos |
| Abrir modal Exportar malote SEDUC | (modal `#exportSeducBag`, sem URL) | Ação "gerar/exportar malote SEDUC" na listagem |
| Exportar malote SEDUC | `omr:export_seduc_bag?label_area=<0|1>` | Botão "**Exportar**" dentro do modal `#exportSeducBag` |

## 2. Pré-requisitos para Automação (Fixtures e Permissões)

- Usuário Persona: Coordenação da unidade SEDUC, com permissão `can_duplicate_exam` e `coordination`.
- Cliente SEDUC com o módulo/flag de malote SEDUC habilitado (senão a ação de exportar não aparece no DOM).
- Fixture mixer: `mixer.blend(Exam)` + `ExamQuestion` com `Question` objetiva e 5 `QuestionOption`.
- Para histórico: `Exam` já tem `HistoricalRecords`; a view define `exam._history_user = request.user` e `exam._change_reason = 'Malote gerado'`.

## 3. Seletores DOM e Ações

### Modal Exportar malote SEDUC (`#exportSeducBag`)
- Título do modal: texto "**Exportar malote SEDUC**" (`.modal-title`)
- Checkbox área de etiqueta: `<input type="checkbox" ... v-model="seducBag.withLabelArea" />`
- Rótulo do checkbox: texto "**Cartão resposta com área para etiqueta**"
- Botão Cancelar: texto "**Cancelar**" (`data-dismiss="modal"`)
- Botão Exportar: texto "**Exportar**" (`@click="confirmExportSeducBag"`)

### JavaScript (referência técnica)
- `openSeducBag(examId)` → define `this.seducBag.examId` e abre `$('#exportSeducBag').modal()`
- `confirmExportSeducBag()` → monta URL com `label_area = this.seducBag.withLabelArea ? '1' : '0'` e `window.location.href`
