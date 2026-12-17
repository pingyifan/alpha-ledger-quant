# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-15 to 2026-12-15, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0009 |
| ICIR | 0.007 |
| Rank IC | -0.0026 |
| Rank ICIR | -0.023 |
| Days with IC > 0 | 50.0% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 49.0% |
| Bottom-5 shorts, share with a negative horizon return | 47.9% |
| Top decile longs | 49.4% |
| Bottom decile shorts | 50.5% |
| Base rate: all tradable names with a positive horizon return | 48.8% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -3.6 | -8.8% | -1.101 | 45.6% | -15.5% | -1.1 |
| decile_long_only | 252 | -3.1 | -7.4% | -0.364 | 47.2% | -29.1% | -0.36 |
| top5_long_only | 252 | -8.9 | -20.1% | -0.583 | 47.6% | -50.2% | -0.58 |
| top5_long_bottom5_short | 252 | -16.9 | -34.7% | -1.929 | 43.6% | -40.9% | -1.93 |
| universe_equal_weight_long | 252 | -7.0 | -16.3% | -1.516 | 42.5% | -21.3% | -1.52 |
| spy_same_horizon | 252 | -7.8 | -17.9% | -1.675 | 49.6% | -22.3% | -1.67 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +27.3%
- Information ratio: 1.202
- Max drawdown (excess): -15.6%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -0.37% |
| 2026-01 | +0.15% |
| 2026-02 | +0.07% |
| 2026-03 | +3.01% |
| 2026-04 | -1.70% |
| 2026-05 | -1.74% |
| 2026-06 | -0.63% |
| 2026-07 | -3.18% |
| 2026-08 | -0.78% |
| 2026-09 | -1.44% |
| 2026-10 | -0.45% |
| 2026-11 | -4.19% |
| 2026-12 | +1.96% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
