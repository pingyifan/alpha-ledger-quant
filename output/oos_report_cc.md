# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-29 to 2026-12-29, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0216 |
| ICIR | 0.097 |
| Rank IC | 0.0144 |
| Rank ICIR | 0.075 |
| Days with IC > 0 | 56.0% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 49.8% |
| Bottom-5 shorts, share with a negative horizon return | 49.0% |
| Top decile longs | 50.3% |
| Bottom decile shorts | 49.6% |
| Base rate: all tradable names with a positive horizon return | 50.3% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +1.4 | +3.5% | 0.203 | 50.0% | -16.4% | 0.2 |
| decile_long_only | 252 | +8.6 | +24.1% | 0.621 | 52.8% | -28.2% | 0.62 |
| top5_long_only | 252 | +20.4 | +67.3% | 0.809 | 51.6% | -38.8% | 0.81 |
| top5_long_bottom5_short | 252 | +7.9 | +22.1% | 0.624 | 50.4% | -23.6% | 0.62 |
| universe_equal_weight_long | 252 | +1.3 | +3.3% | 0.226 | 51.2% | -10.9% | 0.23 |
| spy_same_horizon | 252 | -1.0 | -2.5% | -0.161 | 48.8% | -14.3% | -0.16 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +40.4%
- Information ratio: 1.212
- Max drawdown (excess): -23.4%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.11% |
| 2026-01 | -0.95% |
| 2026-02 | -1.24% |
| 2026-03 | +0.92% |
| 2026-04 | +3.59% |
| 2026-05 | +4.92% |
| 2026-06 | -4.20% |
| 2026-07 | +1.31% |
| 2026-08 | -1.98% |
| 2026-09 | +2.43% |
| 2026-10 | -6.82% |
| 2026-11 | -1.13% |
| 2026-12 | +5.79% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
