# Gap model (open-aware direction) — data to 2026-12-31

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,799 | 0.538 | 0.532 | 0.571 / 0.602 | 0.586 / 27.0 | 0.598 / 39.8 | 38.0 |
| 2022 | 218,183 | 0.525 | 0.527 | 0.542 / 0.562 | 0.544 / 3.9 | 0.553 / 9.7 | 13.7 |
| 2023 | 219,393 | 0.524 | 0.515 | 0.585 / 0.529 | 0.574 / 17.4 | 0.523 / 2.6 | 13.7 |
| 2024 | 224,171 | 0.531 | 0.529 | 0.611 / 0.540 | 0.583 / 30.2 | 0.539 / 15.5 | 19.5 |
| 2025 | 223,902 | 0.532 | 0.524 | 0.580 / 0.585 | 0.586 / 36.8 | 0.582 / 35.6 | 18.2 |
| 2026 | 225,990 | 0.523 | 0.519 | 0.603 / 0.572 | 0.582 / 25.0 | 0.559 / 29.3 | 16.8 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0588, 'n': 77999, 'hit_rate': 0.5477, 'mean_bps': 19.9, 'longs': 41954, 'shorts': 36045}
- p0.57: {'coverage': 0.0109, 'n': 14420, 'hit_rate': 0.5594, 'mean_bps': 31.3, 'longs': 7757, 'shorts': 6663}
- p0.60: {'coverage': 0.0009, 'n': 1257, 'hit_rate': 0.5823, 'mean_bps': 44.4, 'longs': 712, 'shorts': 545}
- p0.63: {'coverage': 0.0001, 'n': 70, 'hit_rate': 0.6286, 'mean_bps': 110.9, 'longs': 50, 'shorts': 20}
- top3: {'k': 3, 'days': 1506, 'long_hit_rate': 0.5821, 'short_hit_rate': 0.5651, 'long_bps': 27.5, 'short_bps': 26.7, 'ls_bps': 27.1}
- topk: {'k': 5, 'days': 1506, 'long_hit_rate': 0.5758, 'short_hit_rate': 0.5591, 'long_bps': 23.4, 'short_bps': 22.1, 'ls_bps': 22.8}
- top10: {'k': 10, 'days': 1506, 'long_hit_rate': 0.5698, 'short_hit_rate': 0.5521, 'long_bps': 21.0, 'short_bps': 18.4, 'ls_bps': 19.7}
- decile_spread_bps: 19.9
- auc_rel: 0.5291
- base_up_rate: 0.5039
- accuracy_at_half: 0.5174
- auc: 0.5245

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 545 | 0.390 | 0.457 |
| 0.40–0.45 | 35,500 | 0.439 | 0.463 |
| 0.45–0.48 | 298,822 | 0.469 | 0.480 |
| 0.48–0.50 | 371,999 | 0.490 | 0.496 |
| 0.50–0.52 | 332,816 | 0.509 | 0.512 |
| 0.52–0.55 | 245,802 | 0.532 | 0.531 |
| 0.55–0.60 | 41,242 | 0.561 | 0.556 |
| 0.60–1.00 | 712 | 0.612 | 0.612 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (28580), gap_idio (27814), mkt_gap_med (16606), gap_z (16470), sector_id (14775), spy_gap (11929), spy_mom5 (10361), gap (9980)
