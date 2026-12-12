# Gap model (open-aware direction) — data to 2026-12-11

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,799 | 0.537 | 0.529 | 0.565 / 0.606 | 0.589 / 28.4 | 0.590 / 49.6 | 35.5 |
| 2022 | 218,033 | 0.524 | 0.526 | 0.531 / 0.552 | 0.533 / 0.4 | 0.547 / 16.2 | 17.4 |
| 2023 | 219,143 | 0.525 | 0.518 | 0.571 / 0.544 | 0.566 / 13.3 | 0.526 / 8.3 | 14.6 |
| 2024 | 223,919 | 0.530 | 0.528 | 0.583 / 0.548 | 0.585 / 28.7 | 0.559 / 12.3 | 16.2 |
| 2025 | 223,652 | 0.531 | 0.522 | 0.581 / 0.585 | 0.578 / 29.9 | 0.582 / 31.4 | 17.4 |
| 2026 | 214,036 | 0.522 | 0.517 | 0.576 / 0.570 | 0.568 / 19.7 | 0.577 / 34.2 | 14.0 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0591, 'n': 77712, 'hit_rate': 0.5447, 'mean_bps': 19.5, 'longs': 42085, 'shorts': 35627}
- p0.57: {'coverage': 0.0115, 'n': 15176, 'hit_rate': 0.5703, 'mean_bps': 37.8, 'longs': 8157, 'shorts': 7019}
- p0.60: {'coverage': 0.0014, 'n': 1842, 'hit_rate': 0.6325, 'mean_bps': 60.9, 'longs': 945, 'shorts': 897}
- p0.63: {'coverage': 0.0002, 'n': 202, 'hit_rate': 0.6832, 'mean_bps': 140.9, 'longs': 114, 'shorts': 88}
- top3: {'k': 3, 'days': 1493, 'long_hit_rate': 0.5678, 'short_hit_rate': 0.5675, 'long_bps': 18.8, 'short_bps': 29.8, 'ls_bps': 24.3}
- topk: {'k': 5, 'days': 1493, 'long_hit_rate': 0.5699, 'short_hit_rate': 0.5633, 'long_bps': 20.1, 'short_bps': 25.2, 'ls_bps': 22.7}
- top10: {'k': 10, 'days': 1493, 'long_hit_rate': 0.5658, 'short_hit_rate': 0.5459, 'long_bps': 19.4, 'short_bps': 17.2, 'ls_bps': 18.3}
- decile_spread_bps: 19.1
- auc_rel: 0.5281
- base_up_rate: 0.5039
- accuracy_at_half: 0.5168
- auc: 0.5236

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 897 | 0.387 | 0.367 |
| 0.40–0.45 | 34,730 | 0.439 | 0.472 |
| 0.45–0.48 | 293,710 | 0.469 | 0.480 |
| 0.48–0.50 | 371,416 | 0.490 | 0.495 |
| 0.50–0.52 | 332,389 | 0.509 | 0.511 |
| 0.52–0.55 | 239,355 | 0.532 | 0.531 |
| 0.55–0.60 | 41,140 | 0.561 | 0.555 |
| 0.60–1.00 | 945 | 0.615 | 0.632 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: gap_idio (26939), sector_gap_med (26503), mkt_gap_med (15765), gap_z (15725), sector_id (14541), spy_gap (11910), spy_mom5 (10637), spy_cc_prev (10300)
