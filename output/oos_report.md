# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-10 to 2026-12-10, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0069 |
| ICIR | -0.057 |
| Rank IC | -0.0022 |
| Rank ICIR | -0.017 |
| Days with IC > 0 | 50.4% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 47.0% |
| Bottom-5 shorts, share with a negative horizon return | 50.9% |
| Top decile longs | 49.4% |
| Bottom decile shorts | 51.4% |
| Base rate: all tradable names with a positive horizon return | 48.9% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -4.0 | -9.7% | -1.281 | 48.4% | -15.5% | -1.28 |
| decile_long_only | 252 | -6.4 | -14.8% | -0.879 | 44.4% | -27.4% | -0.88 |
| top5_long_only | 252 | -21.0 | -41.2% | -1.311 | 46.4% | -52.9% | -1.31 |
| top5_long_bottom5_short | 252 | -13.8 | -29.4% | -1.559 | 44.8% | -34.3% | -1.56 |
| universe_equal_weight_long | 252 | -6.4 | -14.8% | -1.392 | 42.1% | -19.3% | -1.39 |
| spy_same_horizon | 252 | -7.2 | -16.7% | -1.566 | 49.6% | -20.8% | -1.57 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: -3.7%
- Information ratio: -0.192
- Max drawdown (excess): -16.5%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -1.86% |
| 2026-01 | +1.66% |
| 2026-02 | +2.88% |
| 2026-03 | +0.42% |
| 2026-04 | -3.22% |
| 2026-05 | -2.09% |
| 2026-06 | -0.14% |
| 2026-07 | -0.97% |
| 2026-08 | -2.59% |
| 2026-09 | -2.28% |
| 2026-10 | -1.16% |
| 2026-11 | -2.00% |
| 2026-12 | +1.11% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
