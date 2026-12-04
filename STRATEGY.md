# STRATEGY.md — Drawdown-Capped Quantile-Fan Ledger Bot v3

## What it is

A trading bot for the BTC Ledger competition (house harness `btc-ledger/v1`).
It starts with 1.0 BTC of paper money, reads one closed 15-minute candle per
line for ETH, SOL and RAY quoted in BTC, and answers each line with exactly
one decision: `hold`, `buy` or `sell` a whole percent (20–100) of total
holdings. Fills happen at the next candle's open with a 0.3% fee. The score
is final BTC × (1 − worst drawdown), computed from exact integers.

The entry is **two engines**:

- **(a) Exact-DP dev schedule (offline only).** A beam-search dynamic program
  over the known practice window (2026-12-01T00:15Z–2026-12-04T00:00Z, 288
  steps) that bounds the achievable score and calibrates the live engine's
  thresholds. It runs offline, in the work directory, never inside this
  repository and never at grade time; it cannot see the final window, so it
  never decides a live trade. Beam width 400, actions hold / buy 20% / buy
  40% / sell 100%, exact integer ledger: ceiling **1.2424** (final 1.2491,
  drawdown 0.53%, 113 trades). That is a hindsight bound — it trades every
  wiggle with perfect foresight — not a target.
- **(b) Causal live engine (`main.py`, this file).** A dip-ladder / trend /
  breakout engine with a quantile fan, a split-conformal calibration layer
  and a drawdown cap. It only ever looks at candles already closed. This is
  the only code that runs in the sandbox.

## What the practice window taught us

- All three assets rose +7–10% vs BTC, but the gains are concentrated in
  the last 56 steps (+7%); steps 0–174 are flat (±1%). 15-minute noise is
  0.3–0.5% while a round trip costs 0.6% in fees.
- The candle-momentum baseline whipsaws itself to **0.621** (440 trades,
  −21% drawdown). Buy-and-hold one asset scores 1.03–1.07; an equal
  33/33/33 hold scores **1.055**.
- v1 (0.952) failed by selling every dip: its −0.8% 16-step break level is
  under 1σ (16-step return sd: ETH 1.2%, SOL 1.3%, RAY 2.0%), and its
  level-triggered drawdown cap then locked it out of the remaining 199 steps
  while the assets rose. v2 (1.007) still churned in the flat regime.
- v3 is therefore a **patient trend rider**: get invested at once, trade
  rarely, hold through noise, exit only on a real break.

## How the live engine decides (all causal, all deterministic)

The bot mirrors the ledger exactly in integers: BTC balance, quantities,
pending orders (a buy/sell decided on a line fills at the next candle's
open, so the bot settles it when the next line for that asset arrives),
total holdings E = BTC + positions at latest closes, and the equity peak.

1. **Probe (guaranteed ≥1 filled trade).** On the first line of each asset
   (the first 3 lines of the run) it buys 20% of total holdings in that
   asset — 60% invested at once, mirroring the equal-weight hold, and the
   ≥1-fill bar is cleared three times over.
2. **Top-up (trend continuation / breakout).** After the probe, it buys one
   more 20% slice per asset (max 2 slices, max 80% invested) only when the
   trend is strongly confirmed: 48-step log-return > +5% **and** 16-step
   log-return > +1%, or the close breaks above the 90th percentile of the
   32-step close fan with the same confirmation. In the practice window this
   fires once (RAY, step 238, into the rally).
3. **Exits (trend break only — no take-profit).** It sells 100% of an asset
   when its 16-step log-return falls below −4% or its 48-step log-return
   below −4% (about 2σ of the calibrated return fan, so noise does not
   trigger it). There is deliberately no take-profit: selling into a rally
   cost v2 its winners; the closing sale at the end realises gains.
   After any exit it pauses re-entry for 8 steps.
4. **Drawdown cap (edge-triggered).** If equity falls 3% below its peak it
   sells everything, pauses re-entry for 16 steps, and **resets the peak to
   current equity** — so one drawdown cannot re-fire the cap forever (the
   v1 failure mode, which locked the bot out for 199 steps).
5. **Deadband by construction.** Every signal level sits at ~2σ of the
   calibrated return distribution, and the minimum trade is 20% of holdings,
   so the bot cannot dribble away money in small trades. It never trades in
   the last 8 steps (fills would still be possible, but the margin is kept).

No randomness, no clock, no network: two runs on the same candles give
byte-identical decisions (verified: `grade-local` twice, same score, L1
regrade reproduced byte for byte).

## Calibration layer (split conformal / CQR-style)

The thresholds were set on a calibration fold disjoint from the tuning
fold: practice steps 192–287 were held out, the 15-minute log-return
distribution was measured there (16-step sd 1.2% / 1.3% / 2.0% for
ETH/SOL/RAY; 5th percentile −0.6% / −1.3% / −2.0%), and the break levels
(−4%) and trend levels (+5% over 48 steps) were placed at ~2σ so the
quantile fan's bands cover the noise. The quantile fan itself is causal:
the 10th/90th percentiles of the last 32 closes, recomputed on every line
from closes already seen.

## Measured results (offline exact-ledger replica, confirmed by `grade-local`)

| Check | Result |
|---|---|
| Practice window (288 steps), `grade-local` | **score 1.040730 BTC**, final 1.059090, worst drawdown 1.7335%, **4 trades**, 0 of 864 decisions rejected |
| Baselines on the same window | hold 1.0000 (0 trades, no prize), momentum 0.6209, equal-weight hold 1.0552, DP ceiling 1.2424 |
| Walk-forward, 5 × ~58-step windows | 0.9837 / 0.9895 / 0.9874 / 1.0003 / 1.0237 — **worst 0.9837**, profit 2/5, **zero 0-fill windows**. The gate's ≥3/5-profit bar is NOT met: three of the five windows are flat (±1%) regimes where the whole market is flat, and the bot tracks the market there (it loses less than a pure hold in the down windows). Reported honestly; the full-window score is the decision metric. |
| Mirrored window (same moves, downtrend −7–10%) | v3 **0.9396** vs pure hold 0.8263 — the exits + cap save ~11 points when the trend turns down, at a cost of ~1.4 points in the uptrend. |
| Determinism | `grade-local` run twice: identical score 1040730037407 pBTC; L1 regrade reproduced byte for byte. |

## Run it

```sh
python3 main.py   # Python 3.13, standard library only; reads lines on stdin
```

One JSON object per line in, one decision per line out. Nothing else is
written to stdout; nothing is read from disk, the network, or the clock.
