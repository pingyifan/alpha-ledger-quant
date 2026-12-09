# Gap model (open-aware direction) — data to 2026-12-08

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,799 | 0.536 | 0.528 | 0.571 / 0.607 | 0.587 / 28.6 | 0.598 / 50.9 | 35.5 |
| 2022 | 218,033 | 0.524 | 0.525 | 0.530 / 0.550 | 0.527 / 2.9 | 0.540 / 15.5 | 16.6 |
| 2023 | 219,143 | 0.524 | 0.515 | 0.575 / 0.539 | 0.575 / 16.5 | 0.538 / 11.0 | 13.8 |
| 2024 | 223,919 | 0.531 | 0.527 | 0.589 / 0.538 | 0.581 / 26.7 | 0.548 / 13.7 | 16.6 |
| 2025 | 223,652 | 0.531 | 0.522 | 0.589 / 0.572 | 0.585 / 33.7 | 0.571 / 26.3 | 17.0 |
| 2026 | 211,336 | 0.523 | 0.519 | 0.589 / 0.559 | 0.562 / 17.1 | 0.545 / 20.9 | 15.0 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0532, 'n': 69734, 'hit_rate': 0.5459, 'mean_bps': 20.7, 'longs': 38063, 'shorts': 31671}
- p0.57: {'coverage': 0.0093, 'n': 12196, 'hit_rate': 0.5677, 'mean_bps': 38.8, 'longs': 6556, 'shorts': 5640}
- p0.60: {'coverage': 0.0008, 'n': 1063, 'hit_rate': 0.6425, 'mean_bps': 64.5, 'longs': 588, 'shorts': 475}
- p0.63: {'coverage': 0.0001, 'n': 70, 'hit_rate': 0.7571, 'mean_bps': 220.5, 'longs': 47, 'shorts': 23}
- top3: {'k': 3, 'days': 1490, 'long_hit_rate': 0.5736, 'short_hit_rate': 0.5609, 'long_bps': 21.8, 'short_bps': 24.0, 'ls_bps': 22.9}
- topk: {'k': 5, 'days': 1490, 'long_hit_rate': 0.5695, 'short_hit_rate': 0.557, 'long_bps': 20.9, 'short_bps': 23.1, 'ls_bps': 22.0}
- top10: {'k': 10, 'days': 1490, 'long_hit_rate': 0.5604, 'short_hit_rate': 0.5511, 'long_bps': 17.8, 'short_bps': 20.0, 'ls_bps': 18.9}
- decile_spread_bps: 19.1
- auc_rel: 0.5281
- base_up_rate: 0.5041
- accuracy_at_half: 0.5159
- auc: 0.5229

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 475 | 0.389 | 0.377 |
| 0.40–0.45 | 31,196 | 0.439 | 0.469 |
| 0.45–0.48 | 290,136 | 0.469 | 0.481 |
| 0.48–0.50 | 375,972 | 0.490 | 0.497 |
| 0.50–0.52 | 337,356 | 0.509 | 0.511 |
| 0.52–0.55 | 238,684 | 0.532 | 0.531 |
| 0.55–0.60 | 37,475 | 0.561 | 0.556 |
| 0.60–1.00 | 588 | 0.612 | 0.658 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (27182), gap_idio (26935), gap_z (17877), mkt_gap_med (16370), sector_id (13590), spy_gap (11553), spy_cc_prev (9903), spy_mom5 (9751)
