# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-12 to 2026-12-14, 251 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0069 |
| ICIR | -0.050 |
| Rank IC | -0.0039 |
| Rank ICIR | -0.032 |
| Days with IC > 0 | 50.8% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 47.3% |
| Bottom-5 shorts, share with a negative horizon return | 47.9% |
| Top decile longs | 48.6% |
| Bottom decile shorts | 50.6% |
| Base rate: all tradable names with a positive horizon return | 48.8% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 251 | -6.9 | -16.0% | -2.124 | 45.4% | -19.2% | -2.12 |
| decile_long_only | 251 | -8.4 | -19.1% | -0.967 | 44.6% | -34.0% | -0.96 |
| top5_long_only | 251 | -3.8 | -9.1% | -0.227 | 46.2% | -53.9% | -0.23 |
| top5_long_bottom5_short | 251 | -16.2 | -33.5% | -1.786 | 41.4% | -44.8% | -1.78 |
| universe_equal_weight_long | 251 | -6.9 | -16.0% | -1.5 | 41.8% | -19.8% | -1.5 |
| spy_same_horizon | 251 | -7.7 | -17.6% | -1.655 | 49.4% | -20.9% | -1.65 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +18.8%
- Information ratio: 0.778
- Max drawdown (excess): -22.7%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -1.32% |
| 2026-01 | -0.64% |
| 2026-02 | +1.41% |
| 2026-03 | +0.68% |
| 2026-04 | -1.18% |
| 2026-05 | -1.28% |
| 2026-06 | -3.05% |
| 2026-07 | -3.28% |
| 2026-08 | -2.81% |
| 2026-09 | +0.02% |
| 2026-10 | -1.55% |
| 2026-11 | -5.79% |
| 2026-12 | +1.54% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
