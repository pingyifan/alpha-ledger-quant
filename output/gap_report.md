# Gap model (open-aware direction) — data to 2026-12-10

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,799 | 0.538 | 0.531 | 0.577 / 0.598 | 0.593 / 35.3 | 0.584 / 49.1 | 38.1 |
| 2022 | 218,033 | 0.524 | 0.526 | 0.527 / 0.560 | 0.532 / 6.0 | 0.549 / 16.0 | 17.0 |
| 2023 | 219,143 | 0.525 | 0.518 | 0.553 / 0.519 | 0.568 / 16.1 | 0.526 / 2.9 | 14.7 |
| 2024 | 223,921 | 0.531 | 0.528 | 0.610 / 0.550 | 0.584 / 30.8 | 0.549 / 13.2 | 18.4 |
| 2025 | 223,652 | 0.530 | 0.521 | 0.584 / 0.575 | 0.571 / 35.9 | 0.571 / 25.2 | 18.4 |
| 2026 | 213,136 | 0.521 | 0.517 | 0.570 / 0.557 | 0.568 / 13.9 | 0.563 / 22.4 | 16.9 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0609, 'n': 79994, 'hit_rate': 0.5451, 'mean_bps': 18.4, 'longs': 43326, 'shorts': 36668}
- p0.57: {'coverage': 0.0116, 'n': 15288, 'hit_rate': 0.5568, 'mean_bps': 33.4, 'longs': 8341, 'shorts': 6947}
- p0.60: {'coverage': 0.0011, 'n': 1435, 'hit_rate': 0.5965, 'mean_bps': 69.9, 'longs': 826, 'shorts': 609}
- p0.63: {'coverage': 0.0001, 'n': 69, 'hit_rate': 0.6667, 'mean_bps': 236.4, 'longs': 50, 'shorts': 19}
- top3: {'k': 3, 'days': 1492, 'long_hit_rate': 0.5702, 'short_hit_rate': 0.5599, 'long_bps': 25.5, 'short_bps': 25.5, 'ls_bps': 25.5}
- topk: {'k': 5, 'days': 1492, 'long_hit_rate': 0.5694, 'short_hit_rate': 0.557, 'long_bps': 23.1, 'short_bps': 21.5, 'ls_bps': 22.3}
- top10: {'k': 10, 'days': 1492, 'long_hit_rate': 0.567, 'short_hit_rate': 0.5472, 'long_bps': 21.1, 'short_bps': 18.1, 'ls_bps': 19.6}
- decile_spread_bps: 20.5
- auc_rel: 0.5285
- base_up_rate: 0.5039
- accuracy_at_half: 0.5168
- auc: 0.5239

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 609 | 0.390 | 0.429 |
| 0.40–0.45 | 36,059 | 0.439 | 0.469 |
| 0.45–0.48 | 298,675 | 0.469 | 0.480 |
| 0.48–0.50 | 364,362 | 0.490 | 0.496 |
| 0.50–0.52 | 328,718 | 0.509 | 0.511 |
| 0.52–0.55 | 241,935 | 0.532 | 0.531 |
| 0.55–0.60 | 42,500 | 0.561 | 0.555 |
| 0.60–1.00 | 826 | 0.611 | 0.615 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (29797), gap_idio (27399), mkt_gap_med (16959), gap_z (16867), sector_id (15363), spy_gap (14172), spy_cc_prev (12465), spy_mom5 (11277)
