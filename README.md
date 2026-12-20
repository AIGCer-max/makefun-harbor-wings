# Harbor Wings

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/AIGCer-max/makefun-harbor-wings/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/AIGCer-max/makefun-harbor-wings/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

An original chase-view flight game for the make.fun "Make the best flight game" contest.

Pilot a red-and-white propeller plane over a golden-hour bay — past a striped
lighthouse, a shoreline town, green hills and a runway — and thread 12 golden
rings. Bullseye passes score bonus points.

## How to play

- **Mouse / WASD / Arrow keys** — steer (bank and climb/dive)
- **Shift / Ctrl** — throttle up / down
- **Space** — boost
- **R** — restart

The HUD shows altitude, speed, heading and vertical speed, plus an artificial
horizon. A guide arrow points to the next ring when it is off-centre.

## Tech

Single self-contained `game/index.html` (canvas 2D, no libraries, no network
requests). All scenery, the aircraft and the instruments are drawn in code.
Open it in any desktop browser, or serve locally with `node serve.ts`.
