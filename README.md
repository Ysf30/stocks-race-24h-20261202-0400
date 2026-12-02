# stocks-race-24h-20261202-0400 — momentum bot

A bot for [make.fun's "Race a tokenized stock trading bot live for 24 hours"](https://make.fun/bounty/stocks-race-24h-20261202-0400)
competition: it trades NVDAX and TSLAX (tokenized NVDA / TSLA) against USDC
on 1-minute on-chain bars, starting with 1,000 paper USDC, long only.

## Strategy

Selective 60-bar momentum rider, one position per symbol:

- **Enter** on a fresh crossing: when flat and the 60-bar log return crosses
  above its threshold (NVDAX +110 bps, TSLAX +50 bps), buy $500 (NVDAX) or
  $300 (TSLAX) in five near-equal legs.
- **Exit** when the trend dies: the 60-bar return falls below 0 bps, or the
  position has been held 120 bars. No take-profit, no stop-loss — on the dev
  window every TP/SL pair tried cuts the winners harder than it saves on
  the losers.
- QQQX and SPYX are not traded: their 60-bar moves are too small to clear
  the ~42 bps a full-size round trip costs.

Each filled leg counts as a trade, so one round trip is 10 trades and the
20-trade guardrail is met with two round trips.

## Dev-window result (kit grade-local, process driver)

- Net PnL **+$5.99** (gate: > $0) · 70 trades · 0 rejected · max drawdown
  1.12% · fees $5.41

## Files

- `main.py` — the bot (Python 3.13, stdlib + vendored SDK only)
- `vendor/makefun_bars.py` — the kit's `agent-fun/bars-replay/v1` shim,
  byte-identical to the kit SDK
- `.makefun/owner.json` — payout wallet claim
- `LICENSE` — MIT
