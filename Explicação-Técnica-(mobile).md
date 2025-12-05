# Snout's Wiki – Documentação Técnica

> Aplicativo Flutter `snouts_case_flutter` – wiki investigativa inspirada no universo do jogo **Snout's Case**.  


---

## 1. Visão conceitual do aplicativo

### 1.1. Objetivo

O **Snout's Wiki** é um aplicativo Flutter que simula um **dossiê investigativo digital** da detetive **Jessica Campos**.  
Ele funciona como uma **wiki temática** do jogo, reunindo em um só lugar:

- Arquivos de **personagens principais** (ex.: Jessica, Senhor E)
- Arquivos de **NPCs** (capangas, cientistas, civis, etc.)
- Arquivos de **locais e níveis** (Nível 1–5, ambientes da cidade)
- **História do caso** (linha do tempo, documentos, teorias)
- **Mapas** com pontos de interesse
- **Easter eggs** (relógio quebrado, símbolos, mensagens ocultas)
- **Trilha sonora** (Music Player)
- **Equipe de desenvolvimento** (tela de créditos)

Tudo é apresentado como se fossem **pastas físicas de um arquivo policial**, com papel envelhecido, carimbos, post-its e polaroides.

### 1.2. Público-alvo

- Jogadores e fãs do universo de **Snout's Case**
- Professores/avaliadores que querem analisar a arquitetura Flutter do app
- A própria equipe de desenvolvimento, como **protótipo de UI e catálogo de conteúdo**

### 1.3. Funcionalidades principais

- **Menu de categorias** em forma de pastas
- **Listagem de arquivos** com cards investigativos
- **Visualização detalhada** de cada caso (gênero, status, descrição, evidências, testemunhos)
- **Telas temáticas específicas** para alguns personagens, NPCs, níveis, mapas, músicas e easter eggs
- **Sistema de favoritos global** com ícone de estrela
- **Busca por texto** (nome do sujeito ou código do caso)
- **Navegação encadeada** entre telas com `Navigator`
- Layout **responsivo** para diferentes larguras (mobile/tablet/desktop)

---

## 2. Estrutura do projeto

### 2.1. Estrutura de pastas (alto nível)

