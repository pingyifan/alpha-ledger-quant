# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-19 to 2026-12-21, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0249 |
| ICIR | 0.111 |
| Rank IC | 0.0152 |
| Rank ICIR | 0.080 |
| Days with IC > 0 | 55.6% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 51.9% |
| Bottom-5 shorts, share with a negative horizon return | 50.4% |
| Top decile longs | 50.6% |
| Bottom decile shorts | 49.3% |
| Base rate: all tradable names with a positive horizon return | 50.4% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +1.8 | +4.6% | 0.26 | 51.2% | -16.1% | 0.26 |
| decile_long_only | 252 | +10.3 | +29.5% | 0.747 | 53.2% | -26.4% | 0.75 |
| top5_long_only | 252 | +44.8 | +208.3% | 1.686 | 54.0% | -36.3% | 1.69 |
| top5_long_bottom5_short | 252 | +20.0 | +65.3% | 1.509 | 54.4% | -20.6% | 1.51 |
| universe_equal_weight_long | 252 | +1.6 | +4.0% | 0.273 | 50.8% | -11.0% | 0.27 |
| spy_same_horizon | 252 | -0.3 | -0.7% | -0.047 | 49.2% | -14.3% | -0.05 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +24.9%
- Information ratio: 0.731
- Max drawdown (excess): -27.0%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +0.11% |
| 2026-01 | +0.70% |
| 2026-02 | -1.50% |
| 2026-03 | +1.01% |
| 2026-04 | +3.88% |
| 2026-05 | +4.36% |
| 2026-06 | -5.14% |
| 2026-07 | +1.39% |
| 2026-08 | -2.21% |
| 2026-09 | +2.98% |
| 2026-10 | -6.37% |
| 2026-11 | -0.83% |
| 2026-12 | +5.37% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
