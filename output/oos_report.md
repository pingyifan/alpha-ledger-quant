# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-23 to 2026-12-23, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0009 |
| ICIR | -0.007 |
| Rank IC | -0.0028 |
| Rank ICIR | -0.025 |
| Days with IC > 0 | 50.0% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 48.3% |
| Bottom-5 shorts, share with a negative horizon return | 48.5% |
| Top decile longs | 49.3% |
| Bottom decile shorts | 49.9% |
| Base rate: all tradable names with a positive horizon return | 49.2% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -5.6 | -13.2% | -1.771 | 44.0% | -17.8% | -1.77 |
| decile_long_only | 252 | -4.7 | -11.1% | -0.568 | 47.2% | -32.2% | -0.57 |
| top5_long_only | 252 | -3.2 | -7.7% | -0.204 | 48.4% | -43.1% | -0.2 |
| top5_long_bottom5_short | 252 | -11.6 | -25.4% | -1.334 | 49.6% | -35.1% | -1.33 |
| universe_equal_weight_long | 252 | -5.5 | -12.9% | -1.177 | 43.6% | -21.2% | -1.18 |
| spy_same_horizon | 252 | -5.9 | -13.8% | -1.234 | 50.0% | -22.3% | -1.23 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +36.8%
- Information ratio: 1.605
- Max drawdown (excess): -15.9%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.07% |
| 2026-01 | +0.36% |
| 2026-02 | +1.11% |
| 2026-03 | +0.60% |
| 2026-04 | -0.95% |
| 2026-05 | -1.85% |
| 2026-06 | -2.12% |
| 2026-07 | -3.73% |
| 2026-08 | -2.26% |
| 2026-09 | -1.41% |
| 2026-10 | -0.29% |
| 2026-11 | -4.10% |
| 2026-12 | +0.32% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
