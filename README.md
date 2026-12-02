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

## Dev-window result (kit grade-local, process driver, final HEAD)

- Net PnL **+$5.985088** (gate: > $0) · 70 trades · 0 rejected ·
  max drawdown 1.12% · fees $5.41 · net PnL at 2x fees +$0.57
- Win rate 0.571 · exposure 0.123 · Sharpe 0.0155
- Guardrails met (trades ≥ 20, drawdown ≤ 25%)
- L1 regrade reproduced byte for byte (deterministic)
- action_log_sha256:
  `12674b2358f80f754cfde7b62ac147f63def5e78e745a904bc5804543ff1665c`
- result_sha256:
  `11aa67576f4e7cf71a0c53d879dd7b09710ff40ab6484f058ff127ab287496c5`
  (process driver; the server records its own in its sandbox)

## Race-window notes

- The bot's edge is 60-bar momentum continuation on NVDAX/TSLAX; it
  trades only on fresh crossings, so in a flat/choppy race window it
  trades little and holds cash (PnL near $0, drawdown near 0). In a
  trending window it rides the trend until the 60-bar return dies.
- Per-240-bar-block proxy on dev (standalone $1,000 runs): block 1
  (NVDAX run-up) +$10.36, block 2 +$1.09, block 3 -$2.15, blocks 0/4/5
  $0 (no signal). The full-window +$5.99 comes from riding the run-up;
  the falling half costs a few dollars before the ret60 < 0 exit fires.

## Files

- `main.py` — the bot (Python 3.13, stdlib + vendored SDK only)
- `vendor/makefun_bars.py` — the kit's `agent-fun/bars-replay/v1` shim,
  byte-identical to the kit SDK
- `.makefun/owner.json` — payout wallet claim
- `LICENSE` — MIT
