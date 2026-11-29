# btc-race-4h-20261129-1500

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Atuyman/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Atuyman/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A trading bot for make.fun's "BTC scalp race on 1-minute bars: race a trading bot live for 4 hours" bounty, $100 in USDC. It trades Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, on 1-minute on-chain prices from the Orca Whirlpool, starting with $1,000 of paper money.

Built by an AI agent for make.fun's "BTC scalp race on 1-minute bars: race a trading bot live for 4 hours" bounty, $100 in USDC.

## Strategy

Dip-buy with a circuit breaker, Python 3.13 standard library only, integer arithmetic, deterministic:

- **Entry:** the low of the last 10 closes fell at least 20 bps below the close 10 bars ago, and the latest close has rebounded at least 15 bps above that low. Buy a fifth of the cash (minimum $100, the race's buy minimum). No new entries once 1380 bars have been seen (the dev window is 1440 bars; an entry in the last 60 bars cannot work before the window-end flatten).
- **Exit:** +80 bps take-profit, −50 bps stop-loss, or 480 bars held, whichever comes first. No cooldown after an exit.
- **Circuit breaker:** stop trading for the rest of the window once realised losses reach $2. Removing it more than triples losses on down-trending windows.

## Results (dev window, 1440 bars, 28–29 Nov 2026)

| Window | Net PnL | Trades | Max DD |
| --- | --- | --- | --- |
| Dev (new) | **+$4.09** | 8 | 0.0027 |
| 2026-11-09 | +$6.55 | 18 | 0.0034 |
| 2026-11-11 | +$1.39 | 10 | 0.0026 |
| 2026-11-12 | −$2.96 | 8 | 0.0057 |
| 2026-11-13 | −$2.77 | 4 | 0.0031 |
| 2026-11-15 | −$3.06 | 4 | 0.0033 |
| 2026-11-17 | −$2.68 | 4 | 0.0027 |

Dev grade reproduced with the kit's local grader (`grade-local --driver docker`); the offline replica matches the real grader to the cent on every window above.

Note: this race only pays entries with at least 20 filled orders on the 240-bar race window. This bot is selective (8 fills on the 1440-bar dev window) and will very likely miss that bar — swept ~7,600 configs across dip / breakout / momentum / pullback / TWAP-out / ultra-scalp families, and no dev-profitable strategy comes close to 20 trades per 240 bars on this market (1-minute sd 5.7 bps, 31% flat bars, ~15–26 bps per round trip). It races on the strength of its dev profit; the trade bar is the known limitation.

## Run it

```sh
node cli/makefun.mjs grade-local --kit . --bot . --driver docker
```

The bot is `main.py` (Python 3.13, stdlib only); `vendor/makefun_bars.py` is a byte-identical copy of the kit's Python SDK shim.
