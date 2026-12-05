# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-02 to 2026-12-02, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0207 |
| ICIR | 0.093 |
| Rank IC | 0.0166 |
| Rank ICIR | 0.087 |
| Days with IC > 0 | 57.9% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 52.0% |
| Bottom-5 shorts, share with a negative horizon return | 47.8% |
| Top decile longs | 50.7% |
| Bottom decile shorts | 49.2% |
| Base rate: all tradable names with a positive horizon return | 50.7% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | -0.8 | -2.0% | -0.121 | 52.8% | -17.9% | -0.12 |
| decile_long_only | 252 | +7.2 | +19.8% | 0.53 | 53.6% | -30.8% | 0.53 |
| top5_long_only | 252 | +27.3 | +98.7% | 1.111 | 52.8% | -36.4% | 1.11 |
| top5_long_bottom5_short | 252 | +10.6 | +30.5% | 0.846 | 54.8% | -20.9% | 0.85 |
| universe_equal_weight_long | 252 | +3.0 | +7.9% | 0.55 | 51.2% | -10.7% | 0.55 |
| spy_same_horizon | 252 | -0.6 | -1.6% | -0.107 | 48.8% | -13.6% | -0.11 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +41.3%
- Information ratio: 1.248
- Max drawdown (excess): -22.2%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +1.30% |
| 2026-01 | -0.36% |
| 2026-02 | -1.66% |
| 2026-03 | +1.54% |
| 2026-04 | +3.41% |
| 2026-05 | +4.55% |
| 2026-06 | -5.54% |
| 2026-07 | +0.32% |
| 2026-08 | -2.73% |
| 2026-09 | +3.08% |
| 2026-10 | -6.59% |
| 2026-11 | -0.10% |
| 2026-12 | +0.00% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
