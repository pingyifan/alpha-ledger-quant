# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-26 to 2026-12-28, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0239 |
| ICIR | 0.107 |
| Rank IC | 0.0149 |
| Rank ICIR | 0.079 |
| Days with IC > 0 | 56.4% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 51.2% |
| Bottom-5 shorts, share with a negative horizon return | 50.5% |
| Top decile longs | 50.5% |
| Bottom decile shorts | 49.5% |
| Base rate: all tradable names with a positive horizon return | 50.4% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +1.5 | +3.9% | 0.227 | 49.6% | -16.9% | 0.23 |
| decile_long_only | 252 | +9.7 | +27.8% | 0.713 | 54.0% | -27.6% | 0.71 |
| top5_long_only | 252 | +23.5 | +80.8% | 0.874 | 52.8% | -42.4% | 0.87 |
| top5_long_bottom5_short | 252 | +12.7 | +37.8% | 0.991 | 54.8% | -22.2% | 0.99 |
| universe_equal_weight_long | 252 | +1.5 | +3.9% | 0.264 | 51.2% | -10.9% | 0.26 |
| spy_same_horizon | 252 | -0.7 | -1.8% | -0.115 | 48.8% | -14.3% | -0.12 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +34.9%
- Information ratio: 1.03
- Max drawdown (excess): -25.2%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.01% |
| 2026-01 | +0.30% |
| 2026-02 | -0.30% |
| 2026-03 | +0.93% |
| 2026-04 | +3.41% |
| 2026-05 | +3.64% |
| 2026-06 | -5.06% |
| 2026-07 | +0.98% |
| 2026-08 | -2.70% |
| 2026-09 | +2.62% |
| 2026-10 | -6.28% |
| 2026-11 | +0.39% |
| 2026-12 | +5.14% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
