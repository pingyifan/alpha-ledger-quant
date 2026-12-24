# Gap model (open-aware direction) — data to 2026-12-23

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,547 | 0.539 | 0.533 | 0.599 / 0.610 | 0.591 / 34.0 | 0.590 / 42.8 | 37.8 |
| 2022 | 217,782 | 0.524 | 0.527 | 0.540 / 0.564 | 0.535 / -2.0 | 0.551 / 29.7 | 14.4 |
| 2023 | 218,893 | 0.524 | 0.517 | 0.576 / 0.520 | 0.562 / 14.5 | 0.519 / 2.8 | 13.3 |
| 2024 | 223,667 | 0.532 | 0.528 | 0.597 / 0.556 | 0.577 / 22.4 | 0.540 / 8.4 | 18.7 |
| 2025 | 223,402 | 0.531 | 0.524 | 0.588 / 0.580 | 0.578 / 35.4 | 0.566 / 26.8 | 17.7 |
| 2026 | 220,804 | 0.521 | 0.517 | 0.579 / 0.575 | 0.575 / 21.4 | 0.568 / 23.3 | 15.0 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.056, 'n': 73925, 'hit_rate': 0.5485, 'mean_bps': 21.7, 'longs': 40625, 'shorts': 33300}
- p0.57: {'coverage': 0.0111, 'n': 14620, 'hit_rate': 0.5653, 'mean_bps': 37.1, 'longs': 7754, 'shorts': 6866}
- p0.60: {'coverage': 0.0011, 'n': 1461, 'hit_rate': 0.6427, 'mean_bps': 79.2, 'longs': 791, 'shorts': 670}
- p0.63: {'coverage': 0.0001, 'n': 128, 'hit_rate': 0.6875, 'mean_bps': 156.6, 'longs': 71, 'shorts': 57}
- top3: {'k': 3, 'days': 1501, 'long_hit_rate': 0.5798, 'short_hit_rate': 0.5674, 'long_bps': 24.4, 'short_bps': 26.6, 'ls_bps': 25.5}
- topk: {'k': 5, 'days': 1501, 'long_hit_rate': 0.5695, 'short_hit_rate': 0.5558, 'long_bps': 20.9, 'short_bps': 22.3, 'ls_bps': 21.6}
- top10: {'k': 10, 'days': 1501, 'long_hit_rate': 0.5664, 'short_hit_rate': 0.5487, 'long_bps': 19.6, 'short_bps': 17.8, 'ls_bps': 18.7}
- decile_spread_bps: 19.4
- auc_rel: 0.5286
- base_up_rate: 0.504
- accuracy_at_half: 0.5175
- auc: 0.5246

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 670 | 0.387 | 0.382 |
| 0.40–0.45 | 32,630 | 0.439 | 0.470 |
| 0.45–0.48 | 293,831 | 0.469 | 0.480 |
| 0.48–0.50 | 372,875 | 0.490 | 0.495 |
| 0.50–0.52 | 338,014 | 0.509 | 0.511 |
| 0.52–0.55 | 241,450 | 0.532 | 0.533 |
| 0.55–0.60 | 39,834 | 0.561 | 0.560 |
| 0.60–1.00 | 791 | 0.613 | 0.664 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: gap_idio (27543), sector_gap_med (27145), gap_z (17117), mkt_gap_med (14948), sector_id (12630), spy_gap (11641), spy_mom5 (9793), spy_cc_prev (9687)
