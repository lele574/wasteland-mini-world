# 废土小世界 Wasteland Mini World

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
![rank](https://make.fun/badge/best-open-world-game-20261224-0000/lele574/wasteland-mini-world/rank.svg)
![reward](https://make.fun/badge/best-open-world-game-20261224-0000/lele574/wasteland-mini-world/reward.svg)

An original open-world survival game that plays offline in a desktop browser
from static files. Explore a 2400x2400 wasteland, gather food and scrap,
collect three signal-tower parts, solve the central ruin switches in order,
fight mutants, repair the tower, and choose one of two endings. Day/night,
random events, minimap, quest arrow, autosave, keyboard and touch controls.

## Play

Open `game/index.html` in desktop Chrome, or run `node serve.ts` and open
http://localhost:8080. WASD moves, Space attacks, E interacts, 1/2 choose an
ending. No network requests, no build step.

## Hand-in

`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` copies `game/` and
`screenshots/` into the output directory and writes `dossier.json` there via
`buildDossier` from `vendor/makefun-game.ts` (kit copy, unchanged).

Entered on make.fun: https://make.fun/bounty/best-open-world-game-20261224-0000

## License

MIT — see `LICENSE`.
