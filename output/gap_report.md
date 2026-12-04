# Gap model (open-aware direction) — data to 2026-12-03

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,295 | 0.537 | 0.529 | 0.591 / 0.597 | 0.600 / 35.3 | 0.590 / 45.0 | 35.7 |
| 2022 | 217,529 | 0.523 | 0.525 | 0.544 / 0.560 | 0.539 / 1.7 | 0.549 / 15.3 | 17.1 |
| 2023 | 218,398 | 0.524 | 0.518 | 0.564 / 0.533 | 0.578 / 17.2 | 0.546 / 13.8 | 15.9 |
| 2024 | 223,267 | 0.531 | 0.528 | 0.614 / 0.533 | 0.586 / 29.9 | 0.545 / 6.3 | 17.3 |
| 2025 | 223,152 | 0.532 | 0.522 | 0.600 / 0.591 | 0.592 / 38.0 | 0.595 / 36.6 | 19.3 |
| 2026 | 207,964 | 0.522 | 0.518 | 0.573 / 0.565 | 0.580 / 20.8 | 0.565 / 22.9 | 15.3 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0622, 'n': 81190, 'hit_rate': 0.5427, 'mean_bps': 17.7, 'longs': 44027, 'shorts': 37163}
- p0.57: {'coverage': 0.0118, 'n': 15427, 'hit_rate': 0.5639, 'mean_bps': 31.8, 'longs': 8044, 'shorts': 7383}
- p0.60: {'coverage': 0.0013, 'n': 1669, 'hit_rate': 0.6046, 'mean_bps': 50.8, 'longs': 793, 'shorts': 876}
- p0.63: {'coverage': 0.0001, 'n': 134, 'hit_rate': 0.709, 'mean_bps': 176.2, 'longs': 81, 'shorts': 53}
- top3: {'k': 3, 'days': 1487, 'long_hit_rate': 0.5813, 'short_hit_rate': 0.5631, 'long_bps': 26.0, 'short_bps': 22.8, 'ls_bps': 24.4}
- topk: {'k': 5, 'days': 1487, 'long_hit_rate': 0.5792, 'short_hit_rate': 0.5649, 'long_bps': 23.9, 'short_bps': 23.3, 'ls_bps': 23.6}
- top10: {'k': 10, 'days': 1487, 'long_hit_rate': 0.566, 'short_hit_rate': 0.5496, 'long_bps': 20.1, 'short_bps': 16.4, 'ls_bps': 18.2}
- decile_spread_bps: 20.1
- auc_rel: 0.5286
- base_up_rate: 0.5046
- accuracy_at_half: 0.5169
- auc: 0.5235

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 876 | 0.388 | 0.429 |
| 0.40–0.45 | 36,287 | 0.439 | 0.471 |
| 0.45–0.48 | 292,892 | 0.469 | 0.481 |
| 0.48–0.50 | 368,389 | 0.490 | 0.496 |
| 0.50–0.52 | 325,835 | 0.509 | 0.513 |
| 0.52–0.55 | 237,299 | 0.532 | 0.532 |
| 0.55–0.60 | 43,234 | 0.561 | 0.552 |
| 0.60–1.00 | 793 | 0.613 | 0.642 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (28318), gap_idio (27392), mkt_gap_med (17589), gap_z (16710), sector_id (15245), spy_gap (12774), spy_cc_prev (11727), spy_mom5 (11314)
