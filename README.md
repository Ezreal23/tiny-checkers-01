# Tiny Checkers Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Ezreal23/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Ezreal23/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A make.fun entry for [The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201): a single `main.py` (at most 4,096 bytes, Python 3.13 standard library only) that plays English draughts against the house ladder through the env, using iterative-deepening alpha-beta search with a transposition table and quiescence, sized by a fixed node budget per move so every trial replays identically.

## How it works

`main.py` talks to the env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`), generates its own legal moves, and searches to a fixed node budget — never to a clock. No model calls, no network beyond the env.

## License

MIT. See [LICENSE](LICENSE).
