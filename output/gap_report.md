# Gap model (open-aware direction) — data to 2026-12-30

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,547 | 0.539 | 0.532 | 0.583 / 0.585 | 0.587 / 25.7 | 0.583 / 46.4 | 38.8 |
| 2022 | 217,932 | 0.522 | 0.526 | 0.513 / 0.559 | 0.528 / 2.4 | 0.549 / 16.5 | 14.9 |
| 2023 | 219,143 | 0.525 | 0.516 | 0.585 / 0.540 | 0.574 / 19.4 | 0.541 / 13.1 | 15.3 |
| 2024 | 223,919 | 0.532 | 0.529 | 0.602 / 0.553 | 0.584 / 25.1 | 0.549 / 15.0 | 19.2 |
| 2025 | 223,652 | 0.530 | 0.522 | 0.599 / 0.568 | 0.593 / 36.1 | 0.573 / 32.9 | 16.0 |
| 2026 | 224,838 | 0.522 | 0.519 | 0.577 / 0.592 | 0.571 / 23.0 | 0.563 / 28.3 | 17.7 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0697, 'n': 92402, 'hit_rate': 0.5449, 'mean_bps': 19.0, 'longs': 49695, 'shorts': 42707}
- p0.57: {'coverage': 0.014, 'n': 18609, 'hit_rate': 0.5626, 'mean_bps': 34.5, 'longs': 10068, 'shorts': 8541}
- p0.60: {'coverage': 0.0015, 'n': 2027, 'hit_rate': 0.6152, 'mean_bps': 68.9, 'longs': 1060, 'shorts': 967}
- p0.63: {'coverage': 0.0002, 'n': 212, 'hit_rate': 0.6934, 'mean_bps': 149.5, 'longs': 126, 'shorts': 86}
- top3: {'k': 3, 'days': 1505, 'long_hit_rate': 0.5765, 'short_hit_rate': 0.5661, 'long_bps': 23.2, 'short_bps': 29.7, 'ls_bps': 26.4}
- topk: {'k': 5, 'days': 1505, 'long_hit_rate': 0.5729, 'short_hit_rate': 0.5596, 'long_bps': 22.0, 'short_bps': 25.4, 'ls_bps': 23.7}
- top10: {'k': 10, 'days': 1505, 'long_hit_rate': 0.5639, 'short_hit_rate': 0.5498, 'long_bps': 19.7, 'short_bps': 19.2, 'ls_bps': 19.4}
- decile_spread_bps: 20.3
- auc_rel: 0.5284
- base_up_rate: 0.5041
- accuracy_at_half: 0.5172
- auc: 0.5241

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 967 | 0.387 | 0.396 |
| 0.40–0.45 | 41,740 | 0.439 | 0.470 |
| 0.45–0.48 | 301,288 | 0.469 | 0.481 |
| 0.48–0.50 | 360,490 | 0.490 | 0.495 |
| 0.50–0.52 | 323,558 | 0.509 | 0.511 |
| 0.52–0.55 | 247,293 | 0.532 | 0.531 |
| 0.55–0.60 | 48,635 | 0.562 | 0.555 |
| 0.60–1.00 | 1,060 | 0.614 | 0.625 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (28559), gap_idio (27350), gap_z (17456), mkt_gap_med (16991), sector_id (15045), spy_gap (13285), spy_cc_prev (11896), spy_mom5 (11107)