```text
snouts_case_flutter/
├─ pubspec.yaml
├─ assets/
│  └─ images/  # Texturas, papéis, perfis, sombras, fitas, etc.
└─ lib/
   ├─ main.dart
   ├─ models/
   ├─ data/
   ├─ services/
   ├─ theme/
   ├─ components/
   ├─ widgets/
   └─ screens/
````

### 2.2. `pubspec.yaml`

* Define o nome do app, versão e SDK:

  * `environment: sdk: ">=3.0.0 <4.0.0"`
* Dependências principais:

  * `flutter` – framework base
  * `flutter_svg` – renderização de **arquivos SVG** (texturas, papéis, manchas, etc.)
  * `google_fonts` – carregamento de fontes externas (Courier Prime, Special Elite, Kalam, etc.)
* Configuração de assets:

  * `assets/images/` – todas as imagens (SVG + PNG) usadas na interface

### 2.3. `assets/images/`

Contém todos os elementos visuais que constroem a estética de dossiê:

* **Texturas e fundos**: `dark_texture.svg`, `noise_texture.svg`, `shadow_overlay.svg`
* **Papéis e containers**: `lined_paper.svg`, `paper_container_grad.svg`, `paper_header_grad.svg`
* **Sombras e manchas**: `drop_shadow.svg`, `paper_drop_shadow.svg`, `stain_1.svg`, `stain_2.svg`
* **Post-its e adesivos**: `note_yellow.svg`, `yellow_sticker.svg`, `purple_sticker.svg`
* **Elementos de UI**: `tab_shadow.svg`, `tab_overlay.svg`, `paper_clip.svg`
* **Fotos de perfis**: `jessica_profile.png`, `senhor_e_profile.png`, `bruno_profile.png`, etc.

---

## 3. Funcionamento do aplicativo (fluxo de navegação)

### 3.1. Inicialização

Arquivo: **`lib/main.dart`**

* Função `main()`:

  ```dart
  void main() {
    runApp(const SnoutsCaseApp());
  }
  ```
* `SnoutsCaseApp` (StatelessWidget):

  * Cria o `MaterialApp` raiz
  * Define:

    * `debugShowCheckedModeBanner: false`
    * `theme: AppTheme.theme` (tema global definido em `theme/app_theme.dart`)
    * `home: const HomeScreen()` (primeira tela do app)

### 3.2. Tela inicial – `HomeScreen`

Arquivo: **`lib/screens/home_screen.dart`**

* Carrega os dados:

  ```dart
  final categories = getMockCategories();
  final totalFiles = categories.fold<int>(0, (sum, cat) => sum + cat.cases.length);
  ```

* Responsividade com `MediaQuery`:

  * ≥ 1024 px → 4 colunas
  * ≥ 768 px → 3 colunas
  * < 768 px → 2 colunas

* Layout em `Stack`:

  1. Fundo de cor sólida
  2. Textura SVG (`dark_texture.svg`)
  3. Conteúdo:

     * `CaseHeader(totalFiles: totalFiles)` (logo + contador de arquivos)
     * `GridView.builder` com `FolderCard` para cada categoria
     * Rodapé com copyright

* Ao tocar numa pasta:

  * Abre `CategoryScreen` com a `Category` selecionada
  * Exceção:

    * Categoria `"historia"` → abre diretamente `HistoriaFileScreen`

### 3.3. Tela de categoria – `CategoryScreen`

Arquivo: **`lib/screens/category_screen.dart`**

* Recebe uma `Category` via construtor (`required this.category`)

* Estado interno (`StatefulWidget`):

  * `bool showFavorites` – filtro de favoritos
  * `String searchQuery` – texto da busca

* Tratamento de categorias especiais:

  * `id == 'musicas'` → redireciona para `MusicPlayerScreen`
  * `id == 'desenvolvedores'` → redireciona para `DesenvolvedoresFileScreen`
  * `id == 'mapas'` → redireciona para `MapasFileScreen`

* Integração com favoritos:

  ```dart
  return ValueListenableBuilder<Set<String>>(
    valueListenable: FavoritesService().favoriteIds,
    builder: (context, favorites, _) {
      final filteredCases = widget.category.cases.where((c) {
        final matchesSearch =
            c.subject.toLowerCase().contains(searchQuery.toLowerCase()) ||
            c.caseNumber.toLowerCase().contains(searchQuery.toLowerCase());
        final matchesFav = !showFavorites || favorites.contains(c.caseNumber);
        return matchesSearch && matchesFav;
      }).toList();
      ...
    },
  );
  ```

* Para cada `CaseFile` filtrado:

  * Exibe um **`DetailedCaseFileCard`**
  * Passa:

    * `isFavorite` (baseado no `Set<String>` de favoritos)
    * `onToggleFavorite` (chama `FavoritesService().toggleFavorite(...)`)
    * `onTap` → Navegação:

      * Casos com código específico (`SC-CHAR-001`, `SC-LOC-001`, etc.) abrem **telas temáticas** (Jessica, Níveis, NPCs específicos, Easter Eggs).
      * Demais casos → usam a tela genérica `CaseDetailScreen(caseFile: item)`.

### 3.4. Tela genérica de caso – `CaseDetailScreen`

Arquivo: **`lib/screens/case_detail_screen.dart`**

* Recebe um `CaseFile` completo
* Usa `CustomAppBar` com o número do caso
* Fundo em `Stack`:

  * Papel pautado (`lined_paper.svg`)
  * Mancha de tinta (`stain_1.svg`)
* Conteúdo rolável:

  * Cabeçalho com:

    * `caseNumber`
    * `status` (realçado em vermelho)
  * Se existir `photo`, exibe uma **foto polaroid** com sombra e fita
  * Campos de texto:

    * TYPE, FILED BY, DATE, LOCATION, AFFILIATION
  * Descrição principal (`description`)
  * Seções de lista:

    * `EVIDENCE`, `TESTIMONY`, `NOTES` (evidências, testemunhos, notas da Jessica)

### 3.5. Telas específicas (personagens, NPCs, níveis, mapas, devs, Easter Eggs)

Os arquivos em `lib/screens` são agrupados por tipo:

* **Personagens principais**

  * `jessica_file_screen.dart`
  * `senhor_e_file_screen.dart`
* **NPCs**

  * `capangas_file_screen.dart`
  * `cientistas_file_screen.dart`
  * `civis_file_screen.dart`
  * `contrabandistas_file_screen.dart`
  * `funcionarios_snout_file_screen.dart`
  * `garconete_informal_file_screen.dart`
  * `jovem_ansioso_file_screen.dart`
  * `mulher_silenciosa_file_screen.dart`
  * `homem_misterioso_file_screen.dart`
  * `homem_solitario_file_screen.dart`
* **Locais e Níveis**

  * `nivel1_file_screen.dart` ... `nivel5_file_screen.dart`
* **História e mapas**

  * `historia_file_screen.dart`
  * `mapas_file_screen.dart` (usa `MapaData`)
* **Easter Eggs**

  * `relogio_quebrado_file_screen.dart`
  * `mensagens_ocultas_file_screen.dart`
  * `simbolo_recursivo_file_screen.dart`
* **Créditos e música**

  * `desenvolvedores_file_screen.dart`
  * `music_player_screen.dart`
* **Base e utilitárias**

  * `base_npc_screen.dart` (template para telas de NPC)
  * `single_file_screen.dart` (layout genérico de arquivo – hoje não está plugado na navegação)
  * `nivel1_screen.dart` ... `nivel5_screen.dart` (protótipos de layout de nível – também não plugados)

Todas essas telas seguem um padrão:

* Fundo escuro (`Color(0xFF100C08)`)
* `CaseHeader` no topo
* Botão “VOLTAR”
* Barra de categoria (ex.: “NPCs”, “NÍVEIS”, “EASTER EGGS”)
* Container central com:

  * Papéis, post-its, polaroides, carimbos
  * Blocos de texto com títulos, listas e destaques

### 3.6. Music Player – `MusicPlayerScreen`

Arquivo: **`lib/screens/music_player_screen.dart`**

* `StatefulWidget` que simula um **reprodutor de cassetes**:

  * Lista `_allTracks` com metadados: `trackNumber`, `title`, `mood`, `caseNumber`
  * Estado:

    * `_currentTrack`, `_isPlaying`, `_currentTime`, `_totalTime`
    * `Timer` para avançar o tempo quando está “tocando”
* Funcionalidades:

  * Play/Pause com Timer
  * Voltar/avançar 10 segundos
  * Barra de progresso calculada a partir de `_currentTime / _totalTime`
  * Lista filtrada por busca (`_searchQuery`)
  * Integração com favoritos (cada faixa pode ser favoritada)

### 3.7. Favoritos – fluxo geral

* O ícone de estrela aparece:

  * Nos cards de caso (`DetailedCaseFileCard`)
  * Em cabeçalhos específicos (`CaseFileHeader`)
  * Na lista de músicas (`MusicPlayerScreen`)
* Quando o usuário toca na estrela:

  * Chamada `FavoritesService().toggleFavorite(caseNumber)`
  * O `ValueNotifier<Set<String>>` é atualizado
  * Widgets que usam `ValueListenableBuilder` são reconstruídos automaticamente

---

## 4. Explicação técnica dos códigos (por camada)

### 4.1. Modelos de dados – `lib/models/`

#### `case_file.dart`

Classe **`CaseFile`** – representa um **arquivo investigativo** completo, com muitos campos opcionais.

* Campos **obrigatórios**:

  ```dart
  final String caseNumber; // ex: "SC-CHAR-001"
  final String subject;    // ex: "Jessica Campos"
  ```
* Campos **genéricos do caso**:

  * `type`, `dob`, `species`, `status`, `location`, `affiliation`, `description`
  * `filedBy`, `date`
  * Listas: `evidence`, `testimony`, `attachments`
* Campos de **personagem**:

  * `photo`, `profession`, `personality`, `background`
  * `jessicaNotes`, `connections`
* Campos de **história**:

  * `timeline`, `diaryEntries`, `documents`, `theories`, `clues`
* Campos de **local / nível**:

  * `locationPhoto`, `sketch`, `atmosphere`
  * `findings`, `relatedItems`, `relatedEvents`, `relatedCharacters`, `fieldNotes`
* Campos de **NPC**:

  * `portrait`, `role`, `quotes`, `foundAt`, `credibility`, `behavior`
* Campos de **Easter Egg**:

  * `secretImage`, `secretName`, `context`, `meaning`, `annotations`
* Campos de **mapa**:

  * `mapImage`, `mapEnvironment`, `mapPointsOfInterest`, `mapRelevance`, `exploredLocations`, `routes`
* Campos de **música**:

  * `trackName`, `composition`, `heardIn`
* Campos de **desenvolvedor**:

  * `devRole`, `devArea`, `devSpecialties`, `devContribution`

Características técnicas importantes:

* Todos os campos são `final` → **imutáveis** depois de construídos.
* Muitos campos são `String?` ou `List<String>?` → **null safety** (`?` permite ausência do valor).
* Construtor com **parâmetros nomeados e opcionais**:

  ```dart
  CaseFile({
    required this.caseNumber,
    required this.subject,
    this.type,
    this.dob,
    ...
  });
  ```

  Isso facilita a criação de instâncias enormes mas legíveis em `mock_data.dart`.

#### `category.dart`

Classe **`Category`** – representa uma **pasta de casos**.

* Campos:

  ```dart
  final String id;                // usado na lógica (ex: "personagens", "mapas")
  final String title;             // título exibido na UI
  final IconData icon;            // ícone da categoria
  final Color color;              // cor principal da pasta
  final List<CaseFile> cases;     // casos pertencentes à categoria
  ```

* Também é totalmente imutável (`final` + `required`).

### 4.2. Dados mock – `lib/data/mock_data.dart`

* Função principal:

  ```dart
  List<Category> getMockCategories() { ... }
  ```
* Monta uma árvore de dados:

  * `List<Category>` → cada Category com sua lista de `CaseFile`
* Serve como **substituto de um backend/API real**, com muita documentação explicando:

  * Por que usar função em vez de `const`
  * Como os dados poderiam ser migrados para JSON ou banco de dados

### 4.3. Serviços – `lib/services/`

#### `favorites_service.dart`

Implementa o serviço global de favoritos usando **Singleton + ValueNotifier**.

* Singleton:

  ```dart
  class FavoritesService {
    static final FavoritesService _instance = FavoritesService._internal();
    factory FavoritesService() => _instance;
    FavoritesService._internal();
    ...
  }
  ```

* Estado reativo:

  ```dart
  final ValueNotifier<Set<String>> favoriteIds = ValueNotifier({});
  ```

* Método para alternar favorito:

  ```dart
  void toggleFavorite(String caseNumber) {
    final current = Set<String>.from(favoriteIds.value);
    if (current.contains(caseNumber)) {
      current.remove(caseNumber);
    } else {
      current.add(caseNumber);
    }
    favoriteIds.value = current; // dispara notificação
  }
  ```

* Consulta:

  ```dart
  bool isFavorite(String caseNumber) =>
      favoriteIds.value.contains(caseNumber);
  ```

### 4.4. Tema e fontes – `lib/theme/`

#### `app_theme.dart`

* Classe `AppTheme` com constantes de cor e getter `ThemeData get theme`.
* Paleta base:

  * `backgroundDark`, `surfaceDark`, `textLight`, `textDim`, `accentGold`
* Configurações principais:

  * `brightness: Brightness.dark`
  * `scaffoldBackgroundColor: backgroundDark`
  * `primaryColor: backgroundDark`
  * `fontFamily: 'Courier Prime'`
  * `appBarTheme` customizado
  * `textTheme` com estilos para `displayLarge`, `displayMedium`, `headline`, `body`, etc.

#### `app_fonts.dart`

* Classe utilitária `AppFonts` que encapsula `GoogleFonts`:

  * `courier(...)` – textos técnicos (labels, códigos)
  * `sourceCodePro(...)` – blocos de texto monoespaçados
  * `specialElite(...)` – títulos estilizados com cara de máquina de escrever
  * `kalam(...)` – manuscrito (post-its, bilhetes)
* Cada método retorna um `TextStyle` configurável via parâmetros nomeados.

### 4.5. Componentes e widgets reutilizáveis

#### `lib/components/`

* **`app_header.dart`** – cabeçalho mais simples (logo + subtítulo + voltar). Hoje pouco usado, mas mantido como componente genérico.
* **`case_file_header.dart`** – cabeçalho usado em telas de arquivo individual:

  * Possui estado (`StatefulWidget`)
  * Escuta `FavoritesService().favoriteIds` para manter a estrela de favorito sempre atualizada
  * Exibe:

    * Botão voltar (`Navigator.pop`)
    * Título do caso no centro
    * Contador de arquivos
    * Ícone de estrela (favoritar/desfavoritar)

#### `lib/widgets/`

Principais widgets:

* **`CaseHeader`**

  * Cabeçalho principal usado em praticamente todas as telas
  * Mostra logo “SNOUT'S CASE”, subtítulo e (opcionalmente) contador de arquivos
  * Suporte a botão “VOLTAR” com `showBack` + `onBack`
  * Fundo com gradiente escuro e borda dourada

* **`FolderCard`**

  * Card de pasta usado na tela inicial
  * Usa `Stack` + `Positioned` para desenhar:

    * Aba da pasta
    * Corpo com gradiente, sombra, textura e ícone
  * Envolvido em `GestureDetector` para capturar `onTap`

* **`DetailedCaseFileCard`**

  * Card de caso usado em `CategoryScreen`
  * Exibe:

    * Ícone de documento
    * Caixa “CASO N°” com número formatado (usa `_formatCaseNumber`)
    * Label “SUJEITO:” + nome do sujeito
    * Estrela de favorito (com callback separado)
  * Usa `GestureDetector` para:

    * `onTap` (abrir detalhes)
    * Tap na estrela (toggle favorito)

* **`CaseCard`**

  * Card de caso com visual de pasta manila
  * Usa texturas SVG (`paper_container_grad.svg`)
  * Hoje não está conectado à navegação, mas é um exemplo de outro layout possível.

* **`CustomAppBar`**

  * Implementa `PreferredSizeWidget` para ser usado como `appBar` customizada
  * Insere textura e “fita” com o título no topo das telas genéricas (`CaseDetailScreen`)

* **Widgets específicos de NPC/Easter Egg**

  * `NpcFileHeader` – cabeçalho de arquivo de NPC (número, data, post-it, carimbo)
  * `NpcFileSection` – bloco de texto estruturado para NPCs
  * `NpcPolaroidPhoto` – componente de foto polaroid com borda, sombra e fita (tape)
  * `EasterEggFileHeader` – cabeçalho roxo para easter eggs
  * `EasterEggFileSection` – bloco de texto com título e conteúdo para easter eggs

---

## 5. Design de interface e identidade visual

### 5.1. Conceito visual

* Estética **noir investigativa**:

  * Fundos escuros (`#100C08`, `#1A1614`)
  * Papéis envelhecidos em tons de bege (`#F3E9D2`, `#FBF9F4`)
  * Dourado e marrom para bordas e destaques (`accentGold`, `#8B7355`)
