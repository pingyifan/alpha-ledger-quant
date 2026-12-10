# Gap model (open-aware direction) — data to 2026-12-09

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,547 | 0.538 | 0.531 | 0.581 / 0.595 | 0.583 / 30.0 | 0.581 / 39.2 | 37.2 |
| 2022 | 217,782 | 0.523 | 0.526 | 0.539 / 0.563 | 0.540 / 4.3 | 0.533 / 8.6 | 13.2 |
| 2023 | 218,893 | 0.524 | 0.515 | 0.557 / 0.539 | 0.567 / 16.1 | 0.530 / 2.1 | 12.5 |
| 2024 | 223,667 | 0.531 | 0.529 | 0.607 / 0.542 | 0.590 / 26.1 | 0.550 / 12.0 | 17.5 |
| 2025 | 223,402 | 0.530 | 0.522 | 0.592 / 0.591 | 0.570 / 33.7 | 0.587 / 39.6 | 15.7 |
| 2026 | 212,000 | 0.522 | 0.516 | 0.576 / 0.573 | 0.571 / 27.9 | 0.567 / 31.4 | 13.0 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0557, 'n': 73043, 'hit_rate': 0.548, 'mean_bps': 19.4, 'longs': 39923, 'shorts': 33120}
- p0.57: {'coverage': 0.0105, 'n': 13709, 'hit_rate': 0.5681, 'mean_bps': 37.0, 'longs': 7543, 'shorts': 6166}
- p0.60: {'coverage': 0.0009, 'n': 1242, 'hit_rate': 0.6047, 'mean_bps': 65.5, 'longs': 716, 'shorts': 526}
- p0.63: {'coverage': 0.0001, 'n': 66, 'hit_rate': 0.6364, 'mean_bps': 110.1, 'longs': 43, 'shorts': 23}
- top3: {'k': 3, 'days': 1491, 'long_hit_rate': 0.5755, 'short_hit_rate': 0.5672, 'long_bps': 24.7, 'short_bps': 25.3, 'ls_bps': 25.0}
- topk: {'k': 5, 'days': 1491, 'long_hit_rate': 0.5704, 'short_hit_rate': 0.558, 'long_bps': 23.0, 'short_bps': 22.1, 'ls_bps': 22.5}
- top10: {'k': 10, 'days': 1491, 'long_hit_rate': 0.5653, 'short_hit_rate': 0.551, 'long_bps': 19.6, 'short_bps': 16.1, 'ls_bps': 17.9}
- decile_spread_bps: 18.2
- auc_rel: 0.5281
- base_up_rate: 0.5042
- accuracy_at_half: 0.5166
- auc: 0.5234

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 526 | 0.390 | 0.416 |
| 0.40–0.45 | 32,594 | 0.439 | 0.466 |
| 0.45–0.48 | 294,524 | 0.469 | 0.482 |
| 0.48–0.50 | 371,580 | 0.490 | 0.496 |
| 0.50–0.52 | 332,425 | 0.509 | 0.512 |
| 0.52–0.55 | 239,719 | 0.532 | 0.531 |
| 0.55–0.60 | 39,207 | 0.561 | 0.558 |
| 0.60–1.00 | 716 | 0.611 | 0.620 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (28140), gap_idio (27231), gap_z (17109), mkt_gap_med (16025), sector_id (14040), spy_gap (11543), spy_mom5 (11543), spy_cc_prev (10985)
