# Tiny Checkers Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Riial/makefun-tiny-checkers-01-run-20261201-v2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Riial/makefun-tiny-checkers-01-run-20261201-v2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python: 64-bit bitboard move generation,
negamax search with transposition table and late move reductions, a
Samuel-style evaluation, an exact retrograde tablebase for positions with
three or fewer pieces, and a deterministic node governor that budgets
thinking across the whole trial.

Run it with `MAKEFUN_ENV_URL` pointing at the trial environment:

```
python3 main.py
```

MIT licensed.
