# Gap model (open-aware direction) — data to 2026-12-28

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,295 | 0.539 | 0.532 | 0.587 / 0.595 | 0.583 / 33.2 | 0.587 / 45.1 | 39.1 |
| 2022 | 217,681 | 0.524 | 0.525 | 0.534 / 0.550 | 0.533 / 3.2 | 0.546 / 13.3 | 15.8 |
| 2023 | 218,893 | 0.524 | 0.515 | 0.568 / 0.500 | 0.585 / 23.0 | 0.525 / 5.8 | 13.3 |
| 2024 | 223,667 | 0.531 | 0.527 | 0.581 / 0.546 | 0.584 / 23.7 | 0.553 / 10.1 | 18.3 |
| 2025 | 223,402 | 0.532 | 0.523 | 0.605 / 0.573 | 0.587 / 34.8 | 0.570 / 34.8 | 18.6 |
| 2026 | 222,788 | 0.523 | 0.520 | 0.604 / 0.581 | 0.594 / 30.8 | 0.565 / 31.7 | 19.5 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0543, 'n': 71722, 'hit_rate': 0.5494, 'mean_bps': 21.4, 'longs': 39248, 'shorts': 32474}
- p0.57: {'coverage': 0.0111, 'n': 14666, 'hit_rate': 0.5682, 'mean_bps': 39.0, 'longs': 7577, 'shorts': 7089}
- p0.60: {'coverage': 0.0012, 'n': 1536, 'hit_rate': 0.6243, 'mean_bps': 69.7, 'longs': 812, 'shorts': 724}
- p0.63: {'coverage': 0.0001, 'n': 109, 'hit_rate': 0.6697, 'mean_bps': 108.0, 'longs': 69, 'shorts': 40}
- top3: {'k': 3, 'days': 1503, 'long_hit_rate': 0.5797, 'short_hit_rate': 0.5576, 'long_bps': 23.4, 'short_bps': 23.8, 'ls_bps': 23.6}
- topk: {'k': 5, 'days': 1503, 'long_hit_rate': 0.5778, 'short_hit_rate': 0.5577, 'long_bps': 24.8, 'short_bps': 23.5, 'ls_bps': 24.1}
- top10: {'k': 10, 'days': 1503, 'long_hit_rate': 0.5685, 'short_hit_rate': 0.5476, 'long_bps': 21.0, 'short_bps': 17.7, 'ls_bps': 19.4}
- decile_spread_bps: 20.7
- auc_rel: 0.529
- base_up_rate: 0.5043
- accuracy_at_half: 0.5168
- auc: 0.5239

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 724 | 0.389 | 0.394 |
| 0.40–0.45 | 31,750 | 0.438 | 0.466 |
| 0.45–0.48 | 288,448 | 0.469 | 0.481 |
| 0.48–0.50 | 381,798 | 0.490 | 0.496 |
| 0.50–0.52 | 342,719 | 0.509 | 0.512 |
| 0.52–0.55 | 237,039 | 0.532 | 0.532 |
| 0.55–0.60 | 38,436 | 0.561 | 0.559 |
| 0.60–1.00 | 812 | 0.612 | 0.640 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: gap_idio (27872), sector_gap_med (26886), gap_z (16862), mkt_gap_med (14780), sector_id (12674), spy_gap (10730), spy_mom5 (10413), gap (9599)
