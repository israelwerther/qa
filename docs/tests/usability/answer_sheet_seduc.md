# Mapeamento de Usabilidade — answer_sheet_seduc.html

## 1. URLs e Navegação

| Ação | URL / Rota | Como chegar |
|---|---|---|
| Exportar malote SEDUC (PDF do gabarito) | `omr:export_seduc_bag?label_area=<0|1>` | Modal `#exportSeducBag` → botão "**Exportar**" |
| Contexto do gabarito (ExportSeducModel) | `omr:export_seduc_model` (interno) | Chamada da view de exportação de malote |

## 2. Pré-requisitos para Automação (Fixtures e Permissões)

- `Exam` com questões (`ExamQuestion`) vinculadas.
- Parâmetro `label_area`: ausente = padrão `show_label_area=True`; `0` = `show_label_area=False`; `1` = `show_label_area=True`.
- Usuário logado definido em `exam._history_user` e `exam._change_reason = 'Malote gerado'` para auditoria do histórico do caderno.

## 3. Seletores DOM e Ações

### Template `omr/mockups/answer_sheet_seduc.html`
- Com `show_label_area == True` (com etiqueta):
  - Exibe bloco `<p class="... sheet-heading">Orientações</p>` lado a lado com `<p class="... sheet-heading">Cole aqui sua etiqueta</p>`
  - Container `table-enrollment table-intructions` SEM a classe `instructions-centered`
- Com `show_label_area == False` (sem etiqueta):
  - NÃO exibe o texto "Cole aqui sua etiqueta"
  - Container `table-enrollment table-intructions instructions-centered` com `align-items: center` (Orientações centralizado)

### Views relevantes (`fiscallizeon/omr/views.py`)
- `ExportSeducBagView.get_answer_sheet()` → gera URL com `?label_area=<0|1>`
- `ExportSeducModel.get_context_data()['show_label_area']` → booleano baseado no parâmetro `label_area`
- `exam._change_reason = 'Malote gerado'` + `exam._history_user = self.request.user` (linhas ~2912-2913)
