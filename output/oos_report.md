# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-11-26 to 2026-11-27, 252 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0001 |
| ICIR | -0.001 |
| Rank IC | -0.0022 |
| Rank ICIR | -0.016 |
| Days with IC > 0 | 49.2% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 48.4% |
| Bottom-5 shorts, share with a negative horizon return | 52.1% |
| Top decile longs | 49.9% |
| Bottom decile shorts | 49.9% |
| Base rate: all tradable names with a positive horizon return | 49.2% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -3.4 | -8.1% | -1.038 | 47.2% | -12.2% | -1.04 |
| decile_long_only | 252 | -0.5 | -1.3% | -0.066 | 46.4% | -22.8% | -0.07 |
| top5_long_only | 252 | -10.6 | -23.5% | -0.732 | 48.0% | -46.1% | -0.73 |
| top5_long_bottom5_short | 252 | -4.5 | -10.6% | -0.598 | 50.8% | -21.4% | -0.6 |
| universe_equal_weight_long | 252 | -4.9 | -11.7% | -1.092 | 43.2% | -19.3% | -1.09 |
| spy_same_horizon | 252 | -6.3 | -14.8% | -1.402 | 48.8% | -20.8% | -1.4 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +22.4%
- Information ratio: 0.929
- Max drawdown (excess): -18.1%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-11 | +0.02% |
| 2025-12 | -3.38% |
| 2026-01 | +2.21% |
| 2026-02 | +1.13% |
| 2026-03 | +0.70% |
| 2026-04 | -0.60% |
| 2026-05 | -1.69% |
| 2026-06 | -0.37% |
| 2026-07 | -0.43% |
| 2026-08 | -0.52% |
| 2026-09 | +0.04% |
| 2026-10 | -2.24% |
| 2026-11 | -3.48% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
