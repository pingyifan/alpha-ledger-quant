# Out-of-sample report: model `cc` (next session close to the following session's close (Qlib's native one-session hold, includes the overnight))

Validation year; the model never trained on these sessions. Window 2025-12-24 to 2026-12-24, 252 sessions. Target = next session close to the following session's close (Qlib's native one-session hold, includes the overnight) return. Costs = 4 bps round trip, the same as the ledger's simulated fund.

## Signal quality

| Metric | Value |
|---|---|
| IC (mean daily Pearson) | 0.0226 |
| ICIR | 0.101 |
| Rank IC | 0.0164 |
| Rank ICIR | 0.086 |
| Days with IC > 0 | 55.2% |

For scale: Qlib's LightGBM/Alpha158 benchmark on CSI300 reports IC 0.045 and Rank IC 0.047 (next-day close-to-close).

## Name-day hit rates (compare with the ledger's hit rate)

| Basket | Hit rate |
|---|---|
| Top-5 longs, share with a positive horizon return | 50.1% |
| Bottom-5 shorts, share with a negative horizon return | 50.4% |
| Top decile longs | 50.2% |
| Bottom decile shorts | 49.9% |
| Base rate: all tradable names with a positive horizon return | 50.5% |

## Horizon-return simulations, net of costs (per $1 of gross exposure)

| Simulation | Days | Mean/day (bps) | Annualized | Sharpe | Hit days | Max DD | t |
|---|---|---|---|---|---|---|---|
| decile_long_short | 252 | +2.1 | +5.5% | 0.311 | 52.4% | -15.7% | 0.31 |
| decile_long_only | 252 | +7.5 | +20.7% | 0.547 | 52.4% | -28.9% | 0.55 |
| top5_long_only | 252 | +27.2 | +98.3% | 1.083 | 51.6% | -40.4% | 1.08 |
| top5_long_bottom5_short | 252 | +13.0 | +38.8% | 1.013 | 52.0% | -24.2% | 1.01 |
| universe_equal_weight_long | 252 | +1.8 | +4.6% | 0.312 | 51.2% | -10.9% | 0.31 |
| spy_same_horizon | 252 | -0.5 | -1.3% | -0.081 | 48.8% | -14.3% | -0.08 |

## Reference: Qlib TopkDropout portfolio backtest (long only, close-to-close)

TopkDropout topk=30 n_drop=3, deal at close, 5+5 bps, benchmark SPY

- Annualized excess return vs SPY: +38.3%
- Information ratio: 1.101
- Max drawdown (excess): -27.8%

## Monthly decile long-short, net

| Month | Return |
|---|---|
| 2025-12 | -0.07% |
| 2026-01 | -0.45% |
| 2026-02 | -1.63% |
| 2026-03 | +1.27% |
| 2026-04 | +3.67% |
| 2026-05 | +5.00% |
| 2026-06 | -5.10% |
| 2026-07 | +1.10% |
| 2026-08 | -2.00% |
| 2026-09 | +2.62% |
| 2026-10 | -5.74% |
| 2026-11 | +0.13% |
| 2026-12 | +5.81% |

_Research output, not investment advice. Survivorship: the universe is current index membership._
