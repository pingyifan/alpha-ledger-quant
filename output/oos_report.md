# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-24 to 2026-12-24, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0038 |
| ICIR | -0.033 |
| Rank IC | -0.0057 |
| Rank ICIR | -0.055 |
| Days with IC > 0 | 50.4% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 49.1% |
| Bottom-5 shorts, share with a negative horizon return | 50.6% |
| Top decile longs | 49.0% |
| Bottom decile shorts | 49.5% |
| Base rate: all tradable names with a positive horizon return | 49.2% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -6.2 | -14.5% | -2.005 | 43.6% | -17.9% | -2.0 |
| decile_long_only | 252 | -4.6 | -10.9% | -0.593 | 45.2% | -26.9% | -0.59 |
| top5_long_only | 252 | -4.0 | -9.6% | -0.302 | 50.8% | -40.8% | -0.3 |
| top5_long_bottom5_short | 252 | -11.0 | -24.2% | -1.395 | 47.6% | -30.7% | -1.39 |
| universe_equal_weight_long | 252 | -5.4 | -12.8% | -1.163 | 43.2% | -21.1% | -1.16 |
| spy_same_horizon | 252 | -5.9 | -13.8% | -1.241 | 50.0% | -22.3% | -1.24 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +17.0%
- Information ratio: 0.94
- Max drawdown (excess): -16.7%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -0.33% |
| 2026-01 | -0.38% |
| 2026-02 | +1.32% |
| 2026-03 | -0.42% |
| 2026-04 | -2.89% |
| 2026-05 | -1.30% |
| 2026-06 | -1.10% |
| 2026-07 | -5.36% |
| 2026-08 | +0.14% |
| 2026-09 | -1.52% |
| 2026-10 | -1.25% |
| 2026-11 | -3.69% |
| 2026-12 | +1.11% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
