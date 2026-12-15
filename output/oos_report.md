# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-12 to 2026-12-14, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0006 |
| ICIR | -0.005 |
| Rank IC | -0.0028 |
| Rank ICIR | -0.024 |
| Days with IC > 0 | 53.2% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 48.7% |
| Bottom-5 shorts, share with a negative horizon return | 50.5% |
| Top decile longs | 49.0% |
| Bottom decile shorts | 50.9% |
| Base rate: all tradable names with a positive horizon return | 48.7% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -4.6 | -10.9% | -1.389 | 45.2% | -15.3% | -1.39 |
| decile_long_only | 252 | -5.7 | -13.4% | -0.677 | 47.2% | -30.3% | -0.68 |
| top5_long_only | 252 | -14.5 | -30.6% | -0.982 | 50.0% | -44.6% | -0.98 |
| top5_long_bottom5_short | 252 | -11.3 | -24.8% | -1.225 | 47.2% | -34.2% | -1.22 |
| universe_equal_weight_long | 252 | -7.2 | -16.6% | -1.568 | 41.3% | -20.5% | -1.57 |
| spy_same_horizon | 252 | -8.1 | -18.4% | -1.734 | 49.2% | -21.7% | -1.73 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +36.9%
- Information ratio: 1.755
- Max drawdown (excess): -11.7%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -2.06% |
| 2026-01 | +0.81% |
| 2026-02 | +0.27% |
| 2026-03 | -0.19% |
| 2026-04 | -2.78% |
| 2026-05 | +0.90% |
| 2026-06 | +0.15% |
| 2026-07 | -2.72% |
| 2026-08 | -2.32% |
| 2026-09 | -0.76% |
| 2026-10 | +0.29% |
| 2026-11 | -4.18% |
| 2026-12 | +0.88% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
