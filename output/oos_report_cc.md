# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-08 to 2026-12-08, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0220 |
| ICIR | 0.098 |
| Rank IC | 0.0164 |
| Rank ICIR | 0.084 |
| Days with IC > 0 | 57.1% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 51.7% |
| Bottom-5 shorts, share with a negative horizon return | 50.9% |
| Top decile longs | 50.5% |
| Bottom decile shorts | 49.6% |
| Base rate: all tradable names with a positive horizon return | 50.5% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +1.4 | +3.5% | 0.201 | 51.6% | -14.9% | 0.2 |
| decile_long_only | 252 | +7.6 | +21.1% | 0.559 | 54.4% | -26.9% | 0.56 |
| top5_long_only | 252 | +23.7 | +81.7% | 0.976 | 53.2% | -36.4% | 0.98 |
| top5_long_bottom5_short | 252 | +17.3 | +54.4% | 1.421 | 54.0% | -16.8% | 1.42 |
| universe_equal_weight_long | 252 | +1.6 | +4.2% | 0.291 | 50.8% | -10.7% | 0.29 |
| spy_same_horizon | 252 | -1.9 | -4.8% | -0.317 | 48.8% | -13.6% | -0.32 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +36.0%
- Information ratio: 1.151
- Max drawdown (excess): -23.1%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +1.14% |
| 2026-01 | -0.58% |
| 2026-02 | -1.29% |
| 2026-03 | +0.52% |
| 2026-04 | +4.51% |
| 2026-05 | +4.66% |
| 2026-06 | -4.59% |
| 2026-07 | +1.52% |
| 2026-08 | -1.73% |
| 2026-09 | +2.38% |
| 2026-10 | -5.90% |
| 2026-11 | +1.28% |
| 2026-12 | +0.64% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
