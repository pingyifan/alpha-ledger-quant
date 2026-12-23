# Gap model (open-aware direction) — data to 2026-12-21

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,799 | 0.538 | 0.531 | 0.573 / 0.605 | 0.581 / 29.1 | 0.587 / 44.7 | 37.0 |
| 2022 | 218,033 | 0.524 | 0.527 | 0.547 / 0.570 | 0.543 / 6.4 | 0.555 / 16.1 | 17.0 |
| 2023 | 219,143 | 0.524 | 0.516 | 0.556 / 0.516 | 0.561 / 10.1 | 0.520 / -0.2 | 12.8 |
| 2024 | 223,919 | 0.532 | 0.530 | 0.583 / 0.552 | 0.572 / 18.3 | 0.561 / 21.0 | 18.2 |
| 2025 | 223,652 | 0.532 | 0.523 | 0.579 / 0.588 | 0.578 / 35.7 | 0.573 / 30.8 | 17.7 |
| 2026 | 219,436 | 0.522 | 0.517 | 0.581 / 0.570 | 0.575 / 16.7 | 0.566 / 24.6 | 13.8 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0489, 'n': 64504, 'hit_rate': 0.549, 'mean_bps': 21.7, 'longs': 34273, 'shorts': 30231}
- p0.57: {'coverage': 0.0105, 'n': 13839, 'hit_rate': 0.5663, 'mean_bps': 36.2, 'longs': 6772, 'shorts': 7067}
- p0.60: {'coverage': 0.0011, 'n': 1505, 'hit_rate': 0.6179, 'mean_bps': 68.0, 'longs': 742, 'shorts': 763}
- p0.63: {'coverage': 0.0001, 'n': 89, 'hit_rate': 0.6966, 'mean_bps': 224.7, 'longs': 53, 'shorts': 36}
- top3: {'k': 3, 'days': 1499, 'long_hit_rate': 0.5697, 'short_hit_rate': 0.5666, 'long_bps': 20.0, 'short_bps': 26.6, 'ls_bps': 23.3}
- topk: {'k': 5, 'days': 1499, 'long_hit_rate': 0.5684, 'short_hit_rate': 0.5602, 'long_bps': 19.4, 'short_bps': 22.9, 'ls_bps': 21.1}
- top10: {'k': 10, 'days': 1499, 'long_hit_rate': 0.5609, 'short_hit_rate': 0.5498, 'long_bps': 19.3, 'short_bps': 17.6, 'ls_bps': 18.4}
- decile_spread_bps: 19.4
- auc_rel: 0.5288
- base_up_rate: 0.504
- accuracy_at_half: 0.5171
- auc: 0.5241

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 763 | 0.389 | 0.406 |
| 0.40–0.45 | 29,468 | 0.438 | 0.466 |
| 0.45–0.48 | 283,873 | 0.469 | 0.479 |
| 0.48–0.50 | 388,365 | 0.490 | 0.496 |
| 0.50–0.52 | 347,726 | 0.509 | 0.512 |
| 0.52–0.55 | 235,514 | 0.531 | 0.532 |
| 0.55–0.60 | 33,531 | 0.561 | 0.559 |
| 0.60–1.00 | 742 | 0.612 | 0.643 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: gap_idio (27064), sector_gap_med (25300), gap_z (15597), mkt_gap_med (14014), sector_id (12903), spy_gap (10481), gap (9802), spy_mom5 (9147)
