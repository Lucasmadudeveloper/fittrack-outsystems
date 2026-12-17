# FitTrack: contexto do projeto (OutSystems 11)

> Resumo vindo de uma conversa anterior, **conferido pelo MCP (somente leitura) em 17/12/2026**.
> Responda sempre em português do Brasil. O usuário é iniciante em OutSystems: passos curtos, um de cada vez.

## 1. O projeto

App de treinos HYROX em **OutSystems 11, Reactive Web**, ambiente pessoal.

| Módulo | Tipo | Papel |
|---|---|---|
| **FitTrack_CS** | Service | Entidades e Server Actions de dados |
| **FitTrack_BL** | Service | Regras de negócio; chama o CS |
| **FitTrack_UI** | Reactive | Telas; só chama o BL |

**Ordem de publicação: CS → BL → UI.** A UI nunca chama Server Action do CS direto.

## 2. Modelo de dados (FitTrack_CS), conferido

- **Athlete**: Id, UserId, DisplayName, DivisionId, Gender, WeightKg, TargetTimeSeconds, CreatedOn, UpdatedOn, HeightCm, BirthDate.
- **HyroxDivision** (Static): Pro, Relay, Open, Doubles.
- **HyroxStation** (Static; Label, Order, DefaultDistanceMeters, DefaultReps, Unit): SandbagLunges, SledPush, WallBalls, SledPull, BurpeeBroadJump, FarmersCarry, SkiErg, Rowing.
- **WorkoutType** (Static): BrickSession, FullSimulation, HalfSimulation, StationFocus, RunningIntervals.
- **WorkoutSession**: AthleteId, WorkoutTypeId, DivisionId, SessionDate, Title, TotalDurationSeconds, TotalDistanceMeters, RPE, Notes, IsCompleted, CreatedOn.
- **RunSplit**: WorkoutSessionId, HyroxStationId, SplitOrder, DistanceMeters, RunDurationSeconds, TransitionDurationSeconds, PaceSecondsPerKm, AvgHeartRate, Notes.
- **StationPerformance**: WorkoutSessionId, HyroxStationId, StationOrder, DurationSeconds, DistanceMeters, RepsCompleted, WeightKg, SetsCount, RPE, Notes.
- **Delete Rule de `WorkoutSessionId` em RunSplit e StationPerformance = Delete (cascata).** Apagar a sessão apaga os filhos sozinho; não há risco de erro de FK.

## 3. Server Actions, conferidas

**FitTrack_CS:** Athlete_CreateOrUpdate_CS, Athlete_GetByUserId_CS, RunSplit_CreateOrUpdate_CS, RunSplit_Delete_CS, StationPerformance_CreateOrUpdate_CS, StationPerformance_Delete_CS, WorkoutSession_CreateOrUpdate_CS, WorkoutSession_Delete_CS.

- `WorkoutSession_Delete_CS` **já está corrigida**: `Start → DeleteWorkoutSession(Id = Id) → Assign IsSuccess = True → End`. Sem erros de validação.

**FitTrack_BL:** Athlete_GetByUserId_BL, Athlete_GetProfile, Athlete_GetProgressSummary_BL, Athlete_SaveProfile, Athlete_Save_BL, Gender_GetOptions, RunSplit_Save_BL, StationPerformance_Save_BL, WorkoutSession_CreateOrUpdate_BL, WorkoutSession_Delete_BL, WorkoutSession_GetSummary_BL. Sem erros de validação.

- `WorkoutSession_Delete_BL`: Input `WorkoutSessionId`; chama o CS; **Output é `Validation` (ValidationResult), não `IsSuccess`**. Hoje faz `Validation.IsValid = True` sem olhar o `IsSuccess` do CS.

**Structures (BL):** AthleteProfile, AthleteProgressSummary, GenderOption, RunSplitInput, StationPerformanceInput, ValidationResult (IsValid, Message), WorkoutSessionInput, WorkoutSessionSummary (SessionId, Title, SessionDate, WorkoutTypeLabel, DivisionLabel, TotalRunSeconds, TotalRoxzoneSeconds, TotalStationSeconds, TotalDurationSeconds, TotalDistanceMeters, AvgPaceSecondsPerKm, RPE).

