# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-09 to 2026-12-09, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0214 |
| ICIR | 0.095 |
| Rank IC | 0.0170 |
| Rank ICIR | 0.086 |
| Days with IC > 0 | 57.9% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 51.5% |
| Bottom-5 shorts, share with a negative horizon return | 51.3% |
| Top decile longs | 50.6% |
| Bottom decile shorts | 49.6% |
| Base rate: all tradable names with a positive horizon return | 50.4% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +1.2 | +3.1% | 0.179 | 53.2% | -14.2% | 0.18 |
| decile_long_only | 252 | +7.3 | +20.1% | 0.536 | 53.6% | -26.1% | 0.54 |
| top5_long_only | 252 | +18.5 | +59.2% | 0.733 | 52.8% | -39.8% | 0.73 |
| top5_long_bottom5_short | 252 | +14.3 | +43.4% | 1.164 | 52.4% | -20.2% | 1.16 |
| universe_equal_weight_long | 252 | +1.0 | +2.5% | 0.175 | 50.4% | -10.7% | 0.17 |
| spy_same_horizon | 252 | -2.1 | -5.1% | -0.344 | 48.8% | -13.6% | -0.34 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +34.7%
- Information ratio: 1.03
- Max drawdown (excess): -24.8%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.55% |
| 2026-01 | -0.90% |
| 2026-02 | -1.49% |
| 2026-03 | +0.66% |
| 2026-04 | +4.79% |
| 2026-05 | +4.34% |
| 2026-06 | -5.17% |
| 2026-07 | +2.22% |
| 2026-08 | -1.55% |
| 2026-09 | +3.16% |
| 2026-10 | -5.81% |
| 2026-11 | +0.82% |
| 2026-12 | +0.60% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