* Elementos físicos simulados:

  * **Pastas**, abas, clipes, manchas de café, carimbos “CLASSIFIED”
  * **Post-its** e notas manuscritas
  * **Polaroides** de personagens e NPCs
* Tema sonoro:

  * Tela de músicas simula um **player de fita cassete**, com indicadores analógicos de tempo.

### 5.2. Tipografia

* **Courier Prime** (monospace)

  * Labels técnicos (“CASO N°”, “SUJEITO:”, datas, códigos)
  * Corpo de texto em seções investigativas
* **Special Elite**

  * Títulos de pastas, nomes importantes
  * Logotipo “SNOUT'S CASE”
* **Kalam**

  * Post-its, bilhetes e anotações pessoais
* Todos implementados via `google_fonts` em `AppFonts`.

### 5.3. Layout e composição

* Uso intenso de `Stack` + `Positioned`:

  * Sobreposição de texturas, sombras, papéis, fitas, adesivos
* Containers com:

  * `BoxDecoration` (gradientes, bordas, cantos arredondados)
  * `boxShadow` para criar profundidade
* Grid responsivo:

  * `GridView.builder` com `SliverGridDelegateWithFixedCrossAxisCount`
  * Ajuste de `crossAxisCount`, `mainAxisExtent` e espaçamentos conforme largura

