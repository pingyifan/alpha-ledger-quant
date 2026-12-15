# Gap model (open-aware direction) — data to 2026-12-15

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,799 | 0.536 | 0.529 | 0.568 / 0.606 | 0.581 / 27.4 | 0.579 / 41.6 | 36.6 |
| 2022 | 218,033 | 0.523 | 0.527 | 0.527 / 0.539 | 0.537 / -0.6 | 0.544 / 15.3 | 17.3 |
| 2023 | 219,143 | 0.525 | 0.517 | 0.579 / 0.525 | 0.565 / 12.7 | 0.522 / -0.1 | 15.5 |
| 2024 | 223,919 | 0.533 | 0.528 | 0.609 / 0.557 | 0.574 / 24.0 | 0.567 / 21.2 | 18.8 |
| 2025 | 223,652 | 0.532 | 0.524 | 0.597 / 0.552 | 0.575 / 30.1 | 0.566 / 33.3 | 18.8 |
| 2026 | 215,836 | 0.522 | 0.518 | 0.557 / 0.582 | 0.572 / 21.8 | 0.578 / 31.2 | 16.2 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0639, 'n': 84111, 'hit_rate': 0.5442, 'mean_bps': 19.1, 'longs': 44288, 'shorts': 39823}
- p0.57: {'coverage': 0.0133, 'n': 17477, 'hit_rate': 0.5583, 'mean_bps': 31.8, 'longs': 9483, 'shorts': 7994}
- p0.60: {'coverage': 0.0013, 'n': 1770, 'hit_rate': 0.6119, 'mean_bps': 61.9, 'longs': 1032, 'shorts': 738}
- p0.63: {'coverage': 0.0001, 'n': 137, 'hit_rate': 0.6715, 'mean_bps': 168.8, 'longs': 103, 'shorts': 34}
- top3: {'k': 3, 'days': 1495, 'long_hit_rate': 0.5728, 'short_hit_rate': 0.5601, 'long_bps': 19.9, 'short_bps': 26.7, 'ls_bps': 23.3}
- topk: {'k': 5, 'days': 1495, 'long_hit_rate': 0.5672, 'short_hit_rate': 0.5592, 'long_bps': 19.2, 'short_bps': 23.7, 'ls_bps': 21.5}
- top10: {'k': 10, 'days': 1495, 'long_hit_rate': 0.5627, 'short_hit_rate': 0.5493, 'long_bps': 18.0, 'short_bps': 19.0, 'ls_bps': 18.5}
- decile_spread_bps: 20.5
- auc_rel: 0.5283
- base_up_rate: 0.5035
- accuracy_at_half: 0.5168
- auc: 0.5239

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 738 | 0.389 | 0.408 |
| 0.40–0.45 | 39,085 | 0.439 | 0.470 |
| 0.45–0.48 | 286,202 | 0.469 | 0.480 |
| 0.48–0.50 | 370,653 | 0.490 | 0.495 |
| 0.50–0.52 | 337,867 | 0.509 | 0.511 |
| 0.52–0.55 | 237,549 | 0.532 | 0.531 |
| 0.55–0.60 | 43,256 | 0.562 | 0.554 |
| 0.60–1.00 | 1,032 | 0.614 | 0.626 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (28725), gap_idio (27174), mkt_gap_med (18036), gap_z (17726), sector_id (15461), spy_gap (12921), spy_mom5 (12687), spy_cc_prev (11498)
