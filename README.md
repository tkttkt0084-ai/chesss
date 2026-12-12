<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>チェス対戦サイト - CPU & 2人プレイ（レート機能付き）</title>
  <script src="https://cloudflare.com"></script>
  <style>
    :root {
      --bg-color: #1e1e24;
      --panel-color: #2b2b36;
      --text-color: #f0f0f5;
      --accent-color: #4a90e2;
      --light-sq: #ebecd0;
      --dark-sq: #739552;
      --highlight-sq: rgba(255, 255, 51, 0.5);
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: var(--bg-color);
      color: var(--text-color);
      display: flex;
      flex-direction: column;
      align-items: center;
      min-height: 100vh;
      padding: 20px;
    }
    header {
      text-align: center;
      margin-bottom: 20px;
    }
    h1 { font-size: 1.8rem; margin-bottom: 10px; }
    .controls {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      justify-content: center;
      background: var(--panel-color);
      padding: 12px 20px;
      border-radius: 8px;
      margin-bottom: 20px;
    }
    select, button {
      padding: 8px 14px;
      font-size: 1rem;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    select { background: #3c3c4a; color: white; }
    button { background: var(--accent-color); color: white; font-weight: bold; }
    button:hover { opacity: 0.9; }
    .player-bar {
      width: 100%;
      max-width: 480px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: var(--panel-color);
      padding: 10px 16px;
      border-radius: 6px;
      margin: 6px 0;
    }
    .rating-badge {
      background: #444455;
      padding: 4px 10px;
      border-radius: 12px;
      font-weight: bold;
      color: #ffd700;
      font-size: 0.95rem;
    }
    .hidden { display: none; }
    #board {
      width: 100%;
      max-width: 480px;
      aspect-ratio: 1 / 1;
      display: grid;
      grid-template-columns: repeat(8, 1fr);
      grid-template-rows: repeat(8, 1fr);
      border: 4px solid #3c3c4a;
      border-radius: 4px;
      user-select: none;
      touch-action: none;
    }
    .square {
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: clamp(28px, 8vw, 46px);
      position: relative;
    }
    .light { background-color: var(--light-sq); }
    .dark { background-color: var(--dark-sq); }
    .highlight { background-color: var(--highlight-sq) !important; }
    .piece {
      cursor: grab;
      line-height: 1;
      transition: transform 0.1s;
    }
    .piece:active { cursor: grabbing; }
    .white-piece { color: #ffffff; text-shadow: 0 0 3px #000, 0 0 3px #000; }
    .black-piece { color: #111111; }
    #status {
      margin-top: 15px;
      font-size: 1.1rem;
      font-weight: bold;
      min-height: 1.5em;
    }
  </style>
</head>
<body>

  <header>
    <h1>オンライン・チェス対戦</h1>
  </header>

  <div class="controls">
    <select id="modeSelect">
      <option value="cpu">CPU対戦 (1人用)</option>
      <option value="pvp">2人対戦 (レート戦)</option>
    </select>
    <button id="resetBtn">新規対局</button>
    <button id="resetRatingBtn" class="hidden">レート初期化</button>
  </div>

  <div class="player-bar" id="blackBar">
    <span id="blackName">CPU (黒)</span>
    <span class="rating-badge hidden" id="blackRating">レート: 1500</span>
  </div>

  <div id="board"></div>

  <div class="player-bar" id="whiteBar">
    <span id="whiteName">あなた (白)</span>
    <span class="rating-badge hidden" id="whiteRating">レート: 1500</span>
  </div>

  <div id="status">白の番です</div>

  <script>
    const game = new Chess();
    const boardEl = document.getElementById('board');
    const statusEl = document.getElementById('status');
    const modeSelect = document.getElementById('modeSelect');
    const resetBtn = document.getElementById('resetBtn');
    const resetRatingBtn = document.getElementById('resetRatingBtn');
    const whiteNameEl = document.getElementById('whiteName');
    const blackNameEl = document.getElementById('blackName');
    const whiteRatingEl = document.getElementById('whiteRating');
    const blackRatingEl = document.getElementById('blackRating');

    let ratings = JSON.parse(localStorage.getItem('chess_pvp_ratings')) || { w: 1500, b: 1500 };
    let gameEnded = false;
    let draggedFrom = null;

    const pieceSymbols = {
      p: '♟', r: '♜', n: '♞', b: '♝', q: '♛', k: '♚',
      P: '♙', R: '♖', N: '♘', B: '♗', Q: '♕', K: '♔'
    };

    function updateUIForMode() {
      const isPvp = modeSelect.value === 'pvp';
      if (isPvp) {
        whiteNameEl.textContent = 'プレイヤー1 (白)';
        blackNameEl.textContent = 'プレイヤー2 (黒)';
        whiteRatingEl.classList.remove('hidden');
        blackRatingEl.classList.remove('hidden');
        resetRatingBtn.classList.remove('hidden');
        renderRatings();
      } else {
        whiteNameEl.textContent = 'あなた (白)';
        blackNameEl.textContent = 'CPU (黒)';
        whiteRatingEl.classList.add('hidden');
        blackRatingEl.classList.add('hidden');
        resetRatingBtn.classList.add('hidden');
      }
    }

    function renderRatings() {
      whiteRatingEl.textContent = `レート: ${ratings.w}`;
      blackRatingEl.textContent = `レート: ${ratings.b}`;
    }

    function updateElo(result) {
      // result: 1 (白勝ち), 0 (黒勝ち), 0.5 (引き分け)
      const K = 32;
      const expectedW = 1 / (1 + Math.pow(10, (ratings.b - ratings.w) / 400));
      const expectedB = 1 / (1 + Math.pow(10, (ratings.w - ratings.b) / 400));
      ratings.w = Math.round(ratings.w + K * (result - expectedW));
      ratings.b = Math.round(ratings.b + K * ((1 - result) - expectedB));
      localStorage.setItem('chess_pvp_ratings', JSON.stringify(ratings));
      renderRatings();
    }

    function renderBoard() {
      boardEl.innerHTML = '';
      const boardState = game.board();
      const files = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'];

      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          const squareName = files[c] + (8 - r);
          const sqEl = document.createElement('div');
          sqEl.classList.add('square', (r + c) % 2 === 0 ? 'light' : 'dark');
          sqEl.dataset.square = squareName;

          sqEl.addEventListener('dragover', (e) => e.preventDefault());
          sqEl.addEventListener('drop', (e) => handleDrop(e, squareName));

          const piece = boardState[r][c];
          if (piece) {
            const pEl = document.createElement('div');
            const symbolKey = piece.color === 'w' ? piece.type.toUpperCase() : piece.type;
            pEl.textContent = pieceSymbols[symbolKey];
            pEl.classList.add('piece', piece.color === 'w' ? 'white-piece' : 'black-piece');
            pEl.draggable = true;

            pEl.addEventListener('dragstart', (e) => {
              if (gameEnded) return e.preventDefault();
              if (modeSelect.value === 'cpu' && piece.color === 'b') return e.preventDefault();
              if (piece.color !== game.turn()) return e.preventDefault();
              draggedFrom = squareName;
              highlightMoves(squareName);
            });

            pEl.addEventListener('dragend', () => clearHighlights());
            sqEl.appendChild(pEl);
          }
          boardEl.appendChild(sqEl);
        }
      }
      updateStatus();
    }

    function highlightMoves(square) {
      clearHighlights();
      const moves = game.moves({ square, verbose: true });
      moves.forEach(m => {
        const targetEl = document.querySelector(`[data-square="${m.to}"]`);
        if (targetEl) targetEl.classList.add('highlight');
      });
    }

    function clearHighlights() {
      document.querySelectorAll('.highlight').forEach(el => el.classList.remove('highlight'));
    }

    function handleDrop(e, targetSquare) {
      e.preventDefault();
      clearHighlights();
      if (!draggedFrom || draggedFrom === targetSquare) return;

      const move = game.move({
        from: draggedFrom,
        to: targetSquare,
        promotion: 'q'
      });

      draggedFrom = null;
      if (move === null) return;

      renderBoard();

      if (!game.game_over() && modeSelect.value === 'cpu' && game.turn() === 'b') {
        setTimeout(makeCpuMove, 300);
      }
    }

    function makeCpuMove() {
      const moves = game.moves();
      if (moves.length === 0) return;
      const randomMove = moves[Math.floor(Math.random() * moves.length)];
      game.move(randomMove);
      renderBoard();
    }

    function updateStatus() {
      if (game.in_checkmate()) {
        const winner = game.turn() === 'w' ? '黒' : '白';
        statusEl.textContent = `チェックメイト！ ${winner}の勝ちです！`;
        if (!gameEnded && modeSelect.value === 'pvp') {
          updateElo(winner === '白' ? 1 : 0);
        }
        gameEnded = true;
      } else if (game.in_draw()) {
        statusEl.textContent = '引き分けです！';
        if (!gameEnded && modeSelect.value === 'pvp') {
          updateElo(0.5);
        }
        gameEnded = true;
      } else {
        const turnText = game.turn() === 'w' ? '白' : '黒';
        const checkText = game.in_check() ? '（チェック！）' : '';
        statusEl.textContent = `${turnText}の番です ${checkText}`;
      }
    }

    function resetGame() {
      game.reset();
      gameEnded = false;
      renderBoard();
    }

    modeSelect.addEventListener('change', () => {
      updateUIForMode();
      resetGame();
    });

    resetBtn.addEventListener('click', resetGame);

    resetRatingBtn.addEventListener('click', () => {
      ratings = { w: 1500, b: 1500 };
      localStorage.setItem('chess_pvp_ratings', JSON.stringify(ratings));
      renderRatings();
    });

    updateUIForMode();
    renderBoard();
  </script>
</body>
</html>
