# Gap model (open-aware direction) — data to 2026-12-16

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 216,051 | 0.538 | 0.531 | 0.566 / 0.603 | 0.574 / 24.2 | 0.587 / 43.2 | 37.1 |
| 2022 | 218,284 | 0.524 | 0.527 | 0.526 / 0.546 | 0.538 / 1.2 | 0.539 / 15.2 | 16.2 |
| 2023 | 219,393 | 0.524 | 0.517 | 0.572 / 0.533 | 0.574 / 17.1 | 0.531 / 1.1 | 15.9 |
| 2024 | 224,171 | 0.531 | 0.529 | 0.602 / 0.533 | 0.572 / 26.1 | 0.532 / 2.6 | 16.8 |
| 2025 | 223,902 | 0.531 | 0.524 | 0.599 / 0.615 | 0.582 / 29.0 | 0.586 / 32.4 | 16.4 |
| 2026 | 216,977 | 0.521 | 0.517 | 0.577 / 0.596 | 0.570 / 22.6 | 0.578 / 38.3 | 15.2 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0713, 'n': 93983, 'hit_rate': 0.5444, 'mean_bps': 18.1, 'longs': 49990, 'shorts': 43993}
- p0.57: {'coverage': 0.0152, 'n': 20101, 'hit_rate': 0.567, 'mean_bps': 36.5, 'longs': 10585, 'shorts': 9516}
- p0.60: {'coverage': 0.0016, 'n': 2173, 'hit_rate': 0.6107, 'mean_bps': 62.3, 'longs': 1137, 'shorts': 1036}
- p0.63: {'coverage': 0.0001, 'n': 194, 'hit_rate': 0.7062, 'mean_bps': 135.4, 'longs': 107, 'shorts': 87}
- top3: {'k': 3, 'days': 1496, 'long_hit_rate': 0.5735, 'short_hit_rate': 0.5709, 'long_bps': 24.1, 'short_bps': 27.9, 'ls_bps': 26.0}
- topk: {'k': 5, 'days': 1496, 'long_hit_rate': 0.5683, 'short_hit_rate': 0.5588, 'long_bps': 20.0, 'short_bps': 22.0, 'ls_bps': 21.0}
- top10: {'k': 10, 'days': 1496, 'long_hit_rate': 0.5624, 'short_hit_rate': 0.5461, 'long_bps': 18.1, 'short_bps': 17.7, 'ls_bps': 17.9}
- decile_spread_bps: 19.6
- auc_rel: 0.5282
- base_up_rate: 0.5035
- accuracy_at_half: 0.5175
- auc: 0.5245

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 1,036 | 0.387 | 0.410 |
| 0.40–0.45 | 42,957 | 0.438 | 0.471 |
| 0.45–0.48 | 297,892 | 0.469 | 0.480 |
| 0.48–0.50 | 357,983 | 0.490 | 0.495 |
| 0.50–0.52 | 323,635 | 0.509 | 0.510 |
| 0.52–0.55 | 245,285 | 0.532 | 0.531 |
| 0.55–0.60 | 48,853 | 0.562 | 0.555 |
| 0.60–1.00 | 1,137 | 0.613 | 0.630 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (28764), gap_idio (26787), mkt_gap_med (17817), gap_z (17513), sector_id (15674), spy_gap (13404), spy_mom5 (12322), spy_cc_prev (12104)
