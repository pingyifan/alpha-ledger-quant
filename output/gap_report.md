# Gap model (open-aware direction) — data to 2026-12-14

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 216,051 | 0.539 | 0.532 | 0.591 / 0.601 | 0.582 / 26.7 | 0.582 / 40.0 | 39.6 |
| 2022 | 218,284 | 0.523 | 0.524 | 0.544 / 0.552 | 0.529 / -7.2 | 0.550 / 22.9 | 13.8 |
| 2023 | 219,393 | 0.524 | 0.517 | 0.585 / 0.528 | 0.578 / 18.2 | 0.530 / 8.1 | 15.4 |
| 2024 | 224,171 | 0.531 | 0.528 | 0.611 / 0.554 | 0.583 / 28.7 | 0.548 / 7.6 | 17.1 |
| 2025 | 223,902 | 0.530 | 0.523 | 0.596 / 0.593 | 0.583 / 31.4 | 0.570 / 30.1 | 16.9 |
| 2026 | 215,175 | 0.520 | 0.516 | 0.573 / 0.573 | 0.574 / 24.5 | 0.556 / 21.6 | 13.4 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0644, 'n': 84874, 'hit_rate': 0.5443, 'mean_bps': 18.5, 'longs': 45907, 'shorts': 38967}
- p0.57: {'coverage': 0.0127, 'n': 16770, 'hit_rate': 0.5665, 'mean_bps': 36.9, 'longs': 8961, 'shorts': 7809}
- p0.60: {'coverage': 0.0012, 'n': 1554, 'hit_rate': 0.6409, 'mean_bps': 83.0, 'longs': 861, 'shorts': 693}
- p0.63: {'coverage': 0.0001, 'n': 116, 'hit_rate': 0.7328, 'mean_bps': 210.8, 'longs': 80, 'shorts': 36}
- top3: {'k': 3, 'days': 1494, 'long_hit_rate': 0.5837, 'short_hit_rate': 0.5669, 'long_bps': 24.6, 'short_bps': 27.7, 'ls_bps': 26.2}
- topk: {'k': 5, 'days': 1494, 'long_hit_rate': 0.5714, 'short_hit_rate': 0.5558, 'long_bps': 20.4, 'short_bps': 21.7, 'ls_bps': 21.0}
- top10: {'k': 10, 'days': 1494, 'long_hit_rate': 0.5621, 'short_hit_rate': 0.5515, 'long_bps': 18.6, 'short_bps': 18.5, 'ls_bps': 18.6}
- decile_spread_bps: 19.3
- auc_rel: 0.5281
- base_up_rate: 0.5036
- accuracy_at_half: 0.5167
- auc: 0.5235

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 693 | 0.389 | 0.368 |
| 0.40–0.45 | 38,274 | 0.439 | 0.469 |
| 0.45–0.48 | 300,098 | 0.469 | 0.481 |
| 0.48–0.50 | 362,995 | 0.490 | 0.496 |
| 0.50–0.52 | 324,527 | 0.509 | 0.511 |
| 0.52–0.55 | 244,482 | 0.532 | 0.530 |
| 0.55–0.60 | 45,046 | 0.561 | 0.552 |
| 0.60–1.00 | 861 | 0.613 | 0.648 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (27113), gap_idio (26928), gap_z (17424), mkt_gap_med (16613), sector_id (13442), spy_gap (12117), spy_cc_prev (11204), spy_mom5 (10173)
