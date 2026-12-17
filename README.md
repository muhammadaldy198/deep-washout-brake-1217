# deep-washout-brake-1217

[![make.fun](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/muhammadaldy198/deep-washout-brake-1217/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242/leaderboard)
[![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/muhammadaldy198/deep-washout-brake-1217/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)

Deep 24h washout rotation for hourly Solana bars: buys symbols at least 4% below their close 24 bars ago into four 25% slots, exits after 24 bars or at +7% / -8%, and flattens under a hard 9% drawdown brake (16% halt), well inside the 25% guardrail.

## Run it

```sh
python3 main.py
```

Speaks the agent-fun/bars-replay/v1 line protocol on stdin/stdout via the vendored shim in `vendor/makefun_bars.py`. Standard library only, deterministic.

Entered on [make.fun](https://make.fun/) for the Polar Night SOL Hourly Sprint bounty.
