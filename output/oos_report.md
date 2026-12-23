# Out-of-sample report: model `oc` (next session open-to-close (the ledger's day-trade rule))

Validation year; the model never trained on these sessions. Window 2025-12-19 to 2026-12-21, 251 sessions. Target = next session open-to-close (the ledger's day-trade rule) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | -0.0037 |
| ICIR | -0.029 |
| Rank IC | -0.0024 |
| Rank ICIR | -0.022 |
| Days with IC > 0 | 49.6% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 48.4% |
| Bottom-5 shorts, share with a negative horizon return | 48.3% |
| Top decile longs | 49.2% |
| Bottom decile shorts | 49.8% |
| Base rate: all tradable names with a positive horizon return | 49.1% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 251 | -6.0 | -13.9% | -1.92 | 43.8% | -19.2% | -1.92 |
| decile_long_only | 251 | -3.8 | -9.0% | -0.457 | 49.0% | -29.8% | -0.46 |
| top5_long_only | 251 | +1.6 | +4.0% | 0.098 | 52.2% | -40.8% | 0.1 |
| top5_long_bottom5_short | 251 | -9.4 | -21.1% | -1.026 | 49.8% | -37.6% | -1.02 |
| universe_equal_weight_long | 251 | -5.7 | -13.5% | -1.229 | 43.4% | -21.2% | -1.23 |
| spy_same_horizon | 251 | -6.1 | -14.3% | -1.282 | 50.2% | -22.3% | -1.28 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +26.3%
- Information ratio: 1.035
- Max drawdown (excess): -22.4%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -0.35% |
| 2026-01 | +0.08% |
| 2026-02 | +1.32% |
| 2026-03 | -0.05% |
| 2026-04 | -2.12% |
| 2026-05 | -1.91% |
| 2026-06 | -1.91% |
| 2026-07 | -5.06% |
| 2026-08 | -2.47% |
| 2026-09 | -0.49% |
| 2026-10 | +0.38% |
| 2026-11 | -4.12% |
| 2026-12 | +1.78% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
