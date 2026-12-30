# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-26 to 2026-12-28, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0039 |
| ICIR | 0.030 |
| Rank IC | 0.0008 |
| Rank ICIR | 0.008 |
| Days with IC > 0 | 55.6% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 49.4% |
| Bottom-5 shorts, share with a negative horizon return | 47.1% |
| Top decile longs | 49.5% |
| Bottom decile shorts | 50.0% |
| Base rate: all tradable names with a positive horizon return | 49.2% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -3.9 | -9.4% | -1.296 | 47.2% | -13.0% | -1.3 |
| decile_long_only | 252 | -0.9 | -2.2% | -0.109 | 48.8% | -23.8% | -0.11 |
| top5_long_only | 252 | +8.5 | +23.9% | 0.526 | 49.6% | -41.3% | 0.53 |
| top5_long_bottom5_short | 252 | -12.8 | -27.5% | -1.359 | 49.6% | -41.8% | -1.36 |
| universe_equal_weight_long | 252 | -5.5 | -12.9% | -1.178 | 43.2% | -21.1% | -1.18 |
| spy_same_horizon | 252 | -6.0 | -14.0% | -1.253 | 50.0% | -22.3% | -1.25 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +22.2%
- Information ratio: 1.143
- Max drawdown (excess): -15.4%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -0.08% |
| 2026-01 | -0.34% |
| 2026-02 | +1.10% |
| 2026-03 | +0.72% |
| 2026-04 | -1.67% |
| 2026-05 | -0.65% |
| 2026-06 | -1.37% |
| 2026-07 | -1.78% |
| 2026-08 | -0.94% |
| 2026-09 | +0.03% |
| 2026-10 | -1.42% |
| 2026-11 | -4.67% |
| 2026-12 | +1.09% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
