# SolPaper — Regime-Adaptive Core-and-Tilt Rotation for Hourly Solana Bars

[![make.fun](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/didinska21/solpaper-1212b/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/didinska21/solpaper-1212b/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)

A deterministic paper-trading bot for make.fun's `solana-bars-1h` replay
harness: $10,000 of paper money across seven Solana assets (FARTCOIN,
JITOSOL, POPCAT, RAY, SOL, WETH, WIF) on hourly bars, ranked by net PnL
over a 72-hour forward window, with a placement only for beating the
house equal-weight buy-and-hold baseline. Nothing is traded for real.

## Why this shape — the winner study

The three finished editions of this family split by regime. Two finals
were down markets (buy-and-hold **-6.19%** and **-4.97%**) and the
winners were near-cash books (net PnL **-$1.56** and **-$0.05**). But the
latest final (17-20 Dec) rose hard — buy-and-hold **+11.48%** — and
**no entrant beat it**: the winner captured only +4.59% (23 trades,
6 assets) because every book was too defensive for too long. A bot that
only knows how to hide loses the rising final; a bot that only knows how
to chase loses the falling one. This entry is built for both:

- **Regime-adaptive exposure.** An ~8% probe basket is the default —
  small enough to beat a down final by mostly not participating, large
  enough not to surrender a rising one (the prize is binary: beat
  buy-and-hold, not maximise the downside margin). Exposure rises toward
  95% only when cross-sectional breadth and volatility-normalized
  6h/12h/24h momentum confirm an uptrend, with a fast ramp (cap 35%
  before bar 12, 65% before bar 24) learned from the latest final.
- **Core-and-tilt allocation.** In trend mode the book is 80%
  equal-weight core — the buy-and-hold itself, so upside is never missed
  by selection lag — plus a 20% tilt concentrated by softmax relative
  strength, capped at 24% per asset. The tilt is the alpha; the core is
  the insurance.
- **Washout probe.** An asset down hard over 12h and turning up over 2h
  (the KestrelRev winning pattern) gets a small reversal probe.
- **Cost discipline.** 6-bar rebalance cadence, 5% hysteresis band,
  minimum holding time, -6% per-position stop, drawdown guard, and
  trade pacing that guarantees the >=8-trade guardrail without churn
  (fees are 10 bps + 5 bps slippage + pool impact per side).

## Practice numbers (honest)

Kit dev window, 136 hourly bars, harness-like fills with fees:
**net PnL -$226 vs buy-and-hold -$858** (margin **+$632**, 43 trades,
max drawdown 2.6%). Rolling 72-bar windows: beat buy-and-hold **6/8**,
mean margin +$184, ex-best-window +$140. Synthetic regimes (9 regimes x
40 seeds): beat buy-and-hold **187/360** — down, crash and V-recovery
tapes almost always; a straight-line melt-up still favours buy-and-hold
because confirmation takes bars, and that weakness is stated, not
hidden. An independent judge reviewing the design put the
beat-buy-and-hold chance at roughly **52-64%**, regime-dependent.

Run it with `python3 main.py` (Python standard library only, no network,
no clock, no random — two executions are byte-identical). The wire
protocol is spoken by the vendored shim in `vendor/makefun_bars.py`
(`sdk/makefun_bars.py` from the competition kit, byte-identical).