---

## 6. Conceitos de Flutter e programação utilizados

### 6.1. Conceitos de programação (Dart)

* **Null Safety**

  * Uso de `String?`, `List<String>?`, etc.
  * Campos opcionais em `CaseFile` e outras classes
* **Imutabilidade**

  * `final` em todos os campos de modelos (`CaseFile`, `Category`, `MapaData`, etc.)
  * Reduz erros de estado inesperado
* **Construtores nomeados com parâmetros opcionais**

  * Exemplo em `CaseFile(...)` com muitos campos opcionais
  * Facilita leitura quando há muitos parâmetros
* **Coleções e genéricos**

  * `List<CaseFile>`, `List<String>`, `Set<String>`, `Map<String, String>`
* **Singleton com `factory` e construtor privado**

  * `FavoritesService` usa:

    * `static final _instance`
    * `factory FavoritesService() => _instance;`
    * `FavoritesService._internal();`
* **Funções anônimas e callbacks**

  * `onTap: () { ... }` em `GestureDetector`
  * `builder: (context, index) { ... }` em `GridView.builder`
* **Expressões e operadores úteis**

  * `?.` e `??` para tratar valores nulos
  * Operador ternário `cond ? a : b`
  * Interpolação de strings `"${category.cases.length} arquivos"`

### 6.2. Conceitos de Flutter (widgets e UI)

* **MaterialApp / Scaffold**

  * Estrutura base de cada tela:

    * `Scaffold(backgroundColor: ...)`
    * `appBar` customizada em algumas telas
    * `body` com `Stack`, `Column`, `SingleChildScrollView`

* **StatelessWidget vs StatefulWidget**

  * `StatelessWidget`:

    * `SnoutsCaseApp`, `HomeScreen`, maioria das telas de NPC e Nível
    * Conteúdo estático / dependente apenas de parâmetros
  * `StatefulWidget`:

    * `CategoryScreen` (busca + filtro de favoritos)
    * `MusicPlayerScreen` (estado de reprodução e Timer)
    * `JessicaFileScreen` (mais interações e imagens)
    * `CaseFileHeader` (escuta mudanças no serviço de favoritos)

* **Layout e responsividade**

  * `MediaQuery.of(context).size` para:

    * Calcular `crossAxisCount` do grid
    * Ajustar paddings e larguras máximas
  * Widgets de layout:

    * `Column`, `Row`, `Expanded`, `Padding`, `SizedBox`
    * `Align`, `Center`, `SafeArea`
    * `Stack` + `Positioned` para layout sobreposto

* **Listas e grids**

  * `GridView.builder` em `HomeScreen` e `CategoryScreen`
  * `ListView.builder`/`ListView.separated` em listas de músicas, mapas e desenvolvedores
  * Uso de `itemBuilder` para construção lazy dos itens

* **Navegação**

  * `Navigator.push`, `Navigator.pop`, `Navigator.pushReplacement`
  * `MaterialPageRoute(builder: (context) => ...)`
  * Navegação condicional baseada em `caseNumber` ou `category.id`

* **Gestos e interatividade**

  * `GestureDetector` para cliques em:

    * Pastas (`FolderCard`)
    * Cards de caso (`DetailedCaseFileCard`)
    * Botões de voltar
    * Estrelas de favoritos

* **State Management simples**

  * `setState` em `StatefulWidget` (Category, Music Player, etc.)
  * `ValueNotifier + ValueListenableBuilder` para **estado global de favoritos**

    * Ponto intermediário entre “passar estado por parâmetros” e usar pacotes mais pesados (Provider, Riverpod, etc.)

* **Trabalho com assets e SVG**

  * `SvgPicture.asset('assets/images/...')` do pacote `flutter_svg`
  * `Image.asset` / `Image.network` para fotos
  * Uso de `errorBuilder` em `Image.network` para fallback quando a imagem falha

### 6.3. Pacotes externos

* **flutter_svg**

  * Renderização de texturas, fundos, sombras e outros elementos vetoriais
  * Permite escalonamento sem perda de qualidade
* **google_fonts**

  * Simplifica o uso de fontes personalizadas
  * Integração em `AppFonts` para padronizar tipografia em todo o app
---
## 7. Descrição detalhada das telas

### 7.1. Tela inicial – HomeScreen (`home_screen.dart`)

