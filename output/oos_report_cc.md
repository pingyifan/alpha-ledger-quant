# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-11-28 to 2026-11-30, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0230 |
| ICIR | 0.102 |
| Rank IC | 0.0188 |
| Rank ICIR | 0.096 |
| Days with IC > 0 | 58.7% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 52.0% |
| Bottom-5 shorts, share with a negative horizon return | 49.0% |
| Top decile longs | 50.8% |
| Bottom decile shorts | 49.4% |
| Base rate: all tradable names with a positive horizon return | 50.7% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +0.8 | +2.0% | 0.115 | 52.0% | -16.1% | 0.11 |
| decile_long_only | 252 | +10.1 | +29.0% | 0.744 | 54.0% | -28.3% | 0.74 |
| top5_long_only | 252 | +28.3 | +103.7% | 1.152 | 53.2% | -40.0% | 1.15 |
| top5_long_bottom5_short | 252 | +9.0 | +25.4% | 0.712 | 50.0% | -22.8% | 0.71 |
| universe_equal_weight_long | 252 | +3.4 | +8.9% | 0.616 | 51.2% | -10.7% | 0.62 |
| spy_same_horizon | 252 | +0.2 | +0.6% | 0.039 | 49.6% | -13.6% | 0.04 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +27.2%
- Information ratio: 0.828
- Max drawdown (excess): -28.2%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-11 | +0.51% |
| 2025-12 | +2.00% |
| 2026-01 | -0.12% |
| 2026-02 | -1.00% |
| 2026-03 | +1.22% |
| 2026-04 | +2.73% |
| 2026-05 | +4.31% |
| 2026-06 | -5.38% |
| 2026-07 | +1.60% |
| 2026-08 | -2.28% |
| 2026-09 | +2.68% |
| 2026-10 | -5.94% |
| 2026-11 | +0.75% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
