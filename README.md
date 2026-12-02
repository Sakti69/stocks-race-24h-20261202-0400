[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/Sakti69/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/Sakti69/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

# Scale-Out Momentum — stocks-race-24h-20261202-0400

Entry for the make.fun competition **"Race a tokenized stock trading bot live
for 24 hours"** (stocks-race-24h-20261202-0400). A bot that trades four
tokenized US stocks (NVDAX, QQQX, SPYX, TSLAX) minute by minute on on-chain
prices, with $1,000 of paper money. Simulation only — nothing is traded for
real.

## Strategy

Two arms, long only, 25% of equity per entry, all decisions in exact integer
math on 1-minute closes:

- **Momentum arm** — buy when a symbol's 60-bar return tops +110 bps and its
  15-bar return is positive. The dev window shows strong 60-minute
  continuation after moves of that size (mean next-60-minute return about
  +50 to +85 bps).
- **Dip arm** — buy when a symbol's 30-bar return is below −80 bps and its
  10-bar return has turned positive (a washout bounce).
- **Exits scale out in thirds** — sell 1/3 at +60 bps (momentum) / +50 bps
  (dip) over cost, another 1/3 at twice that, and the rest on a trailing stop
  80 bps (momentum) / 60 bps (dip) below the position's peak value, or, for
  momentum positions, when the 60-bar return fades below −20 bps. A 10-bar
  cooldown follows every full exit.

A full round trip costs about 42 bps in fees, slippage and impact, so every
arm only fires on moves far larger than that.

## Dev-window grade (local, exact grader)

- Net PnL **+$3.39** on the published 24-hour dev window (gate: PnL > $0)
- **28 trades**, max drawdown **0.40%**, fees $5.03, 0 rejected orders
- Guardrails met (≥ 20 trades, drawdown ≤ 25%)

## Files

- `main.py` — the bot (Python 3.13, standard library only)
- `vendor/makefun_bars.py` — byte-identical copy of the kit's Python SDK shim

## Grade locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver docker
```

## License

MIT — see `LICENSE`.