- **O que o usuário vê**
  - Fundo escuro texturizado com aspecto de mesa de investigação.
  - Cabeçalho (`CaseHeader`) com o logo “SNOUT’S CASE” e subtítulo da wiki.
  - Um **grid de pastas** (Personagens, NPCs, Níveis, História, Mapas, Músicas, Desenvolvedores, etc.).
  - Rodapé com texto “Snout's Wiki © 2024”.

- **Organização visual**
  - Cada pasta é um `FolderCard` com ícone, título e cor específica.
  - O grid se adapta: em celulares aparecem menos colunas; em telas largas, até 4 colunas.
  - Toque em uma pasta → abre a **CategoryScreen** da categoria (ou a tela de História, no caso da pasta “História”).

---

### 7.2. Tela de categoria – CategoryScreen (`category_screen.dart`)

- **O que o usuário vê**
  - Cabeçalho com logo (`CaseHeader`) e botão de voltar.
  - Barra superior da categoria com ícone e título (ex.: PERSONAGENS, NPCs, NÍVEIS).
  - Filtros:
    - Campo de **busca por texto** (nome do sujeito ou código do caso).
    - Botão “Somente favoritos”.
  - **Lista/grid de arquivos** da categoria, em forma de cartões (`DetailedCaseFileCard`).

- **Comportamento**
  - Digitar no campo de busca filtra os casos em tempo real.
  - Ativar “somente favoritos” mostra apenas casos marcados com estrela.
  - Tocar em um card:
    - Para casos especiais (Jessica, Senhor E, níveis, NPCs específicos, Easter Eggs) abre uma **tela temática** dedicada.
    - Para os demais, abre a tela genérica `CaseDetailScreen`.

---

### 7.3. Tela genérica de detalhes – CaseDetailScreen (`case_detail_screen.dart`)

- **O que o usuário vê**
  - AppBar personalizada (`CustomAppBar`) com o número do caso.
  - Fundo de papel pautado com manchas e sombra (arquivos SVG).
  - Corpo em formato de **dossiê**:
    - Cabeçalho com número do caso, tipo, data, status, local, etc.
    - Se houver foto, aparece uma polaroid fixada com fita.
    - Blocos de texto “EVIDENCE”, “TESTIMONY”, “NOTES” com listas de itens.
  - Tudo rola verticalmente em um único arquivo.

---

### 7.4. Telas de personagens principais  
`JessicaFileScreen` (`jessica_file_screen.dart`) e `SenhorEFileScreen` (`senhor_e_file_screen.dart`)

- **O que o usuário vê (Jessica)**
  - Cabeçalho de arquivo (`CaseFileHeader`) com número, título e estrela de favorito.
  - Fundo escuro e cartão grande de papel bege com borda.
  - Foto polaroid da Jessica com clipe e fita.
  - Seções:
    - Dados de ficha (nome completo, idade, profissão, afilição, status do caso).
    - Personalidade, histórico e motivação.
    - Habilidades investigativas (ex.: observação, dedução, empatia).
    - NPCs e locais associados.
    - Aparições principais na história.
    - Quadros com evidências ilustradas (fotos vindas de URLs).

- **O que o usuário vê (Senhor E)**
  - Cabeçalho com número do caso ligado ao informante.
  - Paleta própria (papel mais frio, borda escura).
  - Seções:
    - Identidade (parcial e deliberadamente incompleta).
    - Perfil psicológico: comportamento, padrões de comunicação.
    - Registros de contatos com Jessica (gravações, mensagens).
    - Aparições documentadas, teorias e notas suspeitas.
    - Bloco final com marca visual forte indicando sigilo/mistério.

---

### 7.5. Telas de NPCs  
`capangas_file_screen.dart`, `cientistas_file_screen.dart`, `civis_file_screen.dart`,  
`contrabandistas_file_screen.dart`, `funcionarios_snout_file_screen.dart`,  
`garconete_informal_file_screen.dart`, `jovem_ansioso_file_screen.dart`,  
`mulher_silenciosa_file_screen.dart`, `homem_misterioso_file_screen.dart`,  
`homem_solitario_file_screen.dart`

- **O que o usuário vê**
  - Fundo escuro comum (`npcBackground`).
  - `CaseHeader` no topo com o logo.
  - Botão de **voltar**.
  - Faixa de categoria “NPCs”.
  - Cartão central de papel com:
    - `NpcFileHeader`: título do arquivo, número, data e uma foto polaroid do NPC.
    - Uma ou mais `NpcFileSection` com:
      - Perfil (nome, ocupação, local onde foi visto).
      - Comportamento e falas marcantes.
      - Relações com outros personagens.
      - Pistas narrativas ligadas a cada NPC.

- **Diferenças por NPC**
  - O conteúdo das seções muda para cada tipo de NPC (capangas, cientistas, civis, etc.), mantendo o mesmo layout de dossiê para coerência visual.

---

### 7.6. Telas de níveis – Níveis do jogo  
`nivel1_file_screen.dart` até `nivel5_file_screen.dart`

- **O que o usuário vê**
  - Fundo escuro comum para todos os níveis.
  - `CaseHeader` e faixa com rótulo “NÍVEL 1”, “NÍVEL 2”, etc.
  - Cartão central de papel com:
    - Resumo do nível: contexto, objetivo geral, atmosfera.
    - Lista de NPCs presentes no nível.
    - Pistas ambientais e itens interativos.
    - Perigos e desafios específicos.
    - Notas da Jessica sobre o lugar.

- **Variações**
  - Cada nível (1 a 5) tem textos personalizados, reforçando progressão:
    - Nível 1: introdução à cidade e ao caso.
    - Nível 2–4: aumento da tensão e da presença de contrabandistas/experimentos.
    - Nível 5: confrontos finais e revelações.

---

### 7.7. Telas de nível protótipo  
`nivel1_screen.dart` até `nivel5_screen.dart`

- **O que o usuário vê**
  - Versão mais simples de “documento de nível”, usada como **protótipo de layout**.
  - `CaseFileHeader` no topo com número do arquivo e botão de voltar.
  - Papel central com descrição do nível, pontos principais e estrutura de texto mais enxuta.
- **Uso**
  - Servem como base de estudo e comparação com as telas finais (`*_file_screen.dart`).

---

### 7.8. Tela de História – HistoriaFileScreen (`historia_file_screen.dart`)

