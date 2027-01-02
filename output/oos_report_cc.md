# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-29 to 2026-12-29, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0219 |
| ICIR | 0.098 |
| Rank IC | 0.0144 |
| Rank ICIR | 0.075 |
| Days with IC > 0 | 55.2% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 50.1% |
| Bottom-5 shorts, share with a negative horizon return | 48.9% |
| Top decile longs | 50.2% |
| Bottom decile shorts | 49.8% |
| Base rate: all tradable names with a positive horizon return | 50.3% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +1.9 | +4.9% | 0.279 | 52.0% | -15.7% | 0.28 |
| decile_long_only | 252 | +8.7 | +24.5% | 0.628 | 54.0% | -26.5% | 0.63 |
| top5_long_only | 252 | +26.0 | +92.5% | 1.024 | 52.0% | -33.5% | 1.02 |
| top5_long_bottom5_short | 252 | +10.9 | +31.7% | 0.841 | 51.6% | -20.9% | 0.84 |
| universe_equal_weight_long | 252 | +1.3 | +3.3% | 0.226 | 51.2% | -10.9% | 0.23 |
| spy_same_horizon | 252 | -1.0 | -2.5% | -0.161 | 48.8% | -14.3% | -0.16 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +37.3%
- Information ratio: 1.122
- Max drawdown (excess): -25.9%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -0.01% |
| 2026-01 | -0.99% |
| 2026-02 | -0.95% |
| 2026-03 | +1.46% |
| 2026-04 | +3.78% |
| 2026-05 | +4.05% |
| 2026-06 | -4.35% |
| 2026-07 | +1.23% |
| 2026-08 | -2.71% |
| 2026-09 | +2.62% |
| 2026-10 | -5.81% |
| 2026-11 | +0.05% |
| 2026-12 | +5.64% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
