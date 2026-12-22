# Gap model (open-aware direction) — data to 2026-12-21

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 216,051 | 0.539 | 0.532 | 0.587 / 0.582 | 0.588 / 35.0 | 0.579 / 42.4 | 36.4 |
| 2022 | 218,284 | 0.522 | 0.527 | 0.527 / 0.587 | 0.526 / -1.7 | 0.562 / 25.6 | 16.0 |
| 2023 | 219,393 | 0.524 | 0.517 | 0.585 / 0.519 | 0.580 / 20.8 | 0.522 / 2.4 | 15.5 |
| 2024 | 224,171 | 0.531 | 0.529 | 0.620 / 0.569 | 0.595 / 32.4 | 0.559 / 18.5 | 18.0 |
| 2025 | 223,902 | 0.531 | 0.521 | 0.588 / 0.579 | 0.585 / 40.3 | 0.577 / 29.0 | 18.8 |
| 2026 | 219,680 | 0.521 | 0.516 | 0.579 / 0.590 | 0.567 / 13.2 | 0.573 / 29.6 | 15.2 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0635, 'n': 83892, 'hit_rate': 0.5468, 'mean_bps': 19.7, 'longs': 45130, 'shorts': 38762}
- p0.57: {'coverage': 0.0136, 'n': 17990, 'hit_rate': 0.5596, 'mean_bps': 31.2, 'longs': 9505, 'shorts': 8485}
- p0.60: {'coverage': 0.0017, 'n': 2205, 'hit_rate': 0.6045, 'mean_bps': 60.7, 'longs': 1207, 'shorts': 998}
- p0.63: {'coverage': 0.0002, 'n': 259, 'hit_rate': 0.6641, 'mean_bps': 131.4, 'longs': 150, 'shorts': 109}
- top3: {'k': 3, 'days': 1499, 'long_hit_rate': 0.5813, 'short_hit_rate': 0.5708, 'long_bps': 26.8, 'short_bps': 28.0, 'ls_bps': 27.4}
- topk: {'k': 5, 'days': 1499, 'long_hit_rate': 0.5736, 'short_hit_rate': 0.5617, 'long_bps': 23.4, 'short_bps': 24.6, 'ls_bps': 24.0}
- top10: {'k': 10, 'days': 1499, 'long_hit_rate': 0.5648, 'short_hit_rate': 0.5499, 'long_bps': 20.9, 'short_bps': 18.5, 'ls_bps': 19.7}
- decile_spread_bps: 19.9
- auc_rel: 0.5283
- base_up_rate: 0.5039
- accuracy_at_half: 0.5173
- auc: 0.5241

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 998 | 0.387 | 0.397 |
| 0.40–0.45 | 37,764 | 0.438 | 0.468 |
| 0.45–0.48 | 297,203 | 0.469 | 0.480 |
| 0.48–0.50 | 366,968 | 0.490 | 0.495 |
| 0.50–0.52 | 330,534 | 0.509 | 0.512 |
| 0.52–0.55 | 242,884 | 0.532 | 0.531 |
| 0.55–0.60 | 43,923 | 0.562 | 0.556 |
| 0.60–1.00 | 1,207 | 0.614 | 0.606 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (28581), gap_idio (27408), gap_z (17338), mkt_gap_med (16591), sector_id (15134), spy_gap (13372), spy_mom5 (11469), spy_cc_prev (11432)