- Atenção: em `StationPerformanceInput`, `HyroxStationId` é **Text(50)**; em `RunSplitInput` é do tipo HyroxStation Identifier. Vale padronizar.

## 4. Telas (FitTrack_UI)

MainFlow: **AthleteProfile**, **Dashboard**, **WorkoutSessionDetail**. Common: Login, InvalidPermissions.

- `WorkoutSessionDetail` / `ExcluirSessaoOnClick` (estado atual):
  `Start → WorkoutSession_Delete_CS (chama o CS direto!) → If IsSuccess → (só ramo False) Destination WorkoutSessionDetail`.
  **Erro de validação:** o If precisa de 2 saídas.
- Label "Nome da Ativiade" ainda com erro de digitação.
- Avisos: local `SessionSummary` não usada; Client Action `FormatDuration` não usada; telas sem roles (aviso normal, pode ignorar).

## 5. Aprendizados e convenções

- A UI chama **só o BL**. O CS é dado puro.
- Output do BL `WorkoutSessionId` é Long Integer; na UI use `LongIntegerToIdentifier(...)`.
- Dropdown Reactive só trabalha com List.
- Actions com `ListAppend` não podem ser Function.
- `User_GetName()` não recebe argumento.
- Em Assign de muitos campos, confira cada linha.
- Output Parameter ≠ Input Parameter.
- Tempo-alvo: banco em segundos, tela em minutos.
- Dados antigos de teste podem estar inconsistentes (ex.: Athlete Id 2).
- Mudou o CS (ex.: novo output)? **Publique o CS antes** de usar a novidade no BL; senão o BL dá "Can't identify ... element in expression". O mesmo vale do BL para a UI.
- MCP: os nomes simples dos módulos às vezes falham ("OML not found"); usar o **tabId** do `listOpenModules` resolve.

## 6. Pendências, em ordem

1. ~~`WorkoutSession_Delete_CS`~~ **feito** (conferido em 17/12/2026). FK não é problema: Delete Rule em cascata.
2. ~~`WorkoutSession_Delete_BL`~~ **feito e mesclado** (17/12/2026): Assign com `Validation.IsValid = WorkoutSession_Delete_CS.IsSuccess` e `Validation.Message = If(..., "", "Não foi possível excluir a sessão.")`. CS publicado. **Falta: salvar e publicar o BL.** (Opcional no futuro: conferir se a sessão é do atleta logado antes de apagar.)
3. ~~UI, `ExcluirSessaoOnClick`~~ **feito e mesclado** (17/12/2026): chama `WorkoutSession_Delete_BL`; If `IsValid` → True: Dashboard; False: Message (Error) com `Validation.Message` → End. UI sem erros. **Falta: salvar e publicar a UI e testar excluir uma sessão.** A UI não chama mais nenhuma action do CS.
4. Link/botão **"Meu perfil"** para `AthleteProfile` no Dashboard ou no menu.
5. **`SessionSummary`**: na `GetWorkoutSessionOnAfterFetch`, chamar `WorkoutSession_GetSummary_BL` e mostrar os KPIs.
6. Acabamento: RPE entre 1 e 10; corrigir "Nome da Ativiade"; validações de peso (30–300) e altura (100–250) no `Athlete_SaveProfile`; apagar `FormatDuration` se não for usar; padronizar `StationPerformanceInput.HyroxStationId`; avaliar Gender como Static Entity.

## 6.1 Roteiro para terminar o app (definido em 17/12/2026)

Estado: excluir sessão funciona e volta ao Dashboard. Label "Nome da Atividade" corrigido pelo usuário. **Dashboard está vazio** (só Layout + Menu).

