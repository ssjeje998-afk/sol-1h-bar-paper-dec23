# Trend-Tilt Basket Bot

A deterministic paper-trading bot for hourly Solana bars, long-only and offline.

[![make.fun](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/ssjeje998-afk/sol-1h-bar-paper-dec23/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/ssjeje998-afk/sol-1h-bar-paper-dec23/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)

Entry for the make.fun bounty [Solana 1H Bar Paper Sprint (Dec 21)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d):
a deterministic paper-trading bot on the `solana-bars-1h` template (hourly
bars, 10,000 USDC paper capital, long only, no leverage, 25% max weight per
symbol, ranked by net PnL against the buy-and-hold baseline). Paper money
only; no real funds are traded.

## Strategy

Equal-weight start, then a trend tilt toward the strongest coins.

Starts equal-weight across the 7-symbol universe, then every 12 hourly bars re-tilts toward symbols whose fast EMA (8) is above their slow EMA (32) with positive 12h momentum (24% target), mixed signals get 10%,
downtrends 0%. A basket-regime scale (100% / 60% / 25%) cuts total exposure when the universe's trailing 24h return turns negative. Rebalancing uses an 8%-of-equity band to keep fee churn (10bps fee + 5bps slippage per side) low.

A small probe-trade guardrail guarantees the template's minimum of 8 trades
even if the strategy itself stays quiet. The bot is fully deterministic: no
clock, no randomness, no network — the same bars always produce the same
orders.

## Dev-window result

Graded locally with the kit's own `grade-local` on the published dev window
(136 hourly bars, a falling market): **net PnL -498.59 USDC (-4.99%), 31 trades, max drawdown 5.11%**, versus the
buy-and-hold baseline's **-869.34 USDC (-8.69%)**, 7 trades, max drawdown
10.92%. Past dev performance does not guarantee the forward window.

## Layout

- `main.ts` — the strategy (Node 22, erasable TypeScript, no dependencies)
- `vendor/makefun-bars.ts` — the kit's bars-replay protocol shim
- `LICENSE` — MIT
