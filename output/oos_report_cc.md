# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-12 to 2026-12-14, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0240 |
| ICIR | 0.107 |
| Rank IC | 0.0163 |
| Rank ICIR | 0.084 |
| Days with IC > 0 | 56.4% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 51.5% |
| Bottom-5 shorts, share with a negative horizon return | 48.8% |
| Top decile longs | 50.5% |
| Bottom decile shorts | 49.9% |
| Base rate: all tradable names with a positive horizon return | 50.1% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +1.7 | +4.4% | 0.253 | 50.8% | -15.7% | 0.25 |
| decile_long_only | 252 | +7.7 | +21.5% | 0.565 | 52.4% | -29.0% | 0.56 |
| top5_long_only | 252 | +27.5 | +99.6% | 1.143 | 51.2% | -40.5% | 1.14 |
| top5_long_bottom5_short | 252 | +10.0 | +28.7% | 0.832 | 51.6% | -21.3% | 0.83 |
| universe_equal_weight_long | 252 | +0.4 | +0.9% | 0.064 | 50.4% | -11.0% | 0.06 |
| spy_same_horizon | 252 | -2.2 | -5.4% | -0.36 | 48.8% | -14.3% | -0.36 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +33.4%
- Information ratio: 0.994
- Max drawdown (excess): -30.0%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | +1.05% |
| 2026-01 | -0.62% |
| 2026-02 | -0.79% |
| 2026-03 | +1.70% |
| 2026-04 | +4.30% |
| 2026-05 | +4.37% |
| 2026-06 | -4.52% |
| 2026-07 | +1.97% |
| 2026-08 | -1.69% |
| 2026-09 | +2.17% |
| 2026-10 | -6.52% |
| 2026-11 | -0.58% |
| 2026-12 | +2.66% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
