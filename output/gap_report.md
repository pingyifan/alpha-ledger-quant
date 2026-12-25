# Gap model (open-aware direction) — data to 2026-12-24

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,799 | 0.539 | 0.533 | 0.582 / 0.578 | 0.581 / 31.1 | 0.571 / 35.4 | 39.3 |
| 2022 | 218,033 | 0.524 | 0.525 | 0.534 / 0.558 | 0.534 / 7.8 | 0.547 / 14.3 | 18.3 |
| 2023 | 219,143 | 0.524 | 0.517 | 0.564 / 0.520 | 0.562 / 12.6 | 0.524 / 4.6 | 13.9 |
| 2024 | 223,919 | 0.532 | 0.529 | 0.594 / 0.552 | 0.587 / 28.4 | 0.553 / 14.8 | 18.8 |
| 2025 | 223,652 | 0.532 | 0.523 | 0.572 / 0.577 | 0.574 / 37.8 | 0.560 / 22.7 | 18.0 |
| 2026 | 222,136 | 0.522 | 0.518 | 0.606 / 0.576 | 0.598 / 29.5 | 0.558 / 22.1 | 14.9 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0533, 'n': 70454, 'hit_rate': 0.5498, 'mean_bps': 21.5, 'longs': 37901, 'shorts': 32553}
- p0.57: {'coverage': 0.0116, 'n': 15280, 'hit_rate': 0.5643, 'mean_bps': 36.4, 'longs': 7806, 'shorts': 7474}
- p0.60: {'coverage': 0.0012, 'n': 1636, 'hit_rate': 0.6149, 'mean_bps': 62.0, 'longs': 907, 'shorts': 729}
- p0.63: {'coverage': 0.0001, 'n': 139, 'hit_rate': 0.6763, 'mean_bps': 141.0, 'longs': 83, 'shorts': 56}
- top3: {'k': 3, 'days': 1502, 'long_hit_rate': 0.5752, 'short_hit_rate': 0.5601, 'long_bps': 26.4, 'short_bps': 23.4, 'ls_bps': 24.9}
- topk: {'k': 5, 'days': 1502, 'long_hit_rate': 0.5726, 'short_hit_rate': 0.5522, 'long_bps': 24.5, 'short_bps': 19.0, 'ls_bps': 21.8}
- top10: {'k': 10, 'days': 1502, 'long_hit_rate': 0.5651, 'short_hit_rate': 0.5495, 'long_bps': 20.3, 'short_bps': 17.2, 'ls_bps': 18.7}
- decile_spread_bps: 20.5
- auc_rel: 0.5287
- base_up_rate: 0.5042
- accuracy_at_half: 0.5168
- auc: 0.524

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 729 | 0.388 | 0.413 |
| 0.40–0.45 | 31,824 | 0.438 | 0.461 |
| 0.45–0.48 | 288,417 | 0.469 | 0.480 |
| 0.48–0.50 | 383,486 | 0.490 | 0.497 |
| 0.50–0.52 | 343,644 | 0.509 | 0.512 |
| 0.52–0.55 | 236,681 | 0.531 | 0.533 |
| 0.55–0.60 | 36,994 | 0.562 | 0.556 |
| 0.60–1.00 | 907 | 0.613 | 0.637 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: gap_idio (27741), sector_gap_med (25941), gap_z (16799), mkt_gap_med (15964), sector_id (12439), spy_gap (10393), spy_mom5 (9658), gap (9353)
