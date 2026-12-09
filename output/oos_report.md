# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-05 to 2026-12-07, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0056 |
| ICIR | -0.046 |
| Rank IC | -0.0021 |
| Rank ICIR | -0.017 |
| Days with IC > 0 | 51.6% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 48.6% |
| Bottom-5 shorts, share with a negative horizon return | 50.4% |
| Top decile longs | 49.6% |
| Bottom decile shorts | 51.0% |
| Base rate: all tradable names with a positive horizon return | 49.1% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -5.3 | -12.6% | -1.693 | 45.6% | -17.2% | -1.69 |
| decile_long_only | 252 | -6.2 | -14.6% | -0.881 | 44.4% | -28.9% | -0.88 |
| top5_long_only | 252 | -18.9 | -37.8% | -1.188 | 46.8% | -51.5% | -1.19 |
| top5_long_bottom5_short | 252 | -10.8 | -23.8% | -1.292 | 49.6% | -28.9% | -1.29 |
| universe_equal_weight_long | 252 | -5.4 | -12.8% | -1.187 | 42.1% | -19.3% | -1.19 |
| spy_same_horizon | 252 | -6.6 | -15.3% | -1.447 | 49.2% | -20.8% | -1.45 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +11.0%
- Information ratio: 0.522
- Max drawdown (excess): -14.7%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -1.64% |
| 2026-01 | +1.66% |
| 2026-02 | +3.27% |
| 2026-03 | -0.40% |
| 2026-04 | -3.51% |
| 2026-05 | -2.21% |
| 2026-06 | -0.42% |
| 2026-07 | -1.13% |
| 2026-08 | -2.96% |
| 2026-09 | -2.09% |
| 2026-10 | -1.10% |
| 2026-11 | -2.85% |
| 2026-12 | -0.12% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
