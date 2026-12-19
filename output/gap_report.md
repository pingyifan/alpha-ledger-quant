# Gap model (open-aware direction) — data to 2026-12-17

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 216,051 | 0.537 | 0.531 | 0.586 / 0.578 | 0.591 / 30.3 | 0.563 / 36.3 | 37.3 |
| 2022 | 218,284 | 0.524 | 0.524 | 0.542 / 0.568 | 0.539 / 1.1 | 0.563 / 31.5 | 14.1 |
| 2023 | 219,393 | 0.523 | 0.516 | 0.567 / 0.539 | 0.573 / 15.1 | 0.542 / 12.4 | 14.5 |
| 2024 | 224,171 | 0.532 | 0.530 | 0.615 / 0.564 | 0.586 / 28.3 | 0.554 / 13.1 | 17.5 |
| 2025 | 223,902 | 0.531 | 0.521 | 0.588 / 0.587 | 0.581 / 34.6 | 0.582 / 32.4 | 16.8 |
| 2026 | 217,878 | 0.521 | 0.517 | 0.585 / 0.590 | 0.580 / 22.5 | 0.580 / 26.2 | 13.4 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0544, 'n': 71840, 'hit_rate': 0.5504, 'mean_bps': 21.4, 'longs': 39657, 'shorts': 32183}
- p0.57: {'coverage': 0.0087, 'n': 11494, 'hit_rate': 0.5743, 'mean_bps': 41.0, 'longs': 6447, 'shorts': 5047}
- p0.60: {'coverage': 0.0006, 'n': 781, 'hit_rate': 0.6428, 'mean_bps': 81.6, 'longs': 444, 'shorts': 337}
- p0.63: {'coverage': 0.0, 'n': 40, 'hit_rate': 0.725, 'mean_bps': 213.4, 'longs': 33, 'shorts': 7}
- top3: {'k': 3, 'days': 1497, 'long_hit_rate': 0.5805, 'short_hit_rate': 0.5707, 'long_bps': 26.1, 'short_bps': 28.8, 'ls_bps': 27.4}
- topk: {'k': 5, 'days': 1497, 'long_hit_rate': 0.5749, 'short_hit_rate': 0.5638, 'long_bps': 22.0, 'short_bps': 25.3, 'ls_bps': 23.7}
- top10: {'k': 10, 'days': 1497, 'long_hit_rate': 0.5649, 'short_hit_rate': 0.5468, 'long_bps': 19.9, 'short_bps': 16.9, 'ls_bps': 18.4}
- decile_spread_bps: 18.9
- auc_rel: 0.5281
- base_up_rate: 0.5037
- accuracy_at_half: 0.5168
- auc: 0.5236

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 337 | 0.392 | 0.386 |
| 0.40–0.45 | 31,846 | 0.440 | 0.465 |
| 0.45–0.48 | 299,714 | 0.469 | 0.481 |
| 0.48–0.50 | 373,011 | 0.490 | 0.495 |
| 0.50–0.52 | 330,056 | 0.509 | 0.511 |
| 0.52–0.55 | 245,058 | 0.532 | 0.530 |
| 0.55–0.60 | 39,213 | 0.561 | 0.561 |
| 0.60–1.00 | 444 | 0.612 | 0.664 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (26911), gap_idio (26743), gap_z (17717), mkt_gap_med (15309), sector_id (12165), spy_gap (11334), spy_mom5 (10443), spy_cc_prev (9211)
