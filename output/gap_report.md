# Gap model (open-aware direction) — data to 2026-11-30

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,908 | 0.538 | 0.530 | 0.554 / 0.603 | 0.566 / 22.9 | 0.577 / 39.7 | 37.3 |
| 2022 | 218,282 | 0.523 | 0.525 | 0.538 / 0.560 | 0.537 / 0.3 | 0.555 / 23.4 | 14.6 |
| 2023 | 219,147 | 0.524 | 0.517 | 0.575 / 0.507 | 0.562 / 12.0 | 0.518 / 0.7 | 14.0 |
| 2024 | 224,023 | 0.531 | 0.527 | 0.606 / 0.553 | 0.592 / 27.4 | 0.552 / 17.2 | 17.2 |
| 2025 | 223,902 | 0.531 | 0.524 | 0.592 / 0.599 | 0.589 / 34.4 | 0.590 / 34.5 | 17.5 |
| 2026 | 205,967 | 0.524 | 0.517 | 0.598 / 0.581 | 0.595 / 30.2 | 0.576 / 31.6 | 19.9 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0554, 'n': 72472, 'hit_rate': 0.5462, 'mean_bps': 20.0, 'longs': 40318, 'shorts': 32154}
- p0.57: {'coverage': 0.0096, 'n': 12547, 'hit_rate': 0.5644, 'mean_bps': 34.3, 'longs': 6861, 'shorts': 5686}
- p0.60: {'coverage': 0.0008, 'n': 1026, 'hit_rate': 0.6043, 'mean_bps': 65.4, 'longs': 564, 'shorts': 462}
- p0.63: {'coverage': 0.0, 'n': 39, 'hit_rate': 0.6923, 'mean_bps': 261.9, 'longs': 18, 'shorts': 21}
- top3: {'k': 3, 'days': 1484, 'long_hit_rate': 0.5768, 'short_hit_rate': 0.5669, 'long_bps': 23.3, 'short_bps': 26.5, 'ls_bps': 24.9}
- topk: {'k': 5, 'days': 1484, 'long_hit_rate': 0.573, 'short_hit_rate': 0.5611, 'long_bps': 21.1, 'short_bps': 24.4, 'ls_bps': 22.7}
- top10: {'k': 10, 'days': 1484, 'long_hit_rate': 0.5652, 'short_hit_rate': 0.5548, 'long_bps': 20.7, 'short_bps': 18.6, 'ls_bps': 19.6}
- decile_spread_bps: 20.0
- auc_rel: 0.5285
- base_up_rate: 0.5043
- accuracy_at_half: 0.5167
- auc: 0.5237

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 462 | 0.390 | 0.442 |
| 0.40–0.45 | 31,692 | 0.439 | 0.467 |
| 0.45–0.48 | 296,514 | 0.469 | 0.481 |
| 0.48–0.50 | 371,056 | 0.490 | 0.496 |
| 0.50–0.52 | 327,348 | 0.509 | 0.511 |
| 0.52–0.55 | 239,839 | 0.532 | 0.532 |
| 0.55–0.60 | 39,754 | 0.561 | 0.555 |
| 0.60–1.00 | 564 | 0.609 | 0.642 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (27527), gap_idio (27219), gap_z (18585), mkt_gap_med (16911), sector_id (13966), spy_gap (12723), spy_mom5 (10846), spy_cc_prev (10217)
