# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-05 to 2026-12-07, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0236 |
| ICIR | 0.104 |
| Rank IC | 0.0165 |
| Rank ICIR | 0.084 |
| Days with IC > 0 | 57.1% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 51.2% |
| Bottom-5 shorts, share with a negative horizon return | 48.8% |
| Top decile longs | 51.0% |
| Bottom decile shorts | 49.1% |
| Base rate: all tradable names with a positive horizon return | 50.6% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +1.2 | +3.0% | 0.168 | 53.2% | -15.7% | 0.17 |
| decile_long_only | 252 | +9.8 | +27.9% | 0.708 | 54.4% | -28.8% | 0.71 |
| top5_long_only | 252 | +31.3 | +119.7% | 1.198 | 53.2% | -36.2% | 1.2 |
| top5_long_bottom5_short | 252 | +15.8 | +48.8% | 1.163 | 54.0% | -19.4% | 1.16 |
| universe_equal_weight_long | 252 | +2.8 | +7.2% | 0.501 | 51.2% | -10.7% | 0.5 |
| spy_same_horizon | 252 | -0.8 | -2.0% | -0.134 | 48.8% | -13.6% | -0.13 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +40.6%
- Information ratio: 1.217
- Max drawdown (excess): -20.7%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.32% |
| 2026-01 | -0.34% |
| 2026-02 | -0.96% |
| 2026-03 | +1.26% |
| 2026-04 | +3.64% |
| 2026-05 | +5.18% |
| 2026-06 | -4.56% |
| 2026-07 | +1.09% |
| 2026-08 | -1.90% |
| 2026-09 | +3.10% |
| 2026-10 | -6.35% |
| 2026-11 | -0.02% |
| 2026-12 | +1.58% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
