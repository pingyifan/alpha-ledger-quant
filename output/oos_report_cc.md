# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-11 to 2026-12-11, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0241 |
| ICIR | 0.108 |
| Rank IC | 0.0158 |
| Rank ICIR | 0.081 |
| Days with IC > 0 | 57.9% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 52.1% |
| Bottom-5 shorts, share with a negative horizon return | 51.7% |
| Top decile longs | 50.4% |
| Bottom decile shorts | 49.7% |
| Base rate: all tradable names with a positive horizon return | 50.1% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +0.9 | +2.3% | 0.136 | 53.2% | -15.1% | 0.14 |
| decile_long_only | 252 | +7.7 | +21.3% | 0.57 | 54.0% | -26.7% | 0.57 |
| top5_long_only | 252 | +40.8 | +179.0% | 1.668 | 55.2% | -31.2% | 1.67 |
| top5_long_bottom5_short | 252 | +22.2 | +75.1% | 1.756 | 50.4% | -15.2% | 1.76 |
| universe_equal_weight_long | 252 | +0.3 | +0.9% | 0.062 | 50.0% | -10.6% | 0.06 |
| spy_same_horizon | 252 | -2.4 | -5.9% | -0.392 | 48.4% | -13.6% | -0.39 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +39.1%
- Information ratio: 1.173
- Max drawdown (excess): -26.4%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.84% |
| 2026-01 | -0.50% |
| 2026-02 | -1.68% |
| 2026-03 | +0.95% |
| 2026-04 | +3.45% |
| 2026-05 | +5.11% |
| 2026-06 | -4.66% |
| 2026-07 | +2.16% |
| 2026-08 | -1.28% |
| 2026-09 | +2.12% |
| 2026-10 | -6.27% |
| 2026-11 | +0.52% |
| 2026-12 | +0.68% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
