# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-04 to 2026-12-04, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0082 |
| ICIR | -0.068 |
| Rank IC | -0.0036 |
| Rank ICIR | -0.029 |
| Days with IC > 0 | 50.0% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 47.4% |
| Bottom-5 shorts, share with a negative horizon return | 50.8% |
| Top decile longs | 49.5% |
| Bottom decile shorts | 51.0% |
| Base rate: all tradable names with a positive horizon return | 49.1% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -4.7 | -11.2% | -1.513 | 46.8% | -15.6% | -1.51 |
| decile_long_only | 252 | -6.0 | -14.1% | -0.841 | 44.4% | -27.8% | -0.84 |
| top5_long_only | 252 | -20.1 | -39.7% | -1.259 | 48.0% | -52.6% | -1.26 |
| top5_long_bottom5_short | 252 | -14.2 | -30.1% | -1.607 | 43.6% | -33.4% | -1.61 |
| universe_equal_weight_long | 252 | -5.3 | -12.5% | -1.166 | 42.5% | -19.3% | -1.17 |
| spy_same_horizon | 252 | -6.7 | -15.5% | -1.463 | 48.8% | -20.8% | -1.46 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +7.1%
- Information ratio: 0.341
- Max drawdown (excess): -18.9%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -2.56% |
| 2026-01 | +1.61% |
| 2026-02 | +2.92% |
| 2026-03 | +0.61% |
| 2026-04 | -3.20% |
| 2026-05 | -2.05% |
| 2026-06 | -0.41% |
| 2026-07 | -0.92% |
| 2026-08 | -2.56% |
| 2026-09 | -2.27% |
| 2026-10 | -1.15% |
| 2026-11 | -2.00% |
| 2026-12 | +0.01% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