- ✅ **Fase 1 mesclada na UI (17/12):** links Início/Nova sessão/Meu perfil no `PageLinks` do Menu; títulos nas 3 telas; "Voltar" no Actions do detalhe.
- ✅ **Fase 2a mesclada no BL (17/12):** Structure `WorkoutSessionListItem` (SessionId [Identifier WorkoutSession], Title, SessionDate, WorkoutTypeLabel, TotalDurationSeconds, TotalDistanceMeters, RPE, IsCompleted) e `WorkoutSession_GetList_BL` (sem input; Output `Sessions`; Athlete_GetByUserId_CS → aggregate `GetAthleteSessions` WorkoutSession LEFT JOIN WorkoutType, filtro AthleteId, data desc → For Each + ListAppend). **Publicar o BL.**
- Action/Structure **nova** em outro módulo: o MCP não adiciona dependência. O usuário precisa marcar em **Manage Dependencies** (Ctrl+Q) no módulo consumidor; depois o MCP já enxerga.
- ✅ **Fase 2b mesclada na UI (17/12):** Dashboard com Data Action `GetDashboard` (Athlete_GetByUserId_BL → Athlete_GetProgressSummary_BL(LongIntegerToIdentifier(AthleteId)) → WorkoutSession_GetList_BL; outputs `Progress`, `Sessions`). Tela: 4 cards (OSUI `Card`), cabeçalho "Minhas sessões" + botão "Nova sessão", If `Sessions.Empty` → card vazio; senão List de cards clicáveis → WorkoutSessionDetail(SessionId). `FormatDuration` virou **Function = Yes** e é usada nas expressões. **Publicar a UI e testar.**
- Obs.: o input de `Athlete_GetByUserId_CS` chama-se `UserID` (D maiúsculo).
- **Fase 1, navegação:** Menu (bloco Common/Menu) com Início (Dashboard), Nova sessão (WorkoutSessionDetail sem Id) e Meu perfil (AthleteProfile). Botão Voltar no detalhe.
- **Fase 2, Dashboard:** BL novo `WorkoutSession_GetList_BL` (sessões do atleta logado, data desc). Tela: KPIs (`Athlete_GetProgressSummary_BL`), lista de sessões clicável → detalhe, botão "Nova sessão", estado vazio.
- **Fase 3 – plano detalhado (17/12):**
  - 3a (BL): `RunSplit_GetList_BL`, `StationPerformance_GetList_BL` (com Label da estação, ordenados), `RunSplit_Delete_BL`, `StationPerformance_Delete_BL`, `WorkoutSession_RecalculateTotals_BL` (soma corridas+transições+estações → TotalDurationSeconds; soma distâncias de corrida → TotalDistanceMeters; chamado depois de salvar/excluir corrida ou estação). Completar `WorkoutSession_GetSummary_BL` (TotalRun/Roxzone/Station, pace médio, labels).
  - ✅ **3a mesclada no BL (17/12):** Structures `RunSplitItem` e `StationPerformanceItem` (Id Long Integer, HyroxStationId [Identifier HyroxStation], StationLabel + campos). Actions: `RunSplit_GetList_BL(WorkoutSessionId)` → `Splits`; `StationPerformance_GetList_BL(WorkoutSessionId)` → `Stations`; `RunSplit_Delete_BL(RunSplitId)` e `StationPerformance_Delete_BL(StationPerformanceId)` → `Validation`; `WorkoutSession_RecalculateTotals_BL(WorkoutSessionId)`. Os dois Save_BL chamam o recálculo depois do CreateOrUpdate. `GetSummary_BL` agora preenche labels, TotalRun/Roxzone/Station e AvgPace. **Publicar o BL e marcar as 4 actions + 2 structures novas em Manage Dependencies da UI.**
  - Pendente (pequeno): `StationPerformanceInput.HyroxStationId` ainda é Text (Save_BL usa TextToIdentifier). Na UI, passar `IdentifierToText(...)` ou padronizar depois.
  - ✅ **3b mesclada na UI (17/12):** Data Action `GetSessionSummary` em WorkoutSessionDetail (If `WorkoutSessionId <> NullIdentifier()` → WorkoutSession_GetSummary_BL → output `Summary`). No topo do MainContent: If (sessão salva) com título "Resumo da sessão", linha tipo · categoria e 7 cards (tempo total, distância, pace, RPE, corrida, roxzone, estações). Variável local `SessionSummary` (não usada) foi removida. **Publicar a UI e testar.**
  - ✅ **3c mesclada na UI (17/12):** em WorkoutSessionDetail: aggregate `GetHyroxStations` (ativas, por Order), Data Action `GetRunSplits` (→ RunSplit_GetList_BL), variáveis `RunForm` (RunSplitInput), `RunMin/RunSec/TransMin/TransSec`, `ShowRunForm`. Screen actions `NovaCorridaOnClick` (ordem = n+1, estação seguinte sugerida, 1000 m), `EditarCorridaOnClick(Split)`, `SalvarCorridaOnClick` (min*60+seg → RunSplit_Save_BL → refresh GetRunSplits + GetSessionSummary), `ExcluirCorridaOnClick(RunSplitId)` (→ RunSplit_Delete_BL, confirmação no botão), `CancelarCorridaOnClick`. Tela: seção "Corridas" no fim do MainContent (só sessão salva), botão Adicionar, formulário num Card (Form `RunFormWidget`), lista em Cards com Editar/Excluir e estado vazio. **Publicar a UI e testar.**
  - ✅ **3d mesclada na UI (17/12):** Data Action `GetStationPerformances` (→ StationPerformance_GetList_BL), variáveis `StationForm`, `StationIdSel` (Identifier HyroxStation, ligado ao dropdown), `StMin/StSec`, `ShowStationForm`. Ações Nova/Editar(Station)/Salvar/Excluir(StationPerformanceId)/CancelarEstacaoOnClick. Nova estação sugere a próxima estação e preenche distância/reps padrão. Salvar converte `IdentifierToText(StationIdSel)` (o Id de HyroxStation é Text, então o Text em StationPerformanceInput é coerente). Seção "Estações" depois de "Corridas". **Fase 3 concluída — publicar a UI e testar.**
  - ✅ **Ajuste Salvar Sessão (17/12):** `SalvarSessaoOnClick`, no ramo de sucesso, agora também faz `SessionForm.WorkoutSession.Id = WorkoutSessionId` (evita criar sessão duplicada ao salvar de novo), Refresh de GetSessionSummary, GetRunSplits e GetStationPerformances, e mostra "Sessão salva. Agora adicione as corridas e estações." A tela continua aberta. Para a fase 5: rótulo "Is Completed" ainda em inglês e ícones do menu não aparecem.
  - Estado atual lido: `RunSplit_Save_BL`/`StationPerformance_Save_BL` existem (Input structures, Output Id Long Integer + Validation). `GetSummary_BL` só preenche Id/Title/Date/Duration/Distance/RPE. O formulário da sessão não tem campos de duração/distância.
