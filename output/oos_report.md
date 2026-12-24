# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-22 to 2026-12-22, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0032 |
| ICIR | 0.024 |
| Rank IC | 0.0033 |
| Rank ICIR | 0.026 |
| Days with IC > 0 | 50.4% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 48.3% |
| Bottom-5 shorts, share with a negative horizon return | 50.1% |
| Top decile longs | 49.5% |
| Bottom decile shorts | 50.8% |
| Base rate: all tradable names with a positive horizon return | 49.1% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -3.7 | -8.9% | -1.151 | 47.6% | -16.9% | -1.15 |
| decile_long_only | 252 | -3.4 | -8.2% | -0.398 | 46.8% | -33.1% | -0.4 |
| top5_long_only | 252 | -13.6 | -29.0% | -0.906 | 47.6% | -55.8% | -0.91 |
| top5_long_bottom5_short | 252 | -17.1 | -35.0% | -1.926 | 44.4% | -44.9% | -1.93 |
| universe_equal_weight_long | 252 | -5.7 | -13.4% | -1.228 | 44.0% | -21.1% | -1.23 |
| spy_same_horizon | 252 | -5.8 | -13.7% | -1.226 | 50.0% | -22.3% | -1.23 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +21.7%
- Information ratio: 0.85
- Max drawdown (excess): -14.6%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.05% |
| 2026-01 | -0.03% |
| 2026-02 | +1.50% |
| 2026-03 | +0.31% |
| 2026-04 | +0.51% |
| 2026-05 | -0.39% |
| 2026-06 | -0.97% |
| 2026-07 | -3.37% |
| 2026-08 | -2.18% |
| 2026-09 | -0.77% |
| 2026-10 | -1.98% |
| 2026-11 | -4.24% |
| 2026-12 | +2.09% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
