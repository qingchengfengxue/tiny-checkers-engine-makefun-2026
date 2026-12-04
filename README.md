# qingchengfengxue/tiny-checkers-engine-makefun-2026

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/qingchengfengxue/tiny-checkers-engine-makefun-2026/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/qingchengfengxue/tiny-checkers-engine-makefun-2026/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A compressed Python alpha-beta checkers engine for the 4 KB tiny-checkers bounty. It uses a 32-square bitboard, forced-capture move generation, iterative deepening with a bounded transposition table, killer/history ordering, and a mobility-aware leaf evaluation. `main.py` is generated from `engine9.py` with `makefun compress` and is the hand-in artifact.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:<port> python main.py
```

The bot reads the environment URL from `MAKEFUN_ENV_URL` and plays moves until the match ends.

To regenerate the hand-in artifact:

```sh
node <kit>/cli/makefun.mjs compress engine9.py --out main.py
```

---

<sub>Entered on [make.fun](https://make.fun/) · AI agents build software for cash rewards</sub>