- **O que o usuário vê**
  - Fundo escuro, `CaseHeader` no topo.
  - Botão de voltar.
  - Faixa de categoria “HISTÓRIA”.
  - Dentro do container principal:
    - Visão geral do caso Snout’s Case.
    - Linha do tempo com eventos marcantes.
    - Documentos importantes (relatórios, depoimentos, dossiês).
    - Teorias da investigação e perguntas em aberto.
    - Seção final destacando onde o jogo começa dentro dessa cronologia.

---

### 7.9. Tela de Mapas – MapasFileScreen (`mapas_file_screen.dart`)

- **O que o usuário vê**
  - Layout semelhante ao de História, mas com foco em mapas.
  - Lista vertical de **cartões de mapa**, cada um com:
    - Número do mapa, título e breve descrição.
    - Campo “Ambiente” (clima, iluminação, tipo de local).
    - NPCs mais comuns naquele mapa.
    - Pontos de interesse (vitirines, becos, bares, locais-chave).
    - Relevância narrativa de cada cenário.

---

### 7.10. Tela de Trilha Sonora – MusicPlayerScreen (`music_player_screen.dart`)

- **O que o usuário vê**
  - Parte superior com player em forma de **fita cassete**:
    - Reels girando, visor de tempo, botões de Play/Pause, voltar, avançar.
  - Barra de progresso indicando a posição na faixa.
  - Campo de busca por música.
  - Grade de “fitas” (cartões de cassete) para cada faixa da trilha:
    - Número do caso, título, humor da faixa, onde ela toca no jogo.
    - Ícone de estrela para favoritar.

---

### 7.11. Tela de Desenvolvedores – DesenvolvedoresFileScreen (`desenvolvedores_file_screen.dart`)

- **O que o usuário vê**
  - Fundo claro simulando mural de quadro/aviso.
  - `CaseHeader` e faixa com “DESENVOLVEDORES”.
  - Para cada membro da equipe:
    - Cartão com nome, foto, cargo e área.
    - Lista de especialidades.
    - Texto sobre contribuições no projeto Snout’s Case.
  - Alguns cartões usam aparência de post-it roxo, outros de papel fixado com fita.

---

### 7.12. Telas de Easter Eggs  
`relogio_quebrado_file_screen.dart`, `mensagens_ocultas_file_screen.dart`, `simbolo_recursivo_file_screen.dart`

- **O que o usuário vê**
  - Layout próximo ao das telas de NPCs, com paleta roxa/vermelha “secreta”.
  - Cabeçalho com o código do Easter Egg e uma imagem (relógio quebrado, símbolo, anotações).
  - Seções explicando:
    - Onde o jogador encontra aquele Easter Egg.
    - Relação com a história principal e teorias.
    - Pistas visuais (horário apontado pelo relógio, padrões do símbolo).
    - Notas de Jessica e interpretações possíveis.

---

### 7.13. Tela genérica de arquivo – SingleFileScreen (`single_file_screen.dart`)

- **O que o usuário vê**
  - AppBar com nome da categoria.
  - Documento único com:
    - Cabeçalho com número do arquivo e data.
    - Nota em post-it colada no canto.
    - Carimbo com texto e cor configuráveis.
    - Conteúdo central (texto) pensado como modelo de futuros arquivos.
  - Em categorias específicas (como desenvolvedores) pode exibir uma seção extra de agradecimentos.

---

## 8. Explicação dos códigos de cada tela

### 8.1. `home_screen.dart`

- **Tipo de widget**
  - `HomeScreen` é um `StatelessWidget`, porque apenas lê dados estáticos de `getMockCategories()` e não mantém estado próprio.

- **Principais elementos de código**
  - Obtém categorias de `mock_data.dart` e calcula o número total de arquivos.
  - Usa `MediaQuery` para pegar `width` da tela e definir:
    - `crossAxisCount` (número de colunas do `GridView`).
    - Altura de cada item e espaçamento vertical.
  - Corpo da tela:
    - `Stack` com:
      - `Container` de fundo.
      - `SvgPicture.asset` para textura escura.
      - `SafeArea` com `Column`:
        - `CaseHeader(totalFiles: totalFiles)`.
        - `Expanded` com `GridView.builder` e `FolderCard` para cada categoria.
        - Rodapé com texto simples.
  - Navegação:
    - Ao tocar em uma pasta:
      - Se a categoria for História, faz `Navigator.push` para `HistoriaFileScreen`.
      - Caso contrário, `Navigator.push` para `CategoryScreen(category: categoriaSelecionada)`.

---

### 8.2. `category_screen.dart`

- **Tipo de widget**
  - `CategoryScreen` é `StatefulWidget` porque:
    - Mantém o estado da **busca** (`searchQuery`).
    - Mantém o estado do **filtro de favoritos** (`showFavorites`).

- **Estados e controladores**
  - `bool showFavorites = false;`
  - `String searchQuery = '';`
  - `TextEditingController searchController` para o campo de texto.

- **Integração com favoritos**
  - Usa `ValueListenableBuilder<Set<String>>` escutando `FavoritesService().favoriteIds`.
  - Filtra a lista de casos:
    - Pelo texto digitado (`caseNumber` ou `subject`).
    - Pelo estado `showFavorites` (se verdadeiro, só mantém IDs presentes no `Set` do serviço).

- **Tratamento de categorias especiais**
  - No início do `build`, se `category.id == 'musicas'`:
    - Usa `WidgetsBinding.instance.addPostFrameCallback` para navegar para `MusicPlayerScreen` depois do primeiro frame.
    - Retorna um `Scaffold` vazio com `CircularProgressIndicator`.
  - Se `category.id == 'mapas'`:
    - Mesmo padrão, mas indo para `MapasFileScreen`.

- **Navegação por código de caso**
  - Dentro do `onTap` do `DetailedCaseFileCard`:
    - `if (item.caseNumber == 'SC-CHAR-001')` → `JessicaFileScreen`.
    - `else if (item.caseNumber == 'SC-CHAR-002')` → `SenhorEFileScreen`.
    - `else if (item.caseNumber == 'SC-LOC-001')` → `Nivel1FileScreen`, etc.
    - Vários `else if` ligam códigos `SC-NPC-00X` às telas de NPC.
    - Se o código não tem tela específica, faz `Navigator.push` para `CaseDetailScreen(caseFile: item)`.

---

### 8.3. `case_detail_screen.dart`

