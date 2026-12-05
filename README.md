# Strategy Arena — Cyber Edition

**Logic · Tactics · Strategy**  
**Lógica · Tática · Estratégia**  
**論理・戦術・戦略**

[![Play online](https://img.shields.io/badge/PLAY_ONLINE-Strategy_Arena-6bf4bd?style=for-the-badge&logo=github&logoColor=white)](https://alamirjr.github.io/strategyarena/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?logo=github&logoColor=white)
![Languages](https://img.shields.io/badge/Languages-PT%20%7C%20EN%20%7C%20JA-b49aff)

[Português](#português) · [English](#english) · [日本語](#日本語)

## Português

O **Strategy Arena** é um portal de jogos clássicos de estratégia, desenvolvido para oferecer partidas gratuitas, sem anúncios e diretamente no navegador. A identidade visual Cyber Edition combina um tema escuro com uma cor própria para cada jogo.

**[Acesse o portal e comece a jogar](https://alamirjr.github.io/strategyarena/)**

### Jogos disponíveis

| Jogo | Objetivo | Tabuleiro |
| --- | --- | --- |
| 🟢 [Othello Arena](https://alamirjr.github.io/strategyarena/jogos/OthelloArena.html) | Dominar o tabuleiro virando peças adversárias. | 8 × 8 |
| 🔵 [Hex Arena](https://alamirjr.github.io/strategyarena/jogos/HexArena.html) | Conectar duas bordas opostas com peças da própria cor. | 7 × 7, 9 × 9, 11 × 11 |
| 🟡 [Gomoku Arena](https://alamirjr.github.io/strategyarena/jogos/GomokuArena.html) | Alinhar cinco ou mais pedras consecutivas. | 15 × 15 |
| 🟠 [Lig 4 Arena](https://alamirjr.github.io/strategyarena/jogos/Lig4Arena.html) | Alinhar quatro peças em um tabuleiro com gravidade. | 7 colunas × 6 linhas |
| 🟣 [Go Arena](https://alamirjr.github.io/strategyarena/jogos/GoArena.html) | Controlar território e capturar pedras adversárias. | 9 × 9, 13 × 13, 19 × 19 |
| 🩷 [Damas Arena](https://alamirjr.github.io/strategyarena/jogos/DamasArena.html) | Capturar ou bloquear as peças adversárias. | 8 × 8 |
| 🔹 [Move 3 Arena](https://alamirjr.github.io/strategyarena/jogos/Move3Arena.html) | Posicionar quatro peças por jogador e, se necessário, movê-las para alinhar três. | 3 × 3 |
| ♞ [Xadrez Arena](https://alamirjr.github.io/strategyarena/jogos/ChessArena.html) | Dar xeque-mate no rei adversário. | 8 × 8 |

### Recursos

- Partidas contra o computador, com três níveis de dificuldade, ou contra outra pessoa no mesmo dispositivo.
- Inteligência artificial executada no navegador, sem API externa de IA.
- Nomes dos jogadores personalizáveis, dicas, opção de desfazer e manuais de regras.
- Histórico, estatísticas e preferências armazenados localmente no navegador.
- Interface responsiva para computadores, tablets e celulares.
- Traduções nativas em português, inglês e japonês, com detecção do idioma do navegador e preferência compartilhada entre as páginas.
- Modo online com salas no Othello; nos demais jogos, esse modo permanece em stand-by.
- Contador de acessos e apoio voluntário por Pix (sistema de pagamentos brasileiro).

O Go utiliza pontuação por área, de estilo chinês, komi de 7,5 para as brancas, capturas, proibição de suicídio, superko e revisão de grupos mortos ao final da partida. A CPU é heurística, sem pretensão de força profissional.

Move 3: X começa. A vitória ocorre ao alinhar três peças em qualquer fase. Após oito colocações sem vitória, qualquer peça própria pode ir para a única casa vazia, sem capturas. A terceira repetição da posição com o mesmo jogador na vez resulta em empate. A IA difícil usa análise retrógrada do grafo de estados.

Xadrez: movimentos legais, roque, en passant, promoção, xeque-mate, empates usuais, relógio opcional, notação algébrica e exportação PGN. IA própria com minimax, poda alfa-beta e Web Worker, sem dependências externas; força não aferida. A reivindicação de empate é feita após a posição elegível ocorrer.

## English

**Strategy Arena** is a collection of classic strategy board games, free to play and ad-free, directly in your browser. Its Cyber Edition features a dark interface with a distinct accent color for every game.

**[Open Strategy Arena](https://alamirjr.github.io/strategyarena/)**

### Games

| Game | Objective | Board |
| --- | --- | --- |
| 🟢 Othello | Flip opposing discs and control the board. | 8 × 8 |
| 🔵 Hex | Connect opposite sides with your own pieces. | 7 × 7, 9 × 9, 11 × 11 |
| 🟡 Gomoku | Place five or more consecutive stones in a line. | 15 × 15 |
| 🟠 Connect Four | Align four discs on a gravity-based board. | 7 columns × 6 rows |
| 🟣 Go | Control territory and capture opposing stones. | 9 × 9, 13 × 13, 19 × 19 |
| 🩷 Checkers | Capture or block opposing pieces (Brazilian rules). | 8 × 8 |
| 🔹 Move 3 | Place four pieces per player, then move them if needed to align three. | 3 × 3 |
| ♞ Chess | Checkmate the opposing king. | 8 × 8 |

### Features

- Three CPU difficulty levels and local two-player mode.
- Browser-based AI, with no external AI API.
- Editable player names, hints, undo and game instructions.
- Locally stored game history, statistics and preferences.
- Responsive interface for desktops, tablets and smartphones.
- Built-in Portuguese, English and Japanese translations, automatic browser language detection and shared language preferences.
- Online rooms in Othello; online mode in the other games is currently disabled.
- Page visit counter and optional support through Pix, a Brazilian payment system.

Go uses Chinese-style area scoring, a 7.5-point komi for White, captures, a no-suicide rule, superko and endgame review of dead groups. Its heuristic CPU is not intended to be professional-strength.

Move 3: X starts. Three in a row wins in either phase. After eight placements without a winner, any own piece may move to the only empty square, without captures. Threefold repetition with the same side to move is a draw. Hard AI uses retrograde analysis of the state graph.

Chess: legal moves, castling, en passant, promotion, checkmate, standard draws, optional clock, algebraic notation and PGN export. Custom minimax/alpha-beta AI runs in a Web Worker, without external dependencies; no verified rating. Draw claims are available after the qualifying position occurs.

## 日本語

**Strategy Arena** は、ブラウザで無料で楽しめる、広告のない定番の戦略ボードゲーム集です。Cyber Edition はダークテーマを採用し、ゲームごとに異なるアクセントカラーを使用しています。

**[Strategy Arena で遊ぶ](https://alamirjr.github.io/strategyarena/)**

### ゲーム一覧

| ゲーム | 目的 | 盤面 |
| --- | --- | --- |
| 🟢 オセロ（Othello） | 相手の石を裏返し、自分の石を増やす。 | 8 × 8 |
| 🔵 ヘックス（Hex） | 自分の色の石で向かい合う辺をつなぐ。 | 7 × 7、9 × 9、11 × 11 |
| 🟡 五目並べ（Gomoku） | 同じ色の石を5個以上連続して並べる。 | 15 × 15 |
| 🟠 四目並べ（Connect Four） | 落下する駒を4個連続して並べる。 | 7列 × 6行 |
| 🟣 囲碁（Go） | 陣地を確保し、相手の石を取る。 | 9 × 9、13 × 13、19 × 19 |
| 🩷 チェッカー（Damas） | 相手の駒を取るか、動けなくする（ブラジル式）。 | 8 × 8 |
| 🔹 Move 3 | 各自4個の駒を置き、必要に応じて移動させて3個を並べる。 | 3 × 3 |
| ♞ チェス（Chess） | 相手の王をチェックメイトする。 | 8 × 8 |

### 主な機能

- 3段階の難易度でCPUと対局、または同じ端末で2人対局。
- 外部AI APIを使わず、ブラウザ内で動作するCPU。
- プレイヤー名の編集、ヒント、待った、遊び方の説明。
- 対局履歴、対局成績、設定のブラウザ内保存。
- パソコン、タブレット、スマートフォンに対応した画面。
- ポルトガル語・英語・日本語に標準対応。ブラウザの言語を自動検出し、言語設定を各ページで共有。
- オセロはオンライン対局に対応。他のゲームのオンライン機能は現在無効です。
- アクセスカウンターと、ブラジルの決済サービスPixによる任意の支援。

囲碁は中国式の面積計算を採用しています。白のコミは7.5目で、石の捕獲、自殺手の禁止、スーパーコウ、終局時の死石確認に対応しています。CPUはヒューリスティックに基づくもので、プロ級の棋力を目指したものではありません。

Move 3：Xが先手です。どちらの段階でも3個を並べると勝ちです。8個を置いても勝者がいなければ、自分の駒を唯一の空きマスに移動できます。駒の捕獲はありません。同じ手番で同一局面が3回現れた場合は引き分けです。難しいAIは状態グラフの逆向き解析を使用します。

チェス：合法手、キャスリング、アンパッサン、昇格、チェックメイト、通常の引き分け、任意の時計、代数式棋譜、PGN出力に対応。独自のAIはミニマックスとアルファベータ法をWeb Workerで実行し、外部依存はありません。レートは未測定です。引き分けは条件を満たした局面で申請できます。

---

## Tecnologias / Tech stack / 使用技術

| Tecnologia | Finalidade / Purpose / 用途 |
| --- | --- |
| HTML5 | Estrutura / Structure / ページ構造 |
| CSS3 | Interface responsiva / Responsive UI / レスポンシブUI |
| JavaScript | Regras, IA e interação / Game logic, AI and interaction / ゲームロジック・AI・操作 |
| localStorage | Preferências e histórico / Preferences and history / 設定・履歴 |
| Firebase | Salas online do Othello / Othello online rooms / オセロのオンライン対局 |
| Hits.sh | Contador de acessos / Page hit counter / アクセスカウンター |
| GitHub Pages | Hospedagem / Hosting / ホスティング |

## Estrutura / Project structure / ファイル構成

```text
strategyarena/
├── README.md
├── LICENSE
├── index.html
└── jogos/
    ├── OthelloArena.html
    ├── HexArena.html
    ├── GomokuArena.html
    ├── Lig4Arena.html
    ├── GoArena.html
    ├── DamasArena.html
    ├── Move3Arena.html
    └── ChessArena.html
```

Cada jogo é uma página HTML independente, com CSS e JavaScript incorporados.  
Each game is a standalone HTML page with embedded CSS and JavaScript.  
各ゲームはCSSとJavaScriptを内蔵した独立したHTMLページです。

## Execução local / Run locally / ローカル実行

```bash
git clone https://github.com/alamirjr/strategyarena.git
cd strategyarena
python -m http.server 8000
```

Abra / Open / 開く: **http://localhost:8000/**

Não é necessário um processo de build. Os serviços online dependem de conexão à internet.  
No build step is required. Online services require an internet connection.  
ビルドは不要です。オンラインサービスにはインターネット接続が必要です。

## Apoio e contribuição / Support and contributions / 支援・フィードバック

Sugestões e relatos de problemas são bem-vindos. As doações por Pix são opcionais; todos os jogos continuam gratuitos. O contador registra acessos à página, não necessariamente visitantes únicos.

Feedback and bug reports are welcome. Pix donations are optional; all games remain free. The counter measures page hits, not necessarily unique visitors.

ご意見や不具合の報告を歓迎します。Pixによる寄付は任意で、すべてのゲームを無料で遊べます。カウンターはページへのアクセス数を記録するもので、ユニーク訪問者数とは限りません。

[GitHub Issues](https://github.com/alamirjr/strategyarena/issues) · [Play online](https://alamirjr.github.io/strategyarena/)

---

**Developed by [AlamirJr](https://github.com/alamirjr)**  
Brazil · ブラジル

*Strategy Arena // Cyber Edition*
