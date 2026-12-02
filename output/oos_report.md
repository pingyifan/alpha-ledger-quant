# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-01 to 2026-12-01, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0115 |
| ICIR | -0.092 |
| Rank IC | -0.0061 |
| Rank ICIR | -0.046 |
| Days with IC > 0 | 45.2% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 47.6% |
| Bottom-5 shorts, share with a negative horizon return | 48.6% |
| Top decile longs | 48.5% |
| Bottom decile shorts | 49.6% |
| Base rate: all tradable names with a positive horizon return | 49.2% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -8.9 | -20.2% | -3.032 | 39.7% | -22.1% | -3.03 |
| decile_long_only | 252 | -8.3 | -18.9% | -1.092 | 45.6% | -32.8% | -1.09 |
| top5_long_only | 252 | -11.8 | -25.7% | -0.765 | 47.2% | -45.3% | -0.77 |
| top5_long_bottom5_short | 252 | -24.9 | -46.7% | -2.925 | 42.9% | -49.4% | -2.93 |
| universe_equal_weight_long | 252 | -4.8 | -11.4% | -1.059 | 43.2% | -19.3% | -1.06 |
| spy_same_horizon | 252 | -6.3 | -14.6% | -1.382 | 48.8% | -20.8% | -1.38 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +42.9%
- Information ratio: 1.837
- Max drawdown (excess): -13.7%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -3.31% |
| 2026-01 | -1.14% |
| 2026-02 | +0.76% |
| 2026-03 | +1.26% |
| 2026-04 | -1.44% |
| 2026-05 | -1.61% |
| 2026-06 | -2.41% |
| 2026-07 | -3.26% |
| 2026-08 | -2.58% |
| 2026-09 | -1.70% |
| 2026-10 | -0.76% |
| 2026-11 | -6.24% |
| 2026-12 | +0.09% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
