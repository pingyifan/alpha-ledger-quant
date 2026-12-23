# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-18 to 2026-12-18, 251 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0237 |
| ICIR | 0.107 |
| Rank IC | 0.0179 |
| Rank ICIR | 0.093 |
| Days with IC > 0 | 54.8% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 51.5% |
| Bottom-5 shorts, share with a negative horizon return | 50.7% |
| Top decile longs | 50.9% |
| Bottom decile shorts | 49.7% |
| Base rate: all tradable names with a positive horizon return | 50.4% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 251 | +1.8 | +4.6% | 0.262 | 50.6% | -16.1% | 0.26 |
| decile_long_only | 251 | +10.4 | +29.8% | 0.753 | 52.2% | -27.2% | 0.75 |
| top5_long_only | 251 | +24.1 | +83.2% | 0.973 | 53.4% | -41.3% | 0.97 |
| top5_long_bottom5_short | 251 | +13.4 | +40.0% | 1.082 | 53.4% | -20.4% | 1.08 |
| universe_equal_weight_long | 251 | +1.6 | +4.2% | 0.291 | 51.0% | -11.0% | 0.29 |
| spy_same_horizon | 251 | -0.2 | -0.5% | -0.03 | 49.4% | -14.3% | -0.03 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +37.3%
- Information ratio: 1.092
- Max drawdown (excess): -25.9%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.12% |
| 2026-01 | -1.09% |
| 2026-02 | -0.42% |
| 2026-03 | +2.17% |
| 2026-04 | +3.31% |
| 2026-05 | +4.25% |
| 2026-06 | -4.52% |
| 2026-07 | +1.01% |
| 2026-08 | -2.81% |
| 2026-09 | +2.64% |
| 2026-10 | -5.44% |
| 2026-11 | -0.67% |
| 2026-12 | +5.10% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
