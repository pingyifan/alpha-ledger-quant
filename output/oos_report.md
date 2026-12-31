# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-29 to 2026-12-29, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0027 |
| ICIR | 0.018 |
| Rank IC | 0.0008 |
| Rank ICIR | 0.006 |
| Days with IC > 0 | 51.6% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 46.7% |
| Bottom-5 shorts, share with a negative horizon return | 47.9% |
| Top decile longs | 49.5% |
| Bottom decile shorts | 50.3% |
| Base rate: all tradable names with a positive horizon return | 49.1% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -4.2 | -10.1% | -1.151 | 47.2% | -17.6% | -1.15 |
| decile_long_only | 252 | -3.1 | -7.6% | -0.342 | 46.8% | -34.5% | -0.34 |
| top5_long_only | 252 | -0.9 | -2.2% | -0.057 | 47.2% | -48.8% | -0.06 |
| top5_long_bottom5_short | 252 | -12.9 | -27.7% | -1.41 | 48.4% | -43.0% | -1.41 |
| universe_equal_weight_long | 252 | -5.8 | -13.6% | -1.244 | 43.2% | -21.1% | -1.24 |
| spy_same_horizon | 252 | -6.3 | -14.8% | -1.33 | 49.6% | -22.3% | -1.33 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +32.5%
- Information ratio: 1.224
- Max drawdown (excess): -17.5%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.41% |
| 2026-01 | +0.24% |
| 2026-02 | +1.47% |
| 2026-03 | +1.06% |
| 2026-04 | -1.32% |
| 2026-05 | -0.82% |
| 2026-06 | -2.01% |
| 2026-07 | -3.31% |
| 2026-08 | -0.88% |
| 2026-09 | +0.30% |
| 2026-10 | -3.39% |
| 2026-11 | -4.80% |
| 2026-12 | +2.25% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
