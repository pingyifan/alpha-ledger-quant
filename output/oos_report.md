# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-30 to 2026-12-30, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0045 |
| ICIR | 0.036 |
| Rank IC | 0.0011 |
| Rank ICIR | 0.011 |
| Days with IC > 0 | 54.0% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 48.6% |
| Bottom-5 shorts, share with a negative horizon return | 48.6% |
| Top decile longs | 49.4% |
| Bottom decile shorts | 50.4% |
| Base rate: all tradable names with a positive horizon return | 49.0% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -3.7 | -8.9% | -1.226 | 46.8% | -12.8% | -1.23 |
| decile_long_only | 252 | -2.1 | -5.2% | -0.26 | 49.2% | -25.2% | -0.26 |
| top5_long_only | 252 | +1.7 | +4.3% | 0.103 | 49.2% | -44.9% | 0.1 |
| top5_long_bottom5_short | 252 | -12.9 | -27.7% | -1.405 | 47.2% | -41.1% | -1.4 |
| universe_equal_weight_long | 252 | -5.9 | -13.9% | -1.265 | 43.2% | -21.1% | -1.27 |
| spy_same_horizon | 252 | -6.6 | -15.3% | -1.378 | 49.6% | -22.3% | -1.38 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +40.3%
- Information ratio: 1.922
- Max drawdown (excess): -11.5%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.03% |
| 2026-01 | -0.19% |
| 2026-02 | +1.19% |
| 2026-03 | +1.15% |
| 2026-04 | -1.65% |
| 2026-05 | -0.40% |
| 2026-06 | -1.45% |
| 2026-07 | -1.69% |
| 2026-08 | -0.82% |
| 2026-09 | +0.08% |
| 2026-10 | -1.73% |
| 2026-11 | -4.42% |
| 2026-12 | +0.48% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
