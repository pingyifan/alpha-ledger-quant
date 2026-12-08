# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-03 to 2026-12-03, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0222 |
| ICIR | 0.100 |
| Rank IC | 0.0173 |
| Rank ICIR | 0.089 |
| Days with IC > 0 | 57.9% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 51.8% |
| Bottom-5 shorts, share with a negative horizon return | 50.7% |
| Top decile longs | 50.6% |
| Bottom decile shorts | 49.4% |
| Base rate: all tradable names with a positive horizon return | 50.6% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +0.7 | +1.9% | 0.109 | 53.2% | -15.3% | 0.11 |
| decile_long_only | 252 | +8.5 | +23.9% | 0.634 | 53.6% | -25.2% | 0.63 |
| top5_long_only | 252 | +30.5 | +115.5% | 1.23 | 54.4% | -36.4% | 1.23 |
| top5_long_bottom5_short | 252 | +21.0 | +69.5% | 1.644 | 54.0% | -18.2% | 1.64 |
| universe_equal_weight_long | 252 | +2.4 | +6.3% | 0.437 | 50.8% | -10.7% | 0.44 |
| spy_same_horizon | 252 | -1.1 | -2.6% | -0.175 | 48.4% | -13.6% | -0.17 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +36.2%
- Information ratio: 1.131
- Max drawdown (excess): -22.6%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +1.06% |
| 2026-01 | -0.69% |
| 2026-02 | -1.67% |
| 2026-03 | +0.88% |
| 2026-04 | +3.81% |
| 2026-05 | +4.10% |
| 2026-06 | -4.89% |
| 2026-07 | +1.36% |
| 2026-08 | -2.65% |
| 2026-09 | +2.71% |
| 2026-10 | -5.28% |
| 2026-11 | +1.62% |
| 2026-12 | +0.60% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
