Projeto FitTrack em OutSystems 11 (Reactive). O contexto completo está no texto colado abaixo (FitTrack_contexto.md). Responda em português do Brasil; sou iniciante, então vá em passos curtos, um de cada vez.

Use o MCP do OutSystems 11 (Service Studio) e a skill servicestudio-mcp-oml. Os módulos FitTrack_CS, FitTrack_BL e FitTrack_UI já estão abertos. Use o tabId do listOpenModules como eSpaceName.

Antes de mudar qualquer coisa, releia pelo MCP as actions envolvidas e confirme que estão como o contexto descreve.

Próximos passos, um de cada vez. Mostre o que vai mudar e espere o meu OK antes de cada um:

1. FitTrack_BL, WorkoutSession_Delete_BL: trocar o Assign para Validation.IsValid = WorkoutSession_Delete_CS.IsSuccess. Se for falso, preencher Validation.Message com "Não foi possível excluir a sessão.".
2. FitTrack_UI, tela WorkoutSessionDetail, ação ExcluirSessaoOnClick: trocar a chamada de WorkoutSession_Delete_CS por WorkoutSession_Delete_BL (WorkoutSessionId = WorkoutSessionId). No If, usar WorkoutSession_Delete_BL.Validation.IsValid. True vai para Destination Dashboard. False mostra um Feedback Message de erro com Validation.Message. Isso deve zerar o erro de validação da UI.
3. Corrigir o texto "Nome da Ativiade" para "Nome da Atividade" na WorkoutSessionDetail.

Regras:
- As mudanças chegam como cópia para eu revisar no Compare and Merge. Não publique nada: eu publico pelo 1-Click Publish, na ordem CS → BL → UI.
- Depois de cada passo, rode getValidationMessages no módulo alterado e me diga o resultado.
- Se o MCP não conseguir fazer algo, me passe o passo a passo manual no Service Studio.
- Ao terminar, atualize a seção 6 (Pendências) do FitTrack_contexto.md e me devolva o arquivo atualizado.

--- CONTEXTO (cole aqui o conteúdo de FitTrack_contexto.md) ---
