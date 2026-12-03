# tiny-checkers-01

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/junyisolri-eng/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/junyisolri-eng/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python: bitboard alpha-beta with transposition table, killer and history move ordering, capture-extension quiescence, fixed node budget per move.

The entrypoint is packed with the kit's own `makefun compress` from the readable source; practice ladder Elo about 1221, well inside the per-move and per-game time limits.
