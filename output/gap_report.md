# Gap model (open-aware direction) — data to 2026-12-03

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,547 | 0.538 | 0.530 | 0.597 / 0.598 | 0.587 / 32.3 | 0.589 / 44.8 | 38.4 |
| 2022 | 217,780 | 0.523 | 0.526 | 0.542 / 0.554 | 0.543 / 5.1 | 0.543 / 17.5 | 13.3 |
| 2023 | 218,648 | 0.524 | 0.516 | 0.599 / 0.537 | 0.590 / 19.5 | 0.530 / 7.4 | 14.4 |
| 2024 | 223,519 | 0.531 | 0.528 | 0.612 / 0.568 | 0.593 / 27.2 | 0.561 / 15.3 | 17.9 |
| 2025 | 223,402 | 0.531 | 0.523 | 0.588 / 0.563 | 0.583 / 34.2 | 0.570 / 26.1 | 18.2 |
| 2026 | 208,196 | 0.521 | 0.517 | 0.566 / 0.575 | 0.570 / 23.2 | 0.562 / 23.9 | 14.4 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0511, 'n': 66803, 'hit_rate': 0.5493, 'mean_bps': 21.3, 'longs': 36311, 'shorts': 30492}
- p0.57: {'coverage': 0.0093, 'n': 12134, 'hit_rate': 0.5683, 'mean_bps': 35.0, 'longs': 6415, 'shorts': 5719}
- p0.60: {'coverage': 0.0009, 'n': 1159, 'hit_rate': 0.623, 'mean_bps': 63.1, 'longs': 640, 'shorts': 519}
- p0.63: {'coverage': 0.0001, 'n': 74, 'hit_rate': 0.7703, 'mean_bps': 234.1, 'longs': 48, 'shorts': 26}
- top3: {'k': 3, 'days': 1487, 'long_hit_rate': 0.5842, 'short_hit_rate': 0.5656, 'long_bps': 26.3, 'short_bps': 26.3, 'ls_bps': 26.3}
- topk: {'k': 5, 'days': 1487, 'long_hit_rate': 0.5778, 'short_hit_rate': 0.559, 'long_bps': 23.6, 'short_bps': 22.5, 'ls_bps': 23.0}
- top10: {'k': 10, 'days': 1487, 'long_hit_rate': 0.5639, 'short_hit_rate': 0.5528, 'long_bps': 18.5, 'short_bps': 19.6, 'ls_bps': 19.0}
- decile_spread_bps: 19.4
- auc_rel: 0.5282
- base_up_rate: 0.5045
- accuracy_at_half: 0.5167
- auc: 0.5237

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 519 | 0.389 | 0.418 |
| 0.40–0.45 | 29,973 | 0.439 | 0.466 |
| 0.45–0.48 | 288,091 | 0.469 | 0.480 |
| 0.48–0.50 | 377,849 | 0.490 | 0.497 |
| 0.50–0.52 | 337,515 | 0.509 | 0.512 |
| 0.52–0.55 | 236,834 | 0.532 | 0.531 |
| 0.55–0.60 | 35,671 | 0.561 | 0.559 |
| 0.60–1.00 | 640 | 0.612 | 0.656 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: gap_idio (26920), sector_gap_med (26037), gap_z (16411), mkt_gap_med (15168), sector_id (12550), spy_gap (10894), spy_mom5 (10746), gap (9531)
