# The Twin Lanterns of Brindle Cove

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/novialatifah1998/twin-lanterns-brindle-cove/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/novialatifah1998/twin-lanterns-brindle-cove/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

An original spot-the-difference game in a single HTML file — no assets, no
network, all art drawn procedurally on a 1280×800 canvas.

Two near-identical pictures sit side by side: **THE ORIGINAL** and **THE
TWIN**. A big gold counter always shows how many differences are still to
find. Click either picture where they differ: found differences get a green
ring and a ✓ badge on both pictures, wrong clicks cost 5 seconds and reset
your combo.

## Scenes (28 differences)

1. **Harbour Dawn** — 10 differences, 180s: lighthouse, sailboats, dock cat.
2. **Market Noon** — 9 differences, 200s: clock tower, stalls, balloons.
3. **Observatory Night** — 9 differences, 220s: dome, telescope, owl, fireflies.

## Play

Open `game/index.html` in any browser. Controls: mouse click, or arrow keys
+ Enter to aim (Tab switches side), `H` hint (−60 pts, 3 per scene), `P`
pause, `R` restart, `M` mute, `1`–`3` jump scenes. Score is 100 per find
plus combo and time bonuses; star rating rewards clean, hint-free scenes.
Sounds are synthesized with WebAudio.

Deterministic demo states for screenshots: `?shot=play|market|night|win`;
logic check: `?selftest=1` writes the result into the page title.

## Build / dossier

`MAKEFUN_OUTPUT_DIR=out node main.ts` (Node 22, standard library only)
copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` via the vendored `vendor/makefun-game.ts`.
