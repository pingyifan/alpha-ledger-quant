# Gap model (open-aware direction) — data to 2026-12-07

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,799 | 0.537 | 0.531 | 0.597 / 0.598 | 0.594 / 30.1 | 0.587 / 43.3 | 36.1 |
| 2022 | 218,033 | 0.524 | 0.524 | 0.532 / 0.564 | 0.525 / 2.6 | 0.543 / 17.9 | 18.1 |
| 2023 | 219,143 | 0.525 | 0.517 | 0.587 / 0.561 | 0.558 / 14.5 | 0.543 / 14.2 | 14.0 |
| 2024 | 223,919 | 0.532 | 0.529 | 0.595 / 0.545 | 0.577 / 26.4 | 0.550 / 8.6 | 17.4 |
| 2025 | 223,652 | 0.530 | 0.522 | 0.596 / 0.583 | 0.593 / 37.9 | 0.571 / 25.5 | 17.2 |
| 2026 | 210,436 | 0.521 | 0.517 | 0.580 / 0.570 | 0.574 / 13.7 | 0.564 / 30.1 | 13.3 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0531, 'n': 69595, 'hit_rate': 0.5503, 'mean_bps': 22.7, 'longs': 37824, 'shorts': 31771}
- p0.57: {'coverage': 0.0097, 'n': 12764, 'hit_rate': 0.5766, 'mean_bps': 39.4, 'longs': 6940, 'shorts': 5824}
- p0.60: {'coverage': 0.001, 'n': 1372, 'hit_rate': 0.6458, 'mean_bps': 72.8, 'longs': 747, 'shorts': 625}
- p0.63: {'coverage': 0.0001, 'n': 158, 'hit_rate': 0.6962, 'mean_bps': 146.9, 'longs': 86, 'shorts': 72}
- top3: {'k': 3, 'days': 1489, 'long_hit_rate': 0.5812, 'short_hit_rate': 0.5702, 'long_bps': 22.3, 'short_bps': 29.3, 'ls_bps': 25.8}
- topk: {'k': 5, 'days': 1489, 'long_hit_rate': 0.57, 'short_hit_rate': 0.5598, 'long_bps': 20.9, 'short_bps': 23.2, 'ls_bps': 22.1}
- top10: {'k': 10, 'days': 1489, 'long_hit_rate': 0.5668, 'short_hit_rate': 0.5484, 'long_bps': 20.3, 'short_bps': 17.3, 'ls_bps': 18.8}
- decile_spread_bps: 19.3
- auc_rel: 0.5284
- base_up_rate: 0.5042
- accuracy_at_half: 0.5163
- auc: 0.5236

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 625 | 0.387 | 0.370 |
| 0.40–0.45 | 31,146 | 0.439 | 0.461 |
| 0.45–0.48 | 290,458 | 0.469 | 0.481 |
| 0.48–0.50 | 378,233 | 0.490 | 0.497 |
| 0.50–0.52 | 335,760 | 0.509 | 0.511 |
| 0.52–0.55 | 236,936 | 0.532 | 0.531 |
| 0.55–0.60 | 37,077 | 0.561 | 0.556 |
| 0.60–1.00 | 747 | 0.613 | 0.659 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: gap_idio (26760), sector_gap_med (26706), gap_z (17264), mkt_gap_med (14961), sector_id (13407), spy_mom5 (10937), spy_gap (10848), gap (9660)
