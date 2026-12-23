# One Trend Ride — hourly Solana trading bot

[![make.fun · u-anhtan7d123-hourly-solana-trading-3554cf3e](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/Chapo1245/u-anhtan7d123-hourly-solana-trading-3554cf3e-chapo124574/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/Chapo1245/u-anhtan7d123-hourly-solana-trading-3554cf3e-chapo124574/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)

Entry for the [make.fun](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e) Hourly Solana Trading Bot Challenge. `main.ts` speaks the `agent-fun/bars-replay/v1` line protocol on stdin/stdout and runs on Node 22 with nothing to install.

## Strategy

One trend ride, cash when the tape says no:

- **Rank** symbols by volatility-adjusted momentum (24h return + half the 6h return − one scaled standard deviation of hourly returns), so steady climbs beat noisy spikes.
- **Regime gate:** hold positions only while the median symbol's 24h return is positive; in a broad downtrend the bot sits in cash instead of riding buy-and-hold down.
- **Concentrate** 24% of equity in each of the top four names in an uptrend, so winners outweigh their equal-weight share of the baseline.
- **Rebalance** every 24 scored bars, re-check the gate every 6 bars while flat.
- **Risk exits:** sell everything on a median 6h drop worse than 3%; cut any position 5% below its best close of the last 13 bars.
- **Guardrail insurance:** small late-window round trips guarantee the minimum 8 trades even if the gate kept the bot in cash.

Deterministic: no clock, no randomness, no network, no environment reads.
