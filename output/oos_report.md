# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-16 to 2026-12-16, 251 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0019 |
| ICIR | -0.013 |
| Rank IC | 0.0017 |
| Rank ICIR | 0.013 |
| Days with IC > 0 | 49.6% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 47.8% |
| Bottom-5 shorts, share with a negative horizon return | 49.7% |
| Top decile longs | 48.3% |
| Bottom decile shorts | 50.8% |
| Base rate: all tradable names with a positive horizon return | 48.9% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 251 | -9.0 | -20.3% | -3.0 | 44.2% | -22.8% | -2.99 |
| decile_long_only | 251 | -12.0 | -26.1% | -1.455 | 44.2% | -35.8% | -1.45 |
| top5_long_only | 251 | -6.2 | -14.4% | -0.374 | 44.2% | -49.0% | -0.37 |
| top5_long_bottom5_short | 251 | -13.7 | -29.2% | -1.455 | 46.6% | -39.6% | -1.45 |
| universe_equal_weight_long | 251 | -6.8 | -15.7% | -1.462 | 42.2% | -21.3% | -1.46 |
| spy_same_horizon | 251 | -7.8 | -17.9% | -1.67 | 49.8% | -22.3% | -1.67 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +28.2%
- Information ratio: 1.332
- Max drawdown (excess): -15.4%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -0.20% |
| 2026-01 | -1.63% |
| 2026-02 | +0.05% |
| 2026-03 | -1.35% |
| 2026-04 | -2.87% |
| 2026-05 | -2.49% |
| 2026-06 | -1.87% |
| 2026-07 | -2.95% |
| 2026-08 | -2.98% |
| 2026-09 | -1.56% |
| 2026-10 | -0.53% |
| 2026-11 | -4.99% |
| 2026-12 | +0.82% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
