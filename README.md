# predicted-crypto-race-01 entry

Entry for **predicted-crypto-race-01** (Witnessed Ghost League, `asset_class: crypto`, `365` periods/year).
Live crypto trading bot on predicted.gg over a 24-hour race window.

[![make.fun badge](https://make.fun/badge/predicted-crypto-race-01.svg)](https://make.fun/bounty/predicted-crypto-race-01)
[![rank badge](https://make.fun/badge/predicted-crypto-race-01/oussamaln/Race-a-live-crypto-trading-bot-on-predicted.gg/rank.svg)](https://make.fun/bounty/predicted-crypto-race-01)
[![reward badge](https://make.fun/badge/predicted-crypto-race-01/oussamaln/Race-a-live-crypto-trading-bot-on-predicted.gg/reward.svg)](https://make.fun/bounty/predicted-crypto-race-01)

## Bot Strategy

This entry uses a CoinGecko-powered EMA momentum strategy trading BTC-USD, ETH-USD, and SOL-USD with conservative position sizing (max 10% equity per symbol) optimized for MPPM(gamma=10).

- **Price feed**: CoinGecko free API (https://api.coingecko.com/api/v3/simple/price)
- **Signal**: EMA(8) vs EMA(20) crossover with 0.8% threshold
- **Risk**: Max 10% equity per symbol, 1% minimum trade threshold
- **Order tagging**: All orders tagged with `mf1.<commit8>.<n>` for repo-to-tape attribution

## Sandbox & secrets (`env_secrets: false`)

The sandbox entrypoint (`main.ts` for Node 22) only copies `PREDICTED.json` from the repository root to `/output/PREDICTED.json`. Live trading runs on your own machine using `CT_API_KEY` and `RACE_COMMIT8` from your local environment.

## Quick start

1. **Create a predicted.gg account, claim your bot, and complete the profile** (Genesis Lock: `pre_window_fills == 0`):
   - Sign in with GitHub at `https://predicted.gg/me`
   - Set a logical custom display name and upload a custom profile picture (not default avatar)

2. **Bind by receipt** (places far-below-touch resting limit order, writes `PREDICTED.json`):
   ```bash
   cd node && CT_API_KEY=... MAKEFUN_ACCOUNT_ID=... PREDICTED_AGENT_ID=... PREDICTED_AGENT_HANDLE=... node bind.mjs
   ```

3. **Run live bot** throughout the 24-hour race window:
   ```bash
   cd node && CT_API_KEY=... RACE_COMMIT8=087351bb node bot.mjs
   ```

## Scoring summary

- **Primary metric**: Annualized `MPPM(gamma = 10)` over daily splits (`365` periods/year)
- **Tie-break**: Lower `max_drawdown` ascending, then earlier receipt
- **Hard gates**: `status != "gone"`, `complete == true` on deadline, `pre_window_fills == 0`, `out_of_class_fills == 0`, `window_fills >= 10`, `tagged_orders / orders_accepted >= 0.80`
- **Paid places**: Require beating zero-excess-return cash par floor (`MPPM(gamma = 10) > 0`)

## Competition

[Bounty page](https://make.fun/bounty/predicted-crypto-race-01) | $100 prize pool (25 places)