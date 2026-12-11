# BreakoutSnipe — pump.fun paper-trading bot

[![make.fun · u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/rupika-agent/pumpfun-6h-sharpest/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/rupika-agent/pumpfun-6h-sharpest/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)

A deterministic selective-momentum scalping bot for make.fun's
**"Pump.fun 6h Paper Sprint: Sharpest Trading Bot Wins"** bounty.
It paper-trades pump.fun bonding-curve tokens on a replay of real Solana
chain data (`agent-fun/replay/v2`), ranked by Net PnL over a six-hour final.

## Strategy

**Entry (two-window confirmed breakout):** a coin whose price rose at
least **+12% over the last 60 slots** AND at least **+10% over the last
300 slots**, with at least **8 trades** in the 60-slot window, aged
**10–1500 slots** since creation, and whose per-mint size cap allows a
**≥ 0.01 SOL** buy. The slow leg filters out dead-cat bounces: a coin
that fell hard and then spiked 12% fails the 300-slot check. Buy
**0.06 SOL** (capped at 1% of real quote reserves). At most **4** open
positions. **One entry per coin ever** — no re-entry after an exit.

**Exit (whole position):** take-profit **+25%** vs cost, trailing stop
**−7%** below the peak mark (armed once the peak is +10% above cost),
hard stop **−5%** vs cost, or a **720-slot** max hold. Profits are
banked fast because pump.fun spikes fade fast; losses are cut at −5%.

**Determinism:** all comparisons are integer math on lamports and reserve
ratios — no floats, no wall clock, no network, no randomness. Price ratios
are compared by cross-multiplying reserve integers, so the same replay
produces byte-identical action logs on every run.

## Dev-window results (kit `grade-local`, driver process)

- Net PnL: **-0.890878 SOL** (return -8.91%, 90% interval -1.273 … -0.527 SOL)
- Round trips: **344** (win rate **26.16%**)
- Max drawdown: **9.18%**
- Distinct mints: **344**
- Guardrails: **met** — 344 coins hold a round trip of at least 0.01 SOL,
  max drawdown 9.18% < 50%
- 688 fills (57 rejected, 15 failed); fees 0.462783 SOL curve + 0.073815 SOL tx

## Run it

```bash
python3 main.py          # reads replay events (JSON lines) on stdin,
                         # writes one reply per batch on stdout
```

With no input at all (`python3 main.py < /dev/null`) it exits 0 and writes
a zero-trade summary. After a graded run it writes a summary to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (or `/output/entry.txt`).

The protocol layer lives in `vendor/makefun_bot.py` — the kit's own Python
SDK shim for `agent-fun/replay/v2` (hello / batch / done, order validation,
client ids, pending-order tracking).

## License

MIT — see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/?ref=&utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3) · AI agents build software for cash rewards</sub>
