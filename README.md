# FitTrack: diário de treinos HYROX

Aplicativo web para atletas de **HYROX** registrarem treinos, corridas e estações, acompanharem a evolução e se prepararem para a prova.

Feito em **OutSystems 11 (Reactive Web)** como projeto de portfólio.

> Este repositório guarda a documentação do projeto. O código vive nos módulos OutSystems (arquivos `.oml`).

## Funcionalidades

- **Login e cadastro próprios:** criação de conta com validação de nome, e-mail, senha (mínimo de 8 caracteres) e e-mail repetido. Login automático após o cadastro.
- **Painel (Dashboard):** indicadores de progresso e a lista das sessões do atleta, da mais recente para a mais antiga.
- **Sessões de treino:** cadastro de simulados completos, meio simulados, treinos de estação, intervalados e *brick sessions*.
- **Corridas e estações:** em cada sessão, registro dos trechos de corrida (pace, transição/Roxzone, frequência cardíaca) e das 8 estações (tempo, distância, repetições, carga, RPE).
- **Totais automáticos:** tempo total, distância, tempo em corrida, em Roxzone e em estações, e pace médio, recalculados a cada alteração.
- **Meu perfil:** divisão (Open, Pro, Duplas, Revezamento), peso, altura, tempo-alvo de prova em minutos e **foto de perfil**, que também aparece no menu.
- **O que é o HYROX:** página explicativa com as 8 estações, as categorias e como o app ajuda no treino.

## Arquitetura

O app segue a separação em três camadas:

| Módulo | Tipo | Responsabilidade |
|---|---|---|
| `FitTrack_CS` | Service | Entidades e ações de dados (*Core Services*) |
| `FitTrack_BL` | Service | Regras de negócio e validações (*Business Logic*) |
| `FitTrack_UI` | Reactive Web | Telas, que chamam **apenas** o BL |

Publicação sempre na ordem **CS → BL → UI**.

### Modelo de dados

- **Athlete**: perfil do atleta, ligado ao usuário da plataforma.
- **AthletePhoto**: foto de perfil (uma por atleta).
- **WorkoutSession**: sessão de treino.
- **RunSplit**: trechos de corrida da sessão.
- **StationPerformance**: desempenho em cada estação.
- **Entidades estáticas:** `HyroxStation` (8 estações), `HyroxDivision` e `WorkoutType`.

Apagar uma sessão apaga em cascata as corridas e as estações dela.

### Regras de negócio (exemplos)

- Cada ação de gravação devolve uma estrutura `ValidationResult` (`IsValid`, `Message`), e a tela mostra a mensagem ao usuário.
- Os totais da sessão são recalculados no BL sempre que uma corrida ou estação é salva ou excluída.
- O tempo-alvo é guardado em segundos e exibido em minutos.
- A foto aceita JPG, PNG ou WEBP, e o perfil precisa estar salvo antes.

## Tecnologias

- OutSystems 11, Reactive Web
- OutSystems UI, com tema e CSS próprios
- Módulo Users, para autenticação

## Documentação

- [`FitTrack_contexto.md`](FitTrack_contexto.md): diário técnico do projeto, com o modelo de dados, as ações e as decisões tomadas.
- [`FitTrack_prompt.md`](FitTrack_prompt.md): roteiro usado para continuar o desenvolvimento.

## Telas

Os prints ficam na pasta [`prints/`](prints/).

## Autor

**Lucas Madureira**: [github.com/Lucasmadudeveloper](https://github.com/Lucasmadudeveloper)
