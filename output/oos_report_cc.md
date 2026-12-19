# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-16 to 2026-12-16, 251 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0271 |
| ICIR | 0.120 |
| Rank IC | 0.0178 |
| Rank ICIR | 0.092 |
| Days with IC > 0 | 56.8% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 50.9% |
| Bottom-5 shorts, share with a negative horizon return | 50.6% |
| Top decile longs | 50.7% |
| Bottom decile shorts | 49.2% |
| Base rate: all tradable names with a positive horizon return | 50.3% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 251 | +1.5 | +3.8% | 0.217 | 51.0% | -17.0% | 0.22 |
| decile_long_only | 251 | +9.6 | +27.5% | 0.701 | 53.8% | -29.3% | 0.7 |
| top5_long_only | 251 | +29.3 | +109.0% | 1.164 | 53.4% | -43.1% | 1.16 |
| top5_long_bottom5_short | 251 | +17.4 | +54.9% | 1.39 | 53.0% | -19.5% | 1.39 |
| universe_equal_weight_long | 251 | +1.4 | +3.7% | 0.255 | 51.0% | -11.0% | 0.25 |
| spy_same_horizon | 251 | -0.3 | -0.9% | -0.055 | 49.4% | -14.3% | -0.05 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +36.8%
- Information ratio: 1.073
- Max drawdown (excess): -26.3%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +1.69% |
| 2026-01 | -0.95% |
| 2026-02 | -1.23% |
| 2026-03 | +1.65% |
| 2026-04 | +3.33% |
| 2026-05 | +3.78% |
| 2026-06 | -5.28% |
| 2026-07 | +1.21% |
| 2026-08 | -1.77% |
| 2026-09 | +1.88% |
| 2026-10 | -6.21% |
| 2026-11 | +0.03% |
| 2026-12 | +4.79% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
