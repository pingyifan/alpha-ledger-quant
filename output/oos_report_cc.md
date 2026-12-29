# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-23 to 2026-12-23, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0250 |
| ICIR | 0.111 |
| Rank IC | 0.0178 |
| Rank ICIR | 0.091 |
| Days with IC > 0 | 56.4% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 50.1% |
| Bottom-5 shorts, share with a negative horizon return | 50.3% |
| Top decile longs | 50.6% |
| Bottom decile shorts | 49.7% |
| Base rate: all tradable names with a positive horizon return | 50.5% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +3.1 | +8.2% | 0.452 | 51.6% | -14.1% | 0.45 |
| decile_long_only | 252 | +10.4 | +30.1% | 0.753 | 52.8% | -26.2% | 0.75 |
| top5_long_only | 252 | +34.9 | +140.3% | 1.326 | 52.0% | -37.2% | 1.33 |
| top5_long_bottom5_short | 252 | +20.3 | +66.6% | 1.555 | 54.0% | -16.6% | 1.55 |
| universe_equal_weight_long | 252 | +1.9 | +5.0% | 0.339 | 51.2% | -10.9% | 0.34 |
| spy_same_horizon | 252 | -0.4 | -1.0% | -0.062 | 48.8% | -14.3% | -0.06 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +38.3%
- Information ratio: 1.148
- Max drawdown (excess): -22.5%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.37% |
| 2026-01 | -0.88% |
| 2026-02 | -1.19% |
| 2026-03 | +0.78% |
| 2026-04 | +4.59% |
| 2026-05 | +4.07% |
| 2026-06 | -4.80% |
| 2026-07 | +2.23% |
| 2026-08 | -1.05% |
| 2026-09 | +2.58% |
| 2026-10 | -5.77% |
| 2026-11 | -0.15% |
| 2026-12 | +6.36% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
