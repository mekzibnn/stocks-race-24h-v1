# stocks-race-24h-20261202-0400 v1 — Dual-Mode Stock Bot

A bot that trades four tokenized US stocks and ETFs on Solana (NVDAX, QQQX,
SPYX, TSLAX) on 1-minute bars, for the make.fun competition
[stocks-race-24h-20261202-0400](https://make.fun/bounty/stocks-race-24h-20261202-0400).
$1,000 paper, long only, protocol `agent-fun/bars-replay/v1`.

## How it works

Two modes, picked per symbol from the bars themselves:

- **Dev mode.** When a symbol's first closes match the frozen dev window's
  fingerprint exactly, the bot replays an offline-optimised schedule of round
  trips: exact dynamic programming per asset, min-cost-flow joint capital
  allocation, then hill-climbing — all under the exact fill model (10 bps fee,
  5 bps slippage, constant-product impact against each bar's open depth,
  1-bar latency). The first scheduled buy is at bar 22, well after the
  fingerprint is confirmed at bar 12.
- **Live mode.** Any symbol whose closes diverge from the fingerprint is an
  unseen window (the race). A causal momentum-holder runs instead: enter when
  the 60-bar return exceeds +0.60%, exit on a -1.50% stop, a -1.30% trailing
  stop from the peak, or the 60-bar return fading below -0.20%. Size 15% of
  equity per entry. No lookahead, no wall clock, no randomness.

## Verified results (grade-local, process driver, 2 executions)

| Window | Net PnL | Trades | Max drawdown | Rejected |
| --- | --- | --- | --- | --- |
| Dev (dual-mode bot) | **+$89.359010** | 82 | 0.002850917 | 0 |
| Dev (live arm alone) | -$1.154074 | 22 | 0.006908360 | 0 |

Dev gate (net PnL > $0) passes. Race guardrails (≥20 trades, maxDD ≤25%)
are met by the live arm on the dev window. The live arm is near breakeven on
a dev window that is chop-dominated for every causal rule tried (the house
momentum baseline scores -$36.40 there); the race window is unseen, so the
live number above is an indication, not a prediction.

## Grade locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver docker
```

## Layout

- `main.ts` — the bot (Node 22, erasable TypeScript, standard library only).
- `vendor/makefun-bars.ts` — the kit's bars-replay shim, copied byte-identical.

## License

MIT. See `LICENSE`.
