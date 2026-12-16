# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-11 to 2026-12-11, 251 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0234 |
| ICIR | 0.104 |
| Rank IC | 0.0162 |
| Rank ICIR | 0.083 |
| Days with IC > 0 | 56.4% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 52.3% |
| Bottom-5 shorts, share with a negative horizon return | 49.2% |
| Top decile longs | 50.3% |
| Bottom decile shorts | 49.3% |
| Base rate: all tradable names with a positive horizon return | 50.2% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 251 | -0.1 | -0.2% | -0.012 | 50.6% | -15.0% | -0.01 |
| decile_long_only | 251 | +5.9 | +16.0% | 0.434 | 52.2% | -27.0% | 0.43 |
| top5_long_only | 251 | +38.2 | +161.4% | 1.516 | 53.0% | -36.3% | 1.51 |
| top5_long_bottom5_short | 251 | +21.3 | +70.9% | 1.645 | 53.8% | -19.5% | 1.64 |
| universe_equal_weight_long | 251 | +0.6 | +1.5% | 0.108 | 50.2% | -10.7% | 0.11 |
| spy_same_horizon | 251 | -2.2 | -5.4% | -0.359 | 48.6% | -13.6% | -0.36 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +32.7%
- Information ratio: 0.982
- Max drawdown (excess): -26.3%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.96% |
| 2026-01 | -1.06% |
| 2026-02 | -0.78% |
| 2026-03 | +1.06% |
| 2026-04 | +1.94% |
| 2026-05 | +4.47% |
| 2026-06 | -5.53% |
| 2026-07 | +2.58% |
| 2026-08 | -2.35% |
| 2026-09 | +3.01% |
| 2026-10 | -6.21% |
| 2026-11 | +0.87% |
| 2026-12 | -0.00% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
