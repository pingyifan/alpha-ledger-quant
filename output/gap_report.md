# Gap model (open-aware direction) — data to 2026-12-16

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,799 | 0.538 | 0.532 | 0.564 / 0.581 | 0.587 / 32.8 | 0.583 / 44.0 | 36.8 |
| 2022 | 218,033 | 0.524 | 0.524 | 0.540 / 0.566 | 0.535 / -2.5 | 0.554 / 27.7 | 14.4 |
| 2023 | 219,143 | 0.525 | 0.517 | 0.563 / 0.527 | 0.568 / 18.1 | 0.527 / 4.9 | 14.9 |
| 2024 | 223,919 | 0.531 | 0.530 | 0.597 / 0.554 | 0.584 / 20.3 | 0.544 / 10.3 | 18.4 |
| 2025 | 223,652 | 0.531 | 0.523 | 0.591 / 0.587 | 0.578 / 38.6 | 0.578 / 33.3 | 18.3 |
| 2026 | 216,736 | 0.522 | 0.516 | 0.570 / 0.567 | 0.566 / 18.5 | 0.572 / 31.8 | 15.1 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0628, 'n': 82682, 'hit_rate': 0.546, 'mean_bps': 19.0, 'longs': 43495, 'shorts': 39187}
- p0.57: {'coverage': 0.0128, 'n': 16859, 'hit_rate': 0.5725, 'mean_bps': 38.7, 'longs': 9087, 'shorts': 7772}
- p0.60: {'coverage': 0.0013, 'n': 1758, 'hit_rate': 0.6251, 'mean_bps': 71.5, 'longs': 955, 'shorts': 803}
- p0.63: {'coverage': 0.0002, 'n': 214, 'hit_rate': 0.6776, 'mean_bps': 117.5, 'longs': 118, 'shorts': 96}
- top3: {'k': 3, 'days': 1496, 'long_hit_rate': 0.5706, 'short_hit_rate': 0.5635, 'long_bps': 22.7, 'short_bps': 28.9, 'ls_bps': 25.8}
- topk: {'k': 5, 'days': 1496, 'long_hit_rate': 0.5698, 'short_hit_rate': 0.5596, 'long_bps': 21.0, 'short_bps': 25.3, 'ls_bps': 23.1}
- top10: {'k': 10, 'days': 1496, 'long_hit_rate': 0.5657, 'short_hit_rate': 0.5484, 'long_bps': 18.7, 'short_bps': 18.5, 'ls_bps': 18.6}
- decile_spread_bps: 19.6
- auc_rel: 0.5284
- base_up_rate: 0.5035
- accuracy_at_half: 0.5173
- auc: 0.5239

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 803 | 0.386 | 0.391 |
| 0.40–0.45 | 38,384 | 0.439 | 0.467 |
| 0.45–0.48 | 298,087 | 0.469 | 0.480 |
| 0.48–0.50 | 367,965 | 0.490 | 0.495 |
| 0.50–0.52 | 330,812 | 0.509 | 0.512 |
| 0.52–0.55 | 237,736 | 0.532 | 0.530 |
| 0.55–0.60 | 42,540 | 0.562 | 0.554 |
| 0.60–1.00 | 955 | 0.614 | 0.639 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (27063), gap_idio (26662), gap_z (17590), mkt_gap_med (16052), sector_id (13657), spy_gap (13079), spy_mom5 (10761), spy_cc_prev (9543)
