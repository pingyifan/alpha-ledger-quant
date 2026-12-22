# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-17 to 2026-12-17, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0271 |
| ICIR | 0.119 |
| Rank IC | 0.0182 |
| Rank ICIR | 0.093 |
| Days with IC > 0 | 57.5% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 52.6% |
| Bottom-5 shorts, share with a negative horizon return | 50.3% |
| Top decile longs | 50.6% |
| Bottom decile shorts | 49.6% |
| Base rate: all tradable names with a positive horizon return | 50.4% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +2.8 | +7.2% | 0.398 | 53.2% | -15.2% | 0.4 |
| decile_long_only | 252 | +10.4 | +30.0% | 0.747 | 53.2% | -27.7% | 0.75 |
| top5_long_only | 252 | +39.4 | +169.6% | 1.555 | 56.0% | -35.5% | 1.56 |
| top5_long_bottom5_short | 252 | +22.1 | +74.7% | 1.7 | 53.2% | -19.0% | 1.7 |
| universe_equal_weight_long | 252 | +1.8 | +4.7% | 0.317 | 51.2% | -11.0% | 0.32 |
| spy_same_horizon | 252 | +0.1 | +0.4% | 0.024 | 49.6% | -14.3% | 0.02 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +35.8%
- Information ratio: 1.047
- Max drawdown (excess): -20.8%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +1.48% |
| 2026-01 | -1.32% |
| 2026-02 | -0.90% |
| 2026-03 | +1.33% |
| 2026-04 | +3.06% |
| 2026-05 | +4.70% |
| 2026-06 | -5.67% |
| 2026-07 | +2.21% |
| 2026-08 | -1.96% |
| 2026-09 | +2.83% |
| 2026-10 | -5.30% |
| 2026-11 | +0.07% |
| 2026-12 | +5.65% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
