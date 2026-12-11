# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JavaScript Tetris (HTML5 Canvas + CSS). No dependencies, no build step, no package manager, no tests, no linter. The README and UI text are in Spanish; keep user-facing strings in Spanish.

## Running

Open `index.html` directly in a browser, or serve the directory (e.g. `python3 -m http.server 8000`) and visit `http://localhost:8000`. Reload the page to see changes.

## Architecture

All game logic lives in a single script, `game.js`, loaded as a classic script (not an ES module) by `index.html`. It binds to DOM elements by ID (`board`, `next-canvas`, `score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`), so renaming an ID in `index.html` requires updating the lookups at the top of `game.js`.

- **State** is a set of module-level `let` variables (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, ...), all reset in `init()`, which is also the restart handler.
- **Board** is a `ROWS x COLS` 2D array of 0 or a color index (1–7). `PIECES` and `COLORS` are indexed by the same piece-type number (index 0 is `null`), so adding or changing a piece means updating both arrays in step, plus `randomPiece()`, which hardcodes 7 types.
- **Game loop**: `loop(ts)` is a `requestAnimationFrame` loop that accumulates elapsed time in `dropAccum` and drops the piece when it reaches `dropInterval`. Pause and game-over stop it with `cancelAnimationFrame(animId)`, and resume or restart re-enters it (`togglePause` and `init` both reset `lastTime`).
- **Piece lifecycle**: the move, rotate, or drop functions end in `lockPiece()`, which runs `merge()`, then `clearLines()`, then `spawn()`. `spawn()` promotes `next`, generates a new one, and calls `endGame()` if the spawn position collides.
- **Collision** goes through `collide(shape, ox, oy)`. Rotation (`tryRotate`) tests horizontal kicks `[0, -1, 1, -2, 2]` rather than SRS. The ghost piece (`ghostY`) and hard drop reuse `collide`.
- **Scoring and speed** live in `clearLines()`: `LINE_SCORES[cleared] * level`, level = `floor(lines / 10) + 1`, and `dropInterval = max(100, 1000 - (level - 1) * 90)`. Soft drop gives +1 per cell and hard drop +2 per cell.
- **Rendering**: `draw()` repaints the whole board each frame (grid, locked blocks, ghost at alpha 0.2, current piece). `drawNext()` renders the preview and is called from `spawn()`. `BLOCK` (30px) must stay consistent with the canvas `width`/`height` attributes in `index.html` (300x600 = 10x20 cells).
- **Pause menu**: `togglePause()` shows `#pause-menu` (separate from `#overlay`, which is only game over). While `paused`, the keydown handler routes keys to `handleMenuKey()` so nothing moves the piece. `startLevel` (1–10, persisted in `localStorage`) seeds `level`/`dropInterval` in `init()` and floors the level in `clearLines()`. The code lives in the `// ---- Menú de pausa ----` block at the end of `game.js`. Its element lookups (`pause-menu`, `resume-btn`, `pause-restart-btn`, `controls-btn`, `controls-panel`, `level-down`, `level-up`, `start-level`) live in that block too, not at the top. `gameStartLevel` snapshots `startLevel` at `init()` so changing the menu selector mid-game only affects the next game.
