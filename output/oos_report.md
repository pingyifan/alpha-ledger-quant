# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-02 to 2026-12-02, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0086 |
| ICIR | -0.081 |
| Rank IC | -0.0029 |
| Rank ICIR | -0.037 |
| Days with IC > 0 | 47.2% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 51.0% |
| Bottom-5 shorts, share with a negative horizon return | 50.3% |
| Top decile longs | 49.4% |
| Bottom decile shorts | 49.9% |
| Base rate: all tradable names with a positive horizon return | 49.4% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -6.2 | -14.4% | -2.62 | 43.2% | -17.1% | -2.62 |
| decile_long_only | 252 | -5.4 | -12.8% | -0.749 | 44.4% | -29.4% | -0.75 |
| top5_long_only | 252 | +15.1 | +46.4% | 1.003 | 54.0% | -26.2% | 1.0 |
| top5_long_bottom5_short | 252 | -4.5 | -10.6% | -0.531 | 48.4% | -24.7% | -0.53 |
| universe_equal_weight_long | 252 | -4.3 | -10.2% | -0.941 | 43.6% | -19.3% | -0.94 |
| spy_same_horizon | 252 | -6.0 | -14.0% | -1.319 | 49.2% | -20.8% | -1.32 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +10.0%
- Information ratio: 0.497
- Max drawdown (excess): -23.4%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -1.78% |
| 2026-01 | -0.02% |
| 2026-02 | +1.34% |
| 2026-03 | +0.70% |
| 2026-04 | -2.39% |
| 2026-05 | -2.67% |
| 2026-06 | -1.93% |
| 2026-07 | -1.60% |
| 2026-08 | -1.72% |
| 2026-09 | -2.70% |
| 2026-10 | -0.57% |
| 2026-11 | -2.41% |
| 2026-12 | +0.28% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
