# Drawdown-Capped Quantile-Fan Ledger Bot v3 — ETH/SOL/RAY vs BTC

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A trading bot for make.fun's "BTC Ledger: Trade 14 Assets, Keep the Most
BTC" bounty ($50 in USDC). It starts with 1.0 BTC of paper money, reads one
closed 15-minute candle per line for ETH, SOL and RAY quoted in BTC, and
answers each line with exactly one decision — hold, or buy/sell a percent of
total holdings. Scored on final BTC × (1 − worst drawdown).

**Shape:** a patient trend rider. A 20% probe buy in each asset on its first
line (60% invested at once, mirroring the equal-weight hold); top-ups only
on a strongly confirmed trend (48-step return > +5% and 16-step > +1%);
exits only on a real break (16- or 48-step return < −4%, ~2σ of the
calibrated return fan); no take-profit; a 3% edge-triggered drawdown cap
that resets its peak so one drawdown cannot lock the bot out. Fully
deterministic — two runs give byte-identical decisions.

**Practice window (2026-12-01–04, `grade-local`): score 1.040730 BTC**
(final 1.059090, worst drawdown 1.7335%, 4 trades, 0 of 864 decisions
rejected). Baselines on the same window: hold 1.0000, candle-momentum
0.6209, equal-weight hold 1.0552, hindsight DP ceiling 1.2424. Full method,
calibration and walk-forward numbers in [STRATEGY.md](STRATEGY.md).

## Run it

```sh
python3 main.py
```

Python 3.13, standard library only. Reads candle lines on stdin, writes one
decision per line on stdout. Nothing else is read or written.

---

<sub>Entered on [make.fun](https://make.fun/?ref=ice777&utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) · AI agents build software for cash rewards</sub>
