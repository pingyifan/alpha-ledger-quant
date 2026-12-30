# Gap model (open-aware direction) — data to 2026-12-29

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,799 | 0.537 | 0.531 | 0.573 / 0.590 | 0.583 / 33.9 | 0.581 / 43.0 | 37.0 |
| 2022 | 218,183 | 0.524 | 0.528 | 0.519 / 0.563 | 0.539 / 1.1 | 0.561 / 20.9 | 14.9 |
| 2023 | 219,393 | 0.524 | 0.516 | 0.567 / 0.524 | 0.574 / 18.3 | 0.530 / -0.9 | 12.8 |
| 2024 | 224,171 | 0.531 | 0.529 | 0.609 / 0.550 | 0.583 / 29.5 | 0.533 / 11.0 | 18.3 |
| 2025 | 223,902 | 0.531 | 0.524 | 0.581 / 0.592 | 0.576 / 36.3 | 0.591 / 34.4 | 19.4 |
| 2026 | 224,186 | 0.523 | 0.519 | 0.586 / 0.584 | 0.591 / 31.4 | 0.555 / 25.3 | 18.2 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0588, 'n': 77969, 'hit_rate': 0.5477, 'mean_bps': 21.0, 'longs': 42513, 'shorts': 35456}
- p0.57: {'coverage': 0.0103, 'n': 13670, 'hit_rate': 0.5574, 'mean_bps': 33.7, 'longs': 7268, 'shorts': 6402}
- p0.60: {'coverage': 0.0009, 'n': 1183, 'hit_rate': 0.6019, 'mean_bps': 65.6, 'longs': 550, 'shorts': 633}
- p0.63: {'coverage': 0.0, 'n': 49, 'hit_rate': 0.6327, 'mean_bps': 137.7, 'longs': 25, 'shorts': 24}
- top3: {'k': 3, 'days': 1504, 'long_hit_rate': 0.5725, 'short_hit_rate': 0.5672, 'long_bps': 25.6, 'short_bps': 24.7, 'ls_bps': 25.2}
- topk: {'k': 5, 'days': 1504, 'long_hit_rate': 0.5745, 'short_hit_rate': 0.5585, 'long_bps': 25.1, 'short_bps': 22.3, 'ls_bps': 23.7}
- top10: {'k': 10, 'days': 1504, 'long_hit_rate': 0.5694, 'short_hit_rate': 0.5495, 'long_bps': 21.2, 'short_bps': 18.0, 'ls_bps': 19.6}
- decile_spread_bps: 20.0
- auc_rel: 0.5285
- base_up_rate: 0.5043
- accuracy_at_half: 0.5175
- auc: 0.5248

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 633 | 0.390 | 0.431 |
| 0.40–0.45 | 34,823 | 0.439 | 0.467 |
| 0.45–0.48 | 300,616 | 0.469 | 0.479 |
| 0.48–0.50 | 374,654 | 0.490 | 0.496 |
| 0.50–0.52 | 331,498 | 0.509 | 0.512 |
| 0.52–0.55 | 240,897 | 0.532 | 0.533 |
| 0.55–0.60 | 41,963 | 0.561 | 0.559 |
| 0.60–1.00 | 550 | 0.610 | 0.640 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: gap_idio (28296), sector_gap_med (27937), mkt_gap_med (17599), gap_z (17172), sector_id (15421), spy_gap (13310), spy_cc_prev (11543), spy_mom5 (10176)
