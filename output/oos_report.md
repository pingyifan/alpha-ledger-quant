# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-17 to 2026-12-17, 251 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0038 |
| ICIR | -0.029 |
| Rank IC | -0.0014 |
| Rank ICIR | -0.011 |
| Days with IC > 0 | 52.0% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 48.4% |
| Bottom-5 shorts, share with a negative horizon return | 49.2% |
| Top decile longs | 48.3% |
| Bottom decile shorts | 50.4% |
| Base rate: all tradable names with a positive horizon return | 49.0% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 251 | -8.2 | -18.6% | -2.63 | 43.4% | -22.3% | -2.63 |
| decile_long_only | 251 | -10.7 | -23.7% | -1.309 | 45.4% | -35.3% | -1.31 |
| top5_long_only | 251 | -2.6 | -6.5% | -0.161 | 47.8% | -49.8% | -0.16 |
| top5_long_bottom5_short | 251 | -12.6 | -27.3% | -1.366 | 49.0% | -40.5% | -1.36 |
| universe_equal_weight_long | 251 | -6.2 | -14.3% | -1.316 | 42.6% | -21.3% | -1.31 |
| spy_same_horizon | 251 | -6.5 | -15.2% | -1.379 | 50.2% | -22.3% | -1.38 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +36.7%
- Information ratio: 1.633
- Max drawdown (excess): -16.9%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.03% |
| 2026-01 | -0.73% |
| 2026-02 | -0.76% |
| 2026-03 | -0.03% |
| 2026-04 | -3.37% |
| 2026-05 | -1.94% |
| 2026-06 | -1.89% |
| 2026-07 | -3.51% |
| 2026-08 | -2.36% |
| 2026-09 | -1.10% |
| 2026-10 | +0.05% |
| 2026-11 | -6.15% |
| 2026-12 | +1.31% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
