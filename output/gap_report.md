# Gap model (open-aware direction) — data to 2026-12-31

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,799 | 0.538 | 0.533 | 0.583 / 0.602 | 0.583 / 27.5 | 0.597 / 42.7 | 36.8 |
| 2022 | 218,183 | 0.524 | 0.524 | 0.535 / 0.566 | 0.536 / 4.6 | 0.551 / 19.3 | 13.7 |
| 2023 | 219,393 | 0.524 | 0.515 | 0.568 / 0.511 | 0.562 / 22.0 | 0.516 / -0.9 | 15.0 |
| 2024 | 224,171 | 0.532 | 0.529 | 0.593 / 0.537 | 0.583 / 28.4 | 0.549 / 18.5 | 19.0 |
| 2025 | 223,902 | 0.532 | 0.523 | 0.621 / 0.576 | 0.598 / 41.1 | 0.572 / 31.3 | 19.4 |
| 2026 | 225,990 | 0.523 | 0.518 | 0.591 / 0.555 | 0.588 / 30.3 | 0.544 / 20.0 | 15.7 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0457, 'n': 60730, 'hit_rate': 0.5495, 'mean_bps': 21.5, 'longs': 33134, 'shorts': 27596}
- p0.57: {'coverage': 0.0071, 'n': 9379, 'hit_rate': 0.5762, 'mean_bps': 41.1, 'longs': 5194, 'shorts': 4185}
- p0.60: {'coverage': 0.0004, 'n': 595, 'hit_rate': 0.6252, 'mean_bps': 72.0, 'longs': 371, 'shorts': 224}
- p0.63: {'coverage': 0.0, 'n': 29, 'hit_rate': 0.6897, 'mean_bps': 127.6, 'longs': 21, 'shorts': 8}
- top3: {'k': 3, 'days': 1506, 'long_hit_rate': 0.5819, 'short_hit_rate': 0.5578, 'long_bps': 28.2, 'short_bps': 23.8, 'ls_bps': 26.0}
- topk: {'k': 5, 'days': 1506, 'long_hit_rate': 0.5752, 'short_hit_rate': 0.5548, 'long_bps': 25.6, 'short_bps': 21.8, 'ls_bps': 23.7}
- top10: {'k': 10, 'days': 1506, 'long_hit_rate': 0.5705, 'short_hit_rate': 0.5507, 'long_bps': 22.5, 'short_bps': 17.2, 'ls_bps': 19.8}
- decile_spread_bps: 19.9
- auc_rel: 0.529
- base_up_rate: 0.5039
- accuracy_at_half: 0.5172
- auc: 0.5239

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 224 | 0.392 | 0.442 |
| 0.40–0.45 | 27,372 | 0.440 | 0.461 |
| 0.45–0.48 | 283,934 | 0.469 | 0.480 |
| 0.48–0.50 | 396,391 | 0.490 | 0.495 |
| 0.50–0.52 | 352,290 | 0.509 | 0.513 |
| 0.52–0.55 | 234,093 | 0.531 | 0.532 |
| 0.55–0.60 | 32,763 | 0.560 | 0.557 |
| 0.60–1.00 | 371 | 0.610 | 0.666 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: gap_idio (27829), sector_gap_med (26829), gap_z (16131), mkt_gap_med (14924), sector_id (13010), spy_gap (10356), gap (10236), spy_cc_prev (9630)
