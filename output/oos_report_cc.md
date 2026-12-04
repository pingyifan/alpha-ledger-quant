# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-01 to 2026-12-01, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0208 |
| ICIR | 0.092 |
| Rank IC | 0.0185 |
| Rank ICIR | 0.095 |
| Days with IC > 0 | 56.8% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 52.1% |
| Bottom-5 shorts, share with a negative horizon return | 49.0% |
| Top decile longs | 50.7% |
| Bottom decile shorts | 49.3% |
| Base rate: all tradable names with a positive horizon return | 50.8% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -0.2 | -0.6% | -0.032 | 52.8% | -17.6% | -0.03 |
| decile_long_only | 252 | +8.4 | +23.6% | 0.611 | 54.0% | -30.2% | 0.61 |
| top5_long_only | 252 | +36.3 | +149.2% | 1.489 | 54.8% | -33.1% | 1.49 |
| top5_long_bottom5_short | 252 | +12.6 | +37.3% | 1.007 | 52.8% | -19.0% | 1.01 |
| universe_equal_weight_long | 252 | +3.5 | +9.2% | 0.633 | 51.6% | -10.7% | 0.63 |
| spy_same_horizon | 252 | +0.1 | +0.2% | 0.016 | 49.2% | -13.6% | 0.02 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +35.4%
- Information ratio: 1.076
- Max drawdown (excess): -23.4%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +1.59% |
| 2026-01 | +0.69% |
| 2026-02 | -0.92% |
| 2026-03 | +0.80% |
| 2026-04 | +3.27% |
| 2026-05 | +3.99% |
| 2026-06 | -5.53% |
| 2026-07 | +0.86% |
| 2026-08 | -2.71% |
| 2026-09 | +2.88% |
| 2026-10 | -6.29% |
| 2026-11 | +1.18% |
| 2026-12 | -1.29% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
