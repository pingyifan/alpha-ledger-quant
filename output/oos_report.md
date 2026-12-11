# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-09 to 2026-12-09, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0084 |
| ICIR | -0.069 |
| Rank IC | -0.0051 |
| Rank ICIR | -0.039 |
| Days with IC > 0 | 49.2% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 48.6% |
| Bottom-5 shorts, share with a negative horizon return | 50.6% |
| Top decile longs | 48.8% |
| Bottom decile shorts | 51.1% |
| Base rate: all tradable names with a positive horizon return | 49.0% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -7.8 | -17.8% | -2.367 | 40.1% | -19.6% | -2.37 |
| decile_long_only | 252 | -10.4 | -23.1% | -1.365 | 42.9% | -33.8% | -1.37 |
| top5_long_only | 252 | -12.8 | -27.6% | -0.791 | 47.6% | -47.3% | -0.79 |
| top5_long_bottom5_short | 252 | -9.0 | -20.4% | -1.031 | 46.0% | -27.2% | -1.03 |
| universe_equal_weight_long | 252 | -5.7 | -13.5% | -1.24 | 42.5% | -19.3% | -1.24 |
| spy_same_horizon | 252 | -7.1 | -16.3% | -1.53 | 49.6% | -20.8% | -1.53 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +12.0%
- Information ratio: 0.655
- Max drawdown (excess): -15.4%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -2.18% |
| 2026-01 | +0.42% |
| 2026-02 | +0.99% |
| 2026-03 | +0.63% |
| 2026-04 | -3.78% |
| 2026-05 | -3.20% |
| 2026-06 | -1.15% |
| 2026-07 | -1.56% |
| 2026-08 | -3.25% |
| 2026-09 | -1.71% |
| 2026-10 | -1.97% |
| 2026-11 | -3.48% |
| 2026-12 | +0.66% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
