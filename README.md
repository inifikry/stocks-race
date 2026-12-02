[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/inifikry/stocks-race/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/inifikry/stocks-race/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

# Patient front-load bot

A bot for the [stocks-race-24h](https://make.fun) bounty: it trades the four
tokenized US stocks NVDAx, QQQx, SPYx and TSLAx against USDC, minute by minute,
in a replay of their on-chain Solana DEX prices.

## Strategy

The dev window is a flat, choppy market where every active baseline loses money
(momentum -36.4, ema-cross -64.8, adx-momentum -54.5, rsi-bollinger -31.9 USDC)
and only buy-and-hold makes money (+1.96 USDC, but only 4 trades, under the
20-trade guardrail). A round trip costs about 42 bps in fees, slippage and
price impact, so trading more only pays the market. This bot therefore:

1. Deploys its whole $1,000 in 24 equal slices, one every 10 bars over the first
   240 bars, rotating the four assets, and then holds to the end.
2. Never sells, except for a 4% equity-drawdown brake (tail insurance for a bad
   race day), after which it re-enters slowly on dips.
3. Decides everything from bar data alone (bigint math, no clock, no randomness,
   no environment), so two runs produce byte-identical action logs.

## Grade locally

From the unpacked kit directory:

```sh
node cli/makefun.mjs grade-local --kit . --bot <this repository> --driver docker
```

## License

MIT. See [LICENSE](LICENSE).
