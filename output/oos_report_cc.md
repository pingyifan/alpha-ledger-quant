# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-01 to 2026-12-01, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0218 |
| ICIR | 0.098 |
| Rank IC | 0.0181 |
| Rank ICIR | 0.092 |
| Days with IC > 0 | 57.5% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 52.7% |
| Bottom-5 shorts, share with a negative horizon return | 49.8% |
| Top decile longs | 50.6% |
| Bottom decile shorts | 49.2% |
| Base rate: all tradable names with a positive horizon return | 50.8% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -0.8 | -2.0% | -0.115 | 51.6% | -17.4% | -0.12 |
| decile_long_only | 252 | +8.4 | +23.5% | 0.614 | 54.0% | -29.6% | 0.61 |
| top5_long_only | 252 | +28.8 | +106.5% | 1.198 | 54.0% | -28.1% | 1.2 |
| top5_long_bottom5_short | 252 | +14.8 | +45.2% | 1.182 | 52.4% | -16.5% | 1.18 |
| universe_equal_weight_long | 252 | +3.5 | +9.2% | 0.633 | 51.6% | -10.7% | 0.63 |
| spy_same_horizon | 252 | +0.1 | +0.2% | 0.016 | 49.2% | -13.6% | 0.02 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +38.8%
- Information ratio: 1.172
- Max drawdown (excess): -27.2%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +1.55% |
| 2026-01 | -0.73% |
| 2026-02 | -1.68% |
| 2026-03 | +1.31% |
| 2026-04 | +3.29% |
| 2026-05 | +4.73% |
| 2026-06 | -6.15% |
| 2026-07 | +1.24% |
| 2026-08 | -1.76% |
| 2026-09 | +2.28% |
| 2026-10 | -6.27% |
| 2026-11 | +0.39% |
| 2026-12 | -1.03% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
