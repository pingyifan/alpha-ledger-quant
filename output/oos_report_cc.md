# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-04 to 2026-12-04, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0225 |
| ICIR | 0.101 |
| Rank IC | 0.0178 |
| Rank ICIR | 0.092 |
| Days with IC > 0 | 57.9% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 51.5% |
| Bottom-5 shorts, share with a negative horizon return | 49.8% |
| Top decile longs | 50.6% |
| Bottom decile shorts | 49.4% |
| Base rate: all tradable names with a positive horizon return | 50.5% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +0.0 | +0.1% | 0.005 | 51.2% | -15.9% | 0.01 |
| decile_long_only | 252 | +7.6 | +21.1% | 0.56 | 54.0% | -27.4% | 0.56 |
| top5_long_only | 252 | +29.9 | +112.4% | 1.246 | 52.8% | -36.5% | 1.25 |
| top5_long_bottom5_short | 252 | +19.4 | +63.0% | 1.598 | 54.8% | -17.3% | 1.6 |
| universe_equal_weight_long | 252 | +2.4 | +6.1% | 0.426 | 50.4% | -10.7% | 0.43 |
| spy_same_horizon | 252 | -0.9 | -2.4% | -0.158 | 48.4% | -13.6% | -0.16 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +29.9%
- Information ratio: 0.911
- Max drawdown (excess): -26.5%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +1.02% |
| 2026-01 | -0.99% |
| 2026-02 | -2.72% |
| 2026-03 | +0.82% |
| 2026-04 | +3.28% |
| 2026-05 | +5.34% |
| 2026-06 | -4.90% |
| 2026-07 | +1.24% |
| 2026-08 | -2.19% |
| 2026-09 | +2.46% |
| 2026-10 | -5.87% |
| 2026-11 | +0.85% |
| 2026-12 | +0.91% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
