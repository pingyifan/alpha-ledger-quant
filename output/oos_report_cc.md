# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-22 to 2026-12-22, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0254 |
| ICIR | 0.113 |
| Rank IC | 0.0170 |
| Rank ICIR | 0.087 |
| Days with IC > 0 | 57.1% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 52.1% |
| Bottom-5 shorts, share with a negative horizon return | 49.4% |
| Top decile longs | 50.5% |
| Bottom decile shorts | 49.4% |
| Base rate: all tradable names with a positive horizon return | 50.6% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +2.1 | +5.4% | 0.308 | 51.2% | -15.8% | 0.31 |
| decile_long_only | 252 | +10.8 | +31.4% | 0.788 | 54.4% | -26.0% | 0.79 |
| top5_long_only | 252 | +39.0 | +166.3% | 1.503 | 53.2% | -38.5% | 1.5 |
| top5_long_bottom5_short | 252 | +16.0 | +49.8% | 1.257 | 56.0% | -18.9% | 1.26 |
| universe_equal_weight_long | 252 | +2.0 | +5.3% | 0.359 | 51.6% | -10.9% | 0.36 |
| spy_same_horizon | 252 | -0.2 | -0.4% | -0.026 | 49.2% | -14.3% | -0.03 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +46.1%
- Information ratio: 1.403
- Max drawdown (excess): -21.4%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -0.29% |
| 2026-01 | +0.16% |
| 2026-02 | -1.24% |
| 2026-03 | +1.42% |
| 2026-04 | +3.24% |
| 2026-05 | +4.06% |
| 2026-06 | -5.31% |
| 2026-07 | +1.82% |
| 2026-08 | -1.29% |
| 2026-09 | +3.21% |
| 2026-10 | -7.39% |
| 2026-11 | +0.02% |
| 2026-12 | +6.26% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
