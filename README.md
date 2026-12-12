# The Moonlit Maze

[![make.fun](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
![rank](https://make.fun/badge/best-maze-game-20261212-1200/mkqqcom2-jpg/moonlit-maze/rank.svg)
![reward](https://make.fun/badge/best-maze-game-20261212-1200/mkqqcom2-jpg/moonlit-maze/reward.svg)

An original maze game made for the make.fun "Make the best maze game" bounty:
[https://make.fun/bounty/best-maze-game-20261212-1200](https://make.fun/bounty/best-maze-game-20261212-1200).

Guide Miso, a lantern-carrying cat, through a moonlit hedge maze. Collect the
5 golden stars hidden in dead ends and reach the glowing moon gate at the
top right. The side map fills in as you explore, and every run is timed and
step-counted. Each load (or "New maze") generates a fresh 21x15 maze that is
guaranteed solvable; a run takes about 1-3 minutes.

- Controls: arrow keys / WASD (hold to keep walking), or click a cell to
  pathfind there.
- Everything is one static HTML file: canvas art, fireflies, lantern glow,
  paw-print trails, and WebAudio-synthesized sound. No external files, no
  network requests; plays offline in a desktop browser.

## Play it

```sh
node serve.ts
# open http://localhost:8080
```

Or open `game/index.html` from any static HTTP server. `?seed=<number>`
loads a specific maze.

## Layout

- `game/index.html` — the whole game (single self-contained file)
- `screenshots/` — 4 real renders of the game in a browser
- `main.ts` — the make.fun hand-in program: copies `game/` and `screenshots/`
  to the output directory and writes `dossier.json`
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged
- `serve.ts` — tiny local static server for play-testing
- `shots.json` — screenshot list