- **Fase 3, detalhe completo:** corridas (RunSplit) e estações (StationPerformance) na tela: BL de listar/excluir, listas com adicionar/editar/remover; KPIs do `SessionSummary` (pendência 5).
- **Fase 4, regras:** RPE 1–10, peso 30–300, altura 100–250, só ver/editar/excluir sessão do próprio atleta.
  - ✅ **Fase 4 mesclada no BL (17/12):** nova action privada `WorkoutSession_IsOwner_BL(WorkoutSessionId) → IsOwner` (Athlete_GetByUserId_CS(GetUserId()) + aggregate). `WorkoutSession_CreateOrUpdate_BL`: o input `AthleteId` agora é sempre substituído pelo atleta do usuário logado (antes aceitava o valor vindo da tela). Regras: perfil existente, dono ao editar, título obrigatório, RPE 1–10 (0 = não informado). `RunSplit_Save_BL`/`StationPerformance_Save_BL`: dono da sessão, item pertence à sessão (aggregate `GetItemToUpdate`), ordem ≥ 1, distância > 0 (corrida), tempos ≥ 0, FC 40–230, estação obrigatória, peso 0–300, RPE 1–10. Deletes (sessão, corrida, estação) e leituras (`RunSplit_GetList_BL`, `StationPerformance_GetList_BL`, `GetSummary_BL`) checam o dono. Peso 30–300 e altura 100–250 do perfil **já existiam** em `Athlete_SaveProfile`. `Athlete_Save_BL` (sem regras) parece não usado; ver na fase 7. Mensagens de erro vêm em `Validation.Message`, que a UI já mostra. Pendente menor: `CreatedOn` é regravado com CurrDateTime() a cada edição. **Publicar BL e depois UI (sem mudança na UI, mas por segurança) e testar.**
  - ✅ **UI (17/12):** a mensagem de erro do `SalvarSessaoOnClick` agora mostra `WorkoutSession_CreateOrUpdate_BL.Validation.Message` (ou "Não foi possível salvar a sessão." se vier vazia). Publicar BL → UI.
