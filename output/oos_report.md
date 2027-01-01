# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-30 to 2026-12-30, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0041 |
| ICIR | 0.032 |
| Rank IC | 0.0001 |
| Rank ICIR | 0.001 |
| Days with IC > 0 | 54.8% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 49.1% |
| Bottom-5 shorts, share with a negative horizon return | 48.2% |
| Top decile longs | 49.4% |
| Bottom decile shorts | 50.4% |
| Base rate: all tradable names with a positive horizon return | 49.0% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -3.6 | -8.8% | -1.188 | 48.8% | -13.2% | -1.19 |
| decile_long_only | 252 | -1.7 | -4.2% | -0.205 | 50.4% | -24.6% | -0.21 |
| top5_long_only | 252 | +3.2 | +8.4% | 0.197 | 48.8% | -40.3% | 0.2 |
| top5_long_bottom5_short | 252 | -11.9 | -25.9% | -1.307 | 47.2% | -39.9% | -1.31 |
| universe_equal_weight_long | 252 | -5.9 | -13.9% | -1.265 | 43.2% | -21.1% | -1.27 |
| spy_same_horizon | 252 | -6.6 | -15.3% | -1.378 | 49.6% | -22.3% | -1.38 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +41.6%
- Information ratio: 2.057
- Max drawdown (excess): -11.4%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.21% |
| 2026-01 | +0.41% |
| 2026-02 | +0.80% |
| 2026-03 | +0.84% |
| 2026-04 | -1.74% |
| 2026-05 | -1.08% |
| 2026-06 | -1.38% |
| 2026-07 | -1.55% |
| 2026-08 | -0.71% |
| 2026-09 | +0.31% |
| 2026-10 | -1.90% |
| 2026-11 | -4.49% |
| 2026-12 | +0.99% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
