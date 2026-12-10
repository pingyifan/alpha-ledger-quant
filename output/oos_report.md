# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-08 to 2026-12-08, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0062 |
| ICIR | -0.046 |
| Rank IC | -0.0046 |
| Rank ICIR | -0.037 |
| Days with IC > 0 | 50.4% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 47.0% |
| Bottom-5 shorts, share with a negative horizon return | 49.5% |
| Top decile longs | 48.9% |
| Bottom decile shorts | 50.2% |
| Base rate: all tradable names with a positive horizon return | 49.2% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -7.7 | -17.6% | -2.235 | 47.2% | -19.7% | -2.24 |
| decile_long_only | 252 | -7.9 | -18.1% | -0.916 | 41.3% | -34.5% | -0.92 |
| top5_long_only | 252 | -7.4 | -17.0% | -0.553 | 45.2% | -42.0% | -0.55 |
| top5_long_bottom5_short | 252 | -11.1 | -24.4% | -1.531 | 44.0% | -32.2% | -1.53 |
| universe_equal_weight_long | 252 | -4.9 | -11.7% | -1.085 | 42.5% | -19.3% | -1.09 |
| spy_same_horizon | 252 | -6.3 | -14.6% | -1.379 | 49.6% | -20.8% | -1.38 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +16.8%
- Information ratio: 1.02
- Max drawdown (excess): -10.5%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -1.82% |
| 2026-01 | -0.56% |
| 2026-02 | +1.49% |
| 2026-03 | +1.27% |
| 2026-04 | -2.35% |
| 2026-05 | -1.59% |
| 2026-06 | -0.08% |
| 2026-07 | -3.55% |
| 2026-08 | -1.71% |
| 2026-09 | -1.39% |
| 2026-10 | -3.31% |
| 2026-11 | -6.28% |
| 2026-12 | +0.52% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
