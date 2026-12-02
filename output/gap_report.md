# Gap model (open-aware direction) — data to 2026-12-02

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,799 | 0.538 | 0.531 | 0.562 / 0.599 | 0.583 / 31.4 | 0.581 / 45.9 | 37.0 |
| 2022 | 218,031 | 0.523 | 0.523 | 0.531 / 0.548 | 0.531 / 4.1 | 0.551 / 21.7 | 14.0 |
| 2023 | 218,898 | 0.525 | 0.517 | 0.571 / 0.540 | 0.575 / 14.4 | 0.538 / 11.0 | 14.5 |
| 2024 | 223,771 | 0.531 | 0.528 | 0.618 / 0.538 | 0.597 / 29.1 | 0.543 / 7.8 | 17.2 |
| 2025 | 223,652 | 0.531 | 0.522 | 0.587 / 0.579 | 0.578 / 34.9 | 0.579 / 34.9 | 18.4 |
| 2026 | 207,535 | 0.522 | 0.515 | 0.586 / 0.563 | 0.586 / 34.8 | 0.560 / 27.0 | 13.6 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0613, 'n': 80132, 'hit_rate': 0.545, 'mean_bps': 19.1, 'longs': 43323, 'shorts': 36809}
- p0.57: {'coverage': 0.0123, 'n': 16053, 'hit_rate': 0.5654, 'mean_bps': 35.1, 'longs': 8824, 'shorts': 7229}
- p0.60: {'coverage': 0.0013, 'n': 1698, 'hit_rate': 0.5966, 'mean_bps': 64.6, 'longs': 969, 'shorts': 729}
- p0.63: {'coverage': 0.0001, 'n': 133, 'hit_rate': 0.7143, 'mean_bps': 197.3, 'longs': 85, 'shorts': 48}
- top3: {'k': 3, 'days': 1486, 'long_hit_rate': 0.5756, 'short_hit_rate': 0.5612, 'long_bps': 24.1, 'short_bps': 26.5, 'ls_bps': 25.3}
- topk: {'k': 5, 'days': 1486, 'long_hit_rate': 0.575, 'short_hit_rate': 0.5587, 'long_bps': 24.7, 'short_bps': 24.7, 'ls_bps': 24.7}
- top10: {'k': 10, 'days': 1486, 'long_hit_rate': 0.5655, 'short_hit_rate': 0.5499, 'long_bps': 21.2, 'short_bps': 19.5, 'ls_bps': 20.3}
- decile_spread_bps: 19.1
- auc_rel: 0.5284
- base_up_rate: 0.5044
- accuracy_at_half: 0.5163
- auc: 0.5231

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 729 | 0.388 | 0.422 |
| 0.40–0.45 | 36,080 | 0.439 | 0.472 |
| 0.45–0.48 | 295,143 | 0.469 | 0.481 |
| 0.48–0.50 | 365,998 | 0.490 | 0.497 |
| 0.50–0.52 | 327,478 | 0.509 | 0.512 |
| 0.52–0.55 | 238,935 | 0.532 | 0.529 |
| 0.55–0.60 | 42,354 | 0.562 | 0.557 |
| 0.60–1.00 | 969 | 0.613 | 0.611 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: gap_idio (27478), sector_gap_med (27430), mkt_gap_med (17434), gap_z (17047), sector_id (15135), spy_gap (14102), spy_mom5 (10825), spy_cc_prev (10379)