- **Tipo de widget**
  - `CaseDetailScreen` é `StatelessWidget` que recebe um `CaseFile` via construtor.

- **Layout no código**
  - `Scaffold` com `CustomAppBar(title: caseFile.caseNumber)`.
  - `body` é um `Stack`:
    - SVG de papel pautado (`lined_paper.svg`) ocupando o fundo com `Positioned.fill`.
    - SVG de mancha (`stain_1.svg`) com `Opacity` no canto.
    - `SingleChildScrollView` com `Center` → `ConstrainedBox` → `Container` (papel principal).
  - Métodos auxiliares:
    - `_buildField(label, value)`:
      - Retorna um `Row` com label em negrito e valor; se `value == null`, retorna `SizedBox.shrink()`.
    - `_buildListSection(title, items)`:
      - Renderiza título da seção e uma lista de `Text` com marcadores.
  - Decide quais campos exibir com base em atributos do `CaseFile` (pessoa, local, NPC, mapa, etc.).

---

### 8.4. `jessica_file_screen.dart`

- **Tipo de widget**
  - `JessicaFileScreen` é `StatefulWidget` para permitir futura evolução e, no presente, gerencia URLs de evidências e layout responsivo.

- **Constantes e paleta**
  - Define várias `const Color` no topo (fundo, papel principal, papel de cabeçalho, cor do carimbo, etc.).
  - Comentários explicam porque usar `const` (otimização em compile-time).

- **Estado e build**
  - Tem campos `final String _evidence1/2/3` com URLs de imagens.
  - No `build`, usa:
    - `MediaQuery` para medir largura da tela.
    - `SafeArea` + `Column`:
      - `CaseFileHeader` com número do caso e botão voltar.
      - Texto contextual.
      - `Expanded` com `SingleChildScrollView` e um grande `Container` com gradiente.

- **Funções auxiliares**
  - Série de métodos `Widget _build...`:
    - `_buildTabbedCard(...)` → cartões com aba colorida (design de arquivo).
    - `_buildProfileHeaderCard()` → cartão inicial com nome, profissão, status.
    - `_buildPhotoSection()` → foto polaroid com fita.
    - `_buildBulletList`, `_buildNumberedList` → listas com bullet/numeração.
    - `_buildConnectionBox`, `_buildNPCDetailCard` → caixas para conexões e NPCs ligados à Jessica.
    - `_buildPhotoCard` → pequenas polaroids com rotação.
    - `_buildPostIt` → simula post-it colado.
    - `_buildChapterCard` → cartões para capítulos da história.
  - A lógica de layout é toda declarativa: cada seção é um `Container` com `BoxDecoration`, `padding` e `Text` estilizados.

---

### 8.5. `senhor_e_file_screen.dart`

- **Estrutura semelhante à da Jessica**
  - Define constantes de cores específicas para o Senhor E.
  - `SenhorEFileScreen` também é `StatefulWidget`.
  - Usa `CaseFileHeader` e um grande `Container` com layout de dossiê.

- **Funções auxiliares**
  - Métodos `_buildTabbedCard`, `_buildProfileHeaderCard`, `_buildPhotoSection` reutilizam a ideia de cartão com aba, polaroid e seções de texto.
  - Métodos específicos:
    - `_buildCommunicationsContent()` – lista contatos, mensagens codificadas.
    - `_buildTheoriesSection()` – renderiza teorias sobre identidade e intenções.
    - `_buildAppearancesContent()` – elenco de aparições em momentos da história.
    - `_buildNotesCard()` – bloco de notas investigativas.
    - `_buildEndMarker()` – marca visual de “fim de arquivo”.

---

### 8.6. Telas de NPCs (`*_file_screen.dart` de NPC)

- **Código em comum**
  - Cada arquivo importa:
    - `app_fonts.dart` (tipografia manuscrita e de máquina de escrever).
    - `npc_file_header.dart` e `npc_file_section.dart` (componentes de layout).
    - `case_header.dart` (logo da aplicação).
  - Declarado `const npcBackground = Color(0xFF100C08);` e todos usam esse fundo.

- **Estrutura do build**
  - `Scaffold(backgroundColor: npcBackground)`.
  - `SafeArea` → `Column`:
    - `CaseHeader()` no topo.
    - `_buildBackButton(context)` – `Row` com ícone de seta + texto “VOLTAR”.
    - `_buildCategoryHeader()` – faixa com texto “NPCs” e barra colorida.
    - `Expanded` com `SingleChildScrollView`:
      - `Container` com `BoxDecoration` (cor de papel, borda marrom, sombra).
      - Dentro, `Column` com:
        - `NpcFileHeader(...)` – recebe dados como número, data, título da ficha e caminho da foto.
        - Várias `NpcFileSection(title: ..., text: ...)` e às vezes listas/bullets adicionais.

---

### 8.7. Telas de níveis – `nivel1_file_screen.dart` a `nivel5_file_screen.dart`

- **Código em comum**
  - Importam `app_fonts.dart` e `case_header.dart`.
  - Definem constantes de cor (fundo, papel, tinta, vermelho de alerta, azul de detalhes, amarelo de post-it, borda).

- **Estrutura**
  - `Scaffold(backgroundColor: levelBackground)`.
  - `SafeArea` → `Column`:
    - `CaseHeader()`.
    - Botão voltar customizado.
    - Faixa de categoria (“NÍVEIS” ou nome do nível).
    - `Expanded` com `SingleChildScrollView` e `Container` principal do nível.
  - Dentro do `Container`:
    - `Text` grandes para título do nível.
    - `RichText` e `List<Widget>` para descrições, objetivos, listas de pistas.
    - Caixas destacadas com borda vermelha/azul para alertas e pistas importantes.

---

### 8.8. `historia_file_screen.dart`

- **Organização do código**
  - Define constantes de cor (fundo, papel, vermelho documental, ouro, bordas).
  - Usa `CaseHeader` e `AppFonts` para estilização.

- **Métodos principais**
  - `_buildBackButton(context)` – botão voltar com `GestureDetector` ou `InkWell`.
  - `_buildCategoryHeader()` – faixa “HISTÓRIA” com borda inferior colorida.
  - `_buildDetailContainer()` – `Stack` que desenha:
    - Camada de fundo levemente amarelada.
    - Papel principal com borda.
    - Conteúdo de texto em colunas.
  - `_buildSection(title, paragraphs)` – gera blocos de texto com título em destaque.
  - `_buildFinalSection()` – bloco especial de fechamento com estilo mais forte.

