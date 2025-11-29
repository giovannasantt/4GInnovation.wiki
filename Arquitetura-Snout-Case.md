# Arquitetura Central e Padrões de Projeto

O projeto utiliza uma arquitetura baseada em serviços centralizados (Managers) que coordenam entidades menores.

**Padrões de Design Utilizados**

- Singleton: Utilizado extensivamente nos gerenciadores (InputManager, GameCore, UIManager, AudioManager, PuzzleManager, InventoryManager, DialogueManager) para garantir acesso global e instância única.

- State Machine (FSM): Controla o comportamento do jogador e dos inimigos.

- Factory: Utilizado na criação de nós hipóteses.

- Observer: Utilizado para chamar funções quando certos eventos são invocados.

- Command / Bridge: Implementado na integração entre a engine Ink e o código C#.

- Mediator: O UIManager atua como mediador entre os dados do jogo e a representação visual, evitando que componentes de UI (como ItemUnlockedUI) acessem a lógica de jogo diretamente.

## Arquitetura de Estados do Jogador 

O controle do jogador opera sobre um padrão State Machine, onde a lógica de atualização (Update) e entrada (Input) é delegada a classes concretas derivadas de PlayerBaseState.

- Gerenciamento de Contexto: A transição entre estados (ex: PlayerNormalState para PlayerInvestigatingState) altera não apenas a lógica de movimento, mas reconfigura subsistemas inteiros. Por exemplo, ao entrar em PlayerInvestigatingState, o sistema altera a perspectiva da câmera para FirstPerson e desabilita a movimentação (CanMove = false), enquanto PlayerBrainstormState libera o cursor do mouse e desativa inputs de câmera.

- Desacoplamento por Eventos: O estado de investigação dispara eventos estáticos OnPlayerInvestigating e OnPlayerInvestigateLeave, permitindo que outros sistemas (como UI ou Áudio) reajam sem referência direta à instância do jogador.

- Lógica de Morte: O PlayerDeadState isola a lógica de Game Over, alterando visualmente o material do jogador para preto e invocando o método central GameplayCore.instance.Die().

## Sistema de Mindset

O sistema implementa uma mecânica de gráfico visual onde MindsetObjects são instanciados e conectados em tempo real dentro de um Canvas.

- Injeção de Dependência de Dados: Cada MindsetObject é hidratado por um MindsetData, que contém dados importantes: ObjectToLink (o objeto necessário) e ObjectFormedUponConnection (o resultado da fusão).

- Algoritmo de Posicionamento UI: A MindsetFactory utiliza um algoritmo de tentativa e erro para posicionar nós. Ela calcula os cantos do RectTransform do Canvas para definir limites min/max. Para evitar sobreposição, o método GetSafeRandomPosition itera até 10 vezes, verificando a Vector2.Distance contra todos os spawnedObjects existentes antes de validar uma posição.

- Validação de Conexão: O método TryConnect(a, b) do MindsetManager valida se a.ObjectToLink == b ou vice-versa. O sucesso invoca o desbloqueio de um novo nó; a falha dispara o evento OnMindsetUnlockFail.

## Diálogo 

O DialogueManager atua como um wrapper complexo para a runtime da engine Ink, servindo como ponte entre o script narrativo e a lógica C# da Unity.

- Binding de Funções Externas: O gerenciador expõe uma API robusta para o script Ink via BindExternalFunction. Isso permite que o texto narrativo controle diretamente a máquina de estados do jogo, executando ações como:

- Gestão de Inventário: GetItem chama diretamente o InventoryManager.

- Controle de Câmera: ChangePerspective alterna os modos de câmera do jogador em tempo real.

- Injeção de Puzzles: Comandos como StartLockPickPuzzle pausam o diálogo e iniciam minigames no PuzzleManager.

## Gerenciamento de Puzzles e Input Mapping

O PuzzleManager centraliza a lógica de minigames, manipulando o Input System para isolar controles.

- Troca de Contexto de Input: Ao iniciar um puzzle, o gerenciador invoca InputManager.instance.ChangeMap (ex: para "LockPick" ou "Gameplay"), garantindo que entradas de movimento do jogador não interfiram no minigame.

- Lógica Vetorial do LockPick: O puzzle de lockpick gera aleatoriamente uma sequência de Vector2Int (filtrando diagonais e zeros). No Update, ele compara o vetor de input normalizado do jogador contra o passo atual da sequência lockPickSteps. Erros ou timeout resultam em penalidade de HP direta via Player.instance.Health.LoseHealth.

## UI

O UIManager gerencia a visibilidade de interfaces complexas sem desativar GameObjects abruptamente, mantendo o estado visual fluido.

- Manipulação de Alpha: Utiliza CanvasGroup para controlar opacidade. Métodos como FadeInCanvasGroup usam a biblioteca DOTween para interpolar o valor de alpha de 0 a 1. A desativação do GameObject ocorre apenas no callback .OnComplete() da tween, garantindo que a animação termine antes do objeto sair da hierarquia ativa.

- Feedback de Itens: A notificação de item ganho (ShowItemGainedUI) utiliza uma sequência de animações: ativação do objeto, preenchimento de dados (IUIDataSettable), movimentação local (DOLocalMoveX) e uma corrotina de espera antes de mover o objeto para fora dos limites da tela.

## Sistema de Áudio

- Manipulação de DSP: Para efeitos de "abafamento" (ex: menus ou pausa), o sistema acessa diretamente o componente AudioLowPassFilter. Corrotinas (SmoothMuffleBGM) interpolam a propriedade cutoffFrequency entre 5000Hz (aberto) e 400Hz (abafado) em tempo real, independentemente da escala de tempo do jogo (Time.unscaledDeltaTime).

- Randomização de Pitch: O método PlayRandomSFX aplica variações estocásticas ao pitch da fonte de áudio (minPitch a maxPitch) a cada reprodução, evitando a fadiga auditiva causada por repetições idênticas de samples.