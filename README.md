# bounty-stocks

[![make.fun · stocks-race-24h-20261201-0400](https://make.fun/badge/stocks-race-24h-20261201-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261201-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261201-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261201-0400/rudiuciha50/bounty-stocks/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261201-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261201-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261201-0400/rudiuciha50/bounty-stocks/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261201-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261201-0400)

A paper-money trading bot for four tokenized US stocks on Solana (NVDAx, QQQx, SPYx, TSLAx).
It holds a core book of the two liquid legs and runs a minimum-cost sleeve to clear the fill floor,
keeping fees and churn small because a one-minute move is worth far less than a round trip.

## Run it

```sh
node main.ts
```
