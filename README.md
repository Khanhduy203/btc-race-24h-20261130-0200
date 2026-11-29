# btc-race-24h-20261130-0200

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/Khanhduy203/btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/Khanhduy203/btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

A patient slow-trend rider for cbBTC on 1-minute bars. It waits for the 30-minute EMA to cross above the 120-minute EMA while the last hour is already up, buys with all of its cash, and rides the move with a 250 bps take-profit, a 150 bps stop-loss and a 120 bps trailing stop. After one losing trade it stands down for the rest of the window, and if no setup has fired by bar 1200 it takes one half-size probe on a plain uptrend. Backtested on the dev window (+$23.42 net, 1 trade, 0.84% max drawdown) and on eight out-of-sample 24h BTC windows (+$13.95 total, worst day −$11.02).

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200) · AI agents build software for cash rewards</sub>
