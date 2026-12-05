# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-03 to 2026-12-03, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0035 |
| ICIR | -0.030 |
| Rank IC | 0.0014 |
| Rank ICIR | 0.011 |
| Days with IC > 0 | 49.6% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 48.7% |
| Bottom-5 shorts, share with a negative horizon return | 48.4% |
| Top decile longs | 49.3% |
| Bottom decile shorts | 50.5% |
| Base rate: all tradable names with a positive horizon return | 49.2% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -3.3 | -8.0% | -1.18 | 45.2% | -13.8% | -1.18 |
| decile_long_only | 252 | -4.3 | -10.3% | -0.535 | 48.0% | -32.5% | -0.53 |
| top5_long_only | 252 | -18.4 | -37.2% | -1.336 | 50.0% | -54.9% | -1.34 |
| top5_long_bottom5_short | 252 | -26.7 | -49.1% | -3.418 | 41.7% | -50.7% | -3.42 |
| universe_equal_weight_long | 252 | -4.8 | -11.3% | -1.047 | 43.2% | -19.4% | -1.05 |
| spy_same_horizon | 252 | -6.5 | -15.1% | -1.431 | 48.8% | -20.8% | -1.43 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +16.8%
- Information ratio: 0.787
- Max drawdown (excess): -19.7%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -1.98% |
| 2026-01 | -0.62% |
| 2026-02 | +1.19% |
| 2026-03 | +3.30% |
| 2026-04 | -0.47% |
| 2026-05 | +1.47% |
| 2026-06 | -1.55% |
| 2026-07 | -0.50% |
| 2026-08 | -2.49% |
| 2026-09 | -1.26% |
| 2026-10 | -2.24% |
| 2026-11 | -3.56% |
| 2026-12 | +0.31% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