- **Fase 5, visual:** tema HYROX (preto + amarelo), cards, ícones, tempos em mm:ss (reaproveitar `FormatDuration`), layout mobile.
  - ✅ **Fase 5 mesclada na UI (17/12):** CSS HYROX acrescentado no fim do **stylesheet do tema FitTrack_UI**, depois das @font-face, começando com a regra guarda `.ft-hyrox-start { }`. Inclui: --color-primary #FFE600, botões primários amarelos com texto preto, menu lateral preto com link ativo amarelo, ícones do menu forçados a aparecer, títulos em caixa alta, cards com borda arredondada e regras mobile (padding menor, botões de 44px). O rótulo IsCompleted_Label passou a ser "Sessão concluída". O MCP acusa o erro InvalidIconLibrary, que é esperado: o validador do Service Studio não acusa nada (0 erros) e a Icon Library **não** deve ser alterada pelo MCP. Se os ícones do menu ainda não aparecerem, verificar no Service Studio a propriedade Icon Library do tema. **Publicar a UI e conferir no navegador.**
- **Fase 6, progresso:** gráfico de evolução (OutSystemsCharts, dependência manual) e comparação com tempo-alvo.
  - ✅ **6a mesclada no BL (17/12):** Structure `ProgressPoint` (SessionId, SessionDate, Title, TotalDurationSeconds). Action `Athlete_GetSimulationHistory_BL()` → `Points` (somente simulações completas do atleta logado: tipo FullSimulation, IsCompleted e duração > 0, ordenadas por data crescente) e `TargetTimeSeconds` (vem do Athlete). Na UI o OutSystemsCharts tem o bloco `LineChart(DataPointList*)`, cujo DataPoint é Value, Label, SeriesName, Color e Tooltip. **Falta:** publicar o BL, marcar a action e a structure no Manage Dependencies da UI e então fazer a 6b (gráfico no Dashboard com as séries Simulação e Meta, em minutos).
  - ✅ **6b mesclada na UI (17/12):** No Dashboard foi criada a Data Action `GetProgressChart`, que devolve `DataPoints` (lista de DataPoint do OutSystemsCharts) e `TargetTimeSeconds`. Ela monta duas séries em minutos com 1 casa decimal: Simulação (#E6CF00), com a data dd/MM/yy como rótulo, e Meta (#78716C), que só entra se houver meta. Abaixo dos KPIs entrou um Card "Evolução nas simulações" com um subtítulo (minutos e meta) e um If: lista vazia mostra uma mensagem explicativa; com dados, mostra o LineChart `ProgressChart` (altura 300px). **Falta:** publicar a UI e conferir no navegador. Ficou ✅ a Fase 6, só falta a 7 (limpeza).
- **Fase 7, limpeza:** avisos, dados de teste, Gender como Static Entity.
  - ✅ **7a mesclada no BL (17/12):** CreatedOn corrigido no `WorkoutSession_CreateOrUpdate_BL`. Entrou a aggregate `GetExistingSession` (Id = LongIntegerToIdentifier(Input.Id)) entre o If "Regras OK?" e o Assign, e CreatedOn passou a ser `If(GetExistingSession.List.Empty, CurrDateTime(), …CreatedOn)`. **Falta publicar o BL.**
  - Leitura da fase 7: CS e BL estão sem avisos, e a UI não chama nenhuma action do CS. Os avisos "Missing roles" e ".woff2" são falsos alarmes: as roles estão corretas e a parte offline não se aplica.
  - ✅ **7b (17/12):** concluída. A UI desmarcou e o BL apagou (merge ok); falta publicar o BL. Antes era: desmarcar `Athlete_Save_BL` na UI (Manage Dependencies) e depois apagá-la no BL, porque ela não tem uso nem regras e recebe UserId de fora.
  - ✅ **7c (17/12), feita pelo usuário:** desmarcar na UI as 8 actions *_CS, `WorkoutSession_RecalculateTotals_BL` e o OutSystemsMaps. As entidades do CS ficam.

## 7. Regras de trabalho

1. Comece só lendo e compare com este arquivo.
2. Mudanças pequenas, uma por vez; descreva antes.
3. Nada de publicar sem o usuário pedir (1-Click Publish, CS → BL → UI).
4. Escrita pelo MCP está em Beta e chega para revisão no Compare and Merge.
5. Ao terminar cada item, atualizar a seção 6.

### 6.2 Visual para portfólio (iniciado em 17/12)
TabIds atuais: UI = `Window 1+0/78d84d918f164e9a9814e7734f91b8da`, BL = `Window 1+4/f8d2fe80c5e44c1ea7ff0878af761e2a`, CS = `Window 1+3/1fa4c0533da3482e9540de8a069666d8`.
Imagens na UI: image_01 (largada lotada), image_02 (sled push em destaque), image_03 (= image_04 do usuário: corrida + wall balls), image_05 (arena escura vazia). Todas têm mais de 500 KB (só aviso).
Users oferece User_Create, User_CreateOrUpdate e EncryptPassword (ainda não estão marcadas no BL).

- ✅ **Etapa 1a, BL (merge ok):** `Athlete_GetProgressSummary_BL` foi refeita: Athlete_GetByUserId_CS(GetUserId()), depois GetWorkoutSessionsByAthleteId, depois GetCompletedSimulations (FullSimulation + IsCompleted + duração > 0, ordenada pela duração), depois GetRunSplits (RunSplit × WorkoutSession, filtro de join), depois um ForEach que soma RunSeconds e RunMeters, depois o Assign Resumo. Ela preenche CompletedSimulations, BestFullSimulationSeconds e AvgRunPaceSecondsPerKm. O input AthleteId ficou sem uso (aviso UnusedElement); dá para removê-lo junto com a UI no futuro.
- ✅ **Etapa 1b, UI (merge ok):** a seção do tema a partir de `.ft-hyrox-start` foi reescrita (v2). O menu lateral ficou preto com `!important`, texto claro, ícones amarelos e o link ativo amarelo com texto preto.
- ✅ **Etapa 2 (merge ok):** GetEntryEspaceName() foi trocado por "FitTrack" no ApplicationTitle e no Login. O wrapper do título ganhou a classe `ft-brand`: barra amarela inclinada (::before) + selo "HYROX" (::after); o logo "Ft" fica oculto por CSS. Imagens comprimidas em Downloads\\FitTrack_imagens (01, 02, 04, 05; 76 a 177 KB). O image_03 do módulo é uma cópia do image_02, e o image_04 (corrida + wall balls) ainda não foi importado.
- ✅ **Etapa 3 (merge ok):** o container do Login virou "login-screen ft-login". Entrou o container ft-login-hero no início, com a Image image_02 (object-fit cover), um degradê (::after) e os textos ft-login-tag, ft-login-title "Treine. Registre. Evolua." e ft-login-sub. Também entrou ft-login-welcome no login-logo, e os textos foram traduzidos (E-mail, Senha, Lembrar de mim, Esqueci a senha, Entrar). CSS no tema a partir de `.ft-login-start`: o formulário fica numa coluna branca de 460px e, abaixo de 900px, a foto vai para o topo (260px). Usa :has() no .layout.blank para o fundo preto.
- ✅ **Etapa 4a, BL (merge ok):** `User_Register_BL(Name, Email, Password)` → `UserId` e `Validation`. Users.User_Create exige o role UserManager, então o cadastro usa CreateUser do (System) com EncryptPassword (Username = e-mail em minúsculas). Regras: nome obrigatório; e-mail com @ e ponto e sem espaço; senha com 8+ caracteres; e-mail ainda sem conta (User_GetIdByUsername). User_Create e User_CreateOrUpdate ficaram marcados sem uso e podem ser desmarcados.
- ✅ **Etapa 4b, UI (merge ok):** tela Common/CriarConta (Anonymous+Registered) no visual do Login (image_02 e classes ft-login), com Nome, E-mail (variável tipo Email), Senha (+dica) e Confirmar senha, uma caixa de erro (ErrorMessage) e o botão Criar conta. A ação CriarContaOnClick confere as senhas → User_Register_BL → se OK, DoLogin → AthleteProfile; senão mostra Validation.Message. Login ganhou "Ainda não tem conta? Criar conta" e a tela nova tem "Já tem conta? Entrar". CSS a partir de `.ft-signup-start`. Avisos aceitos: Security Warning (cadastro público de propósito) e ConsecutiveServerInteractions.
- ✅ **Etapa 5 (merge ok):** container "ft-banner margin-bottom-l" no início do MainContent do Dashboard, com a Image image_05 (cover), um degradê escuro (::after) e os textos ft-login-tag "SEU PAINEL HYROX", ft-banner-title e ft-banner-sub. CSS a partir de `.ft-banner-start`; abaixo de 768px o banner fica mais baixo e o degradê vertical.
- ✅ **Etapa 6a (merge ok):** o perfil já usava minutos (TargetMinutes ×60 ao salvar, ÷60 ao carregar). O rótulo virou "Tempo alvo na prova (minutos)", com o prompt "Ex.: 90 para 1h30". A meta 01:15 do usuário é um valor antigo (75 s): basta salvar o perfil de novo com os minutos.
- ⏳ **Etapa 6b (manual, usuário):** renomear FitTrack_UI para FitTrack e definir a tela inicial = Dashboard no Service Studio. Depois disso o tema continua com o nome FitTrack_UI (não precisa mudar).

### 6.3 Extras pedidos depois (17/12)
- ✅ **Tela "O que é o HYROX" (merge ok):** MainFlow/OQueEHyrox (Registered), com o layout do Dashboard e o Menu. Tem o banner image_04, um card de introdução, a grade com as 8 estações, as 4 categorias e a dica "Como o FitTrack ajuda". No Menu entrou o link "O que é o HYROX" (ícone info-circle) depois de "Nova sessão". CSS a partir de `.ft-hyroxinfo-start`.
- ✅ **Foto, parte CS (merge ok):** entidade pública AthletePhoto com Id, AthleteId (FK Athlete, obrigatório, Delete Rule = Delete, AutoIndex_AthleteId único), Photo (Binary Data, obrigatório), FileName (Text 250) e UpdatedOn. Update Behavior = Optimized (Changed Attributes). Action pública AthletePhoto_CreateOrUpdate_CS(Source) → Id.
- ✅ **Foto, parte BL (merge ok):** Athlete_SavePhoto_BL(Photo, FileName) → Validation: Athlete_GetByUserId_CS(GetUserId()) → GetExistingPhoto → Regras (perfil salvo; arquivo escolhido; extensão jpg/jpeg/png/webp) → CreateOrUpdate (reaproveita o Id existente). Athlete_GetPhoto_BL() → Photo, HasPhoto. O limite de 2 MB ficou de fora: BinaryDataSize não é função nativa e exigiria a extensão BinaryData.
- ✅ **Foto, parte UI (merge ok):** AthleteProfile ganhou no topo do Form1 a linha ft-photo-row: avatar redondo (Image binária: arquivo novo ou GetPhoto.Photo, padrão User), Upload_Photo (NewPhoto/NewPhotoFileName), botão Salvar foto → SalvarFotoOnClick (Athlete_SavePhoto_BL → mensagem ok/erro → Refresh GetPhoto). Bloco Common/UserInfo (menu) ganhou a data action GetPhoto e a imagem virou binária com padrão User. CSS a partir de .ft-photo-start. Falta: usuário publicar a UI e testar.
- ❌ **Login com Google:** descartado pelo usuário (O11 não tem o provedor pronto; precisaria de Forge + Google Cloud).
- ✅ **Esqueci a senha (merge ok):** tela Common/EsqueciSenha (Anonymous+Registered, LayoutBlank, mesmo visual do Login/Criar conta): aviso de que a recuperação por e-mail não está ativa na versão de demonstração, botão "Criar uma nova conta" e link "Voltar ao login". O link "Esqueci a senha" do Login aponta para ela; a action vazia ForgotPassword do modelo foi apagada. CSS a partir de .ft-forgot-start. Recuperação por e-mail (SMTP) descartada pelo usuário.
