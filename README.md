# Snake 6

A mathematical twist on the classic snake game, for young learners.
Open `index.html` in any browser. No build step and no dependencies.

## Rules

- Eat a number **n** (1–5) and an **n + 1** appears somewhere else.
- Eat a **6** and it explodes into a random sum: 5+1, 4+2, 3+3, 4+1+1, 3+2+1 or 2+2+2.
  The equation is shown under the board.
- Numbers count down by 1 every **3 s**. With more than 3 numbers on the board this
  speeds up to **2 s**, and with more than 5 to **1.5 s**. A small bar under each number shows the time left.
- **Normal mode:** numbers never go below 1.
  **Hard mode:** numbers count down to 0 and disappear. If the board empties, a fresh 1 appears.
- The snake grows by one per number. You score the number's value. The walls wrap around, and biting your own tail ends the game.
- **🎲 Dice / 🔢 Numbers** toggle switches between digits and dice faces.

## Controls

Arrow keys / WASD, swipe on the board, or the on-screen buttons.
Space/P = pause, T = dice/numbers, H = hard mode, Enter = new game.