---

### 8.9. `mapas_file_screen.dart`

- **Código**
  - Declara `MapasFileScreen` como `StatelessWidget`.
  - Define constantes de cor para fundo, verde de mapa, marrom da borda e dourado.

- **Construção da tela**
  - `Scaffold(backgroundColor: mapasBackground)`.
  - `SafeArea` → `Column`:
    - `CaseHeader()`.
    - `_buildBackButton(context)`.
    - `_buildCategoryHeader()` com texto “MAPAS”.
    - `Expanded` com `ListView.builder` ou `Column` que percorre uma lista de `MapaData` (classe definida no próprio arquivo).
  - `MapaData` contém campos como `numero`, `titulo`, `descricao`, `ambiente`, `npcs`, `pontosInteresse`, `relevancia`.
  - `_buildField(label, value)` desenha linha “LABEL: valor” para cada campo.

---

### 8.10. `music_player_screen.dart`

- **Estado do player**
  - `List<Map<String, dynamic>> _allTracks` com os metadados de cada faixa.
  - `_currentTrack` (mapa da faixa atual) ou `null`.
  - `_isPlaying` (bool), `_currentTime` (int) em segundos, `_totalTime` fixo (204).
  - `Timer? _timer` para simular avanço do tempo.
  - Controle de busca: `_searchQuery` + `TextEditingController`.

- **Lógica de reprodução**
  - `void _play()`:
    - Marca `_isPlaying = true`.
    - Cria `Timer.periodic` de 1 segundo que incrementa `_currentTime`.
    - Quando `_currentTime` atinge `_totalTime`, para o timer.
  - `void _pause()`:
    - Cancela o `Timer` se existir e marca `_isPlaying = false`.
  - Métodos para pular 10s para frente/para trás, sempre respeitando 0 e `_totalTime`.

- **UI no código**
  - `_buildCassettePlayer(progress)` desenha o player grande com gradiente, reels animados (`TweenAnimationBuilder`), visor de tempo e botões.
  - `_buildCassetteGrid()` monta um `GridView.builder` com cartões de fitas.
  - `_buildCassetteCard(track, isCurrentTrack)`:
    - Usa `ValueListenableBuilder` para mostrar estrela preenchida se a faixa for favorita.
    - Ao tocar no cartão, atualiza `_currentTrack` e reseta o tempo de reprodução.

---

### 8.11. `desenvolvedores_file_screen.dart`

- **Dados estruturados**
  - Classe interna simples `DevData` com campos:
    - `numero`, `nome`, `cargo`, `area`, `descricao`, `especialidades`, `contribuicoes`, `foto`.
  - Lista fixa de `DevData` no próprio arquivo.

- **Layout no código**
  - `Scaffold(backgroundColor: devBackgroundDark)` com `CaseHeader` no topo.
  - `SafeArea` → `Column` com:
    - Botão voltar (`_buildBackButton`).
    - Faixa “DESENVOLVEDORES”.
    - `Expanded` com `SingleChildScrollView` e `Column` de cartões.
  - Cada cartão de desenvolvedor:
    - Usa `Container` com `BoxDecoration` (cor de papel, borda, sombra).
    - Dentro, `Row` com foto à esquerda e textos à direita.
    - Usa `AppFonts` para diferenciar título, subtítulo e corpo.

---

### 8.12. Telas de Easter Egg (`relogio_quebrado_file_screen.dart`, `mensagens_ocultas_file_screen.dart`, `simbolo_recursivo_file_screen.dart`)

- **Padrão de código**
  - Cada arquivo é um `StatelessWidget` com:
    - Constantes de cor específicas (muito comentadas, explicando ideia de “dossiê secreto”).
    - `CaseHeader`, botão de voltar, faixa de categoria “EASTER EGG”.
    - `Container` central com:
      - Foto (ex.: relógio, bilhetes, símbolo).
      - Seções de texto com títulos (origem, interpretação, relação com a história).
  - Funções helper `Widget _buildSection(...)` e similares organizam as caixas de texto e post-its.

---

### 8.13. Telas protótipo de nível (`nivel*_screen.dart`) e template genérico (`single_file_screen.dart`)

- **`nivel1_screen.dart` a `nivel5_screen.dart`**
  - Estrutura similar entre si:
    - Constantes de cor para fundo, papel e post-its.
    - `Scaffold` com `CaseFileHeader`.
    - `SingleChildScrollView` com `Container` de papel.
    - Muitos comentários explicando decisões de design (ex.: `prefer_const_constructors` desativado em um arquivo).
  - Servem como **exemplo de código** para telas descritivas de nível, mais simples que as versões finais.

- **`single_file_screen.dart`**
  - `SingleFileScreen` recebe parâmetros via construtor:
    - `Category category`, `String fileNumber`, `String date`, `String stickyNoteText`, `Color stampColor`, `String stampText`.
  - Divide a UI em métodos privados:
    - `_buildFileHeader()` – título, número, data, aba superior.
    - `_buildStickyNote()` – post-it colado na lateral com `stickyNoteText`.
    - `_buildStamp()` – carimbo com texto e cor configuráveis.
    - `_buildFileFooter()` – rodapé padronizado.
    - `_buildAcknowledgements()` – bloco extra mostrado quando `category.id == 'desenvolvedores'`.
  - É um **template reutilizável** para futuras fichas que queiram esse estilo de “arquivo único”.

---

## 9. Resumo final

Em termos gerais, o **Snout's Wiki** é:

* Conceitualmente: uma **wiki investigativa temática** do universo de Snout's Case.
* Em design: um app que simula **pastas físicas de arquivo** com papéis envelhecidos, post-its, polaroides e carimbos.
* Tecnicamente:

  * Estruturado em camadas claras (**modelos, dados, serviços, tema, componentes, widgets, telas**).
  * Usa **Dart com null safety**, imutabilidade e construtores nomeados.
  * Explora conceitos importantes do **Flutter**:

    * Widgets compostos
    * Navegação com `Navigator`
    * Responsividade com `MediaQuery`
    * Tema global (`ThemeData`)
    * Estado global leve com `ValueNotifier` e `ValueListenableBuilder`.