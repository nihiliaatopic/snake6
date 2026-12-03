# Snake 6

**▶ [Play it here](https://nihiliaatopic.github.io/snake6/)**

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
- The **Dice** checkbox shows dice faces instead of digits everywhere, including the sum display.

## Controls

Arrow keys / WASD, swipe on the board, or the on-screen arrow buttons (shown on touch devices).
Space/P = pause, T = dice/digits, H = hard mode, Enter = new game, F1 = help.

## Publishing (GitHub Pages)

`.github/workflows/pages.yml` deploys `index.html` on every push to `main`.
To turn it on, go to **Settings → Pages → Build and deployment → Source** and pick **GitHub Actions**.
(Pages on a private repository needs a paid GitHub plan. Otherwise make the repository public.)
