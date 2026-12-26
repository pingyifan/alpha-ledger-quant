# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-23 to 2026-12-23, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0099 |
| ICIR | -0.083 |
| Rank IC | -0.0040 |
| Rank ICIR | -0.038 |
| Days with IC > 0 | 50.0% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 47.4% |
| Bottom-5 shorts, share with a negative horizon return | 47.1% |
| Top decile longs | 49.1% |
| Bottom decile shorts | 50.4% |
| Base rate: all tradable names with a positive horizon return | 49.2% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -4.2 | -10.1% | -1.503 | 44.4% | -16.8% | -1.5 |
| decile_long_only | 252 | -4.5 | -10.8% | -0.627 | 47.2% | -28.9% | -0.63 |
| top5_long_only | 252 | -14.4 | -30.4% | -0.934 | 46.0% | -54.9% | -0.93 |
| top5_long_bottom5_short | 252 | -23.9 | -45.2% | -2.929 | 39.7% | -49.1% | -2.93 |
| universe_equal_weight_long | 252 | -5.4 | -12.8% | -1.164 | 43.2% | -21.1% | -1.16 |
| spy_same_horizon | 252 | -5.9 | -13.8% | -1.234 | 50.0% | -22.3% | -1.23 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +34.9%
- Information ratio: 1.311
- Max drawdown (excess): -15.7%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.29% |
| 2026-01 | +1.51% |
| 2026-02 | +2.42% |
| 2026-03 | -1.67% |
| 2026-04 | -2.64% |
| 2026-05 | -1.88% |
| 2026-06 | -0.78% |
| 2026-07 | -2.82% |
| 2026-08 | -0.75% |
| 2026-09 | +0.12% |
| 2026-10 | -0.91% |
| 2026-11 | -4.46% |
| 2026-12 | +0.97% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
