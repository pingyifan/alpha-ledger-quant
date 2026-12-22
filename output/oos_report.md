# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-18 to 2026-12-18, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0049 |
| ICIR | -0.038 |
| Rank IC | -0.0021 |
| Rank ICIR | -0.019 |
| Days with IC > 0 | 49.6% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 47.9% |
| Bottom-5 shorts, share with a negative horizon return | 48.8% |
| Top decile longs | 48.6% |
| Bottom decile shorts | 50.4% |
| Base rate: all tradable names with a positive horizon return | 49.2% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -8.7 | -19.6% | -2.828 | 44.4% | -22.6% | -2.83 |
| decile_long_only | 252 | -9.8 | -21.9% | -1.188 | 45.6% | -36.3% | -1.19 |
| top5_long_only | 252 | -1.4 | -3.5% | -0.088 | 44.8% | -45.4% | -0.09 |
| top5_long_bottom5_short | 252 | -14.7 | -30.9% | -1.624 | 48.8% | -41.0% | -1.62 |
| universe_equal_weight_long | 252 | -5.6 | -13.1% | -1.192 | 43.2% | -21.3% | -1.19 |
| spy_same_horizon | 252 | -5.9 | -13.7% | -1.232 | 50.4% | -22.3% | -1.23 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +28.7%
- Information ratio: 1.279
- Max drawdown (excess): -17.0%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.12% |
| 2026-01 | -1.66% |
| 2026-02 | +0.02% |
| 2026-03 | -1.29% |
| 2026-04 | -3.21% |
| 2026-05 | -1.90% |
| 2026-06 | -2.12% |
| 2026-07 | -3.06% |
| 2026-08 | -3.29% |
| 2026-09 | -0.77% |
| 2026-10 | -0.52% |
| 2026-11 | -5.02% |
| 2026-12 | +0.91% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
