# Gap model (open-aware direction) — data to 2026-12-24

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,799 | 0.538 | 0.532 | 0.586 / 0.590 | 0.585 / 31.2 | 0.585 / 46.7 | 38.7 |
| 2022 | 218,183 | 0.522 | 0.527 | 0.552 / 0.560 | 0.553 / 2.6 | 0.548 / 23.2 | 12.9 |
| 2023 | 219,393 | 0.524 | 0.516 | 0.583 / 0.509 | 0.577 / 23.3 | 0.530 / 1.5 | 14.5 |
| 2024 | 224,173 | 0.531 | 0.529 | 0.607 / 0.549 | 0.583 / 22.7 | 0.564 / 22.2 | 17.8 |
| 2025 | 223,902 | 0.531 | 0.523 | 0.592 / 0.587 | 0.593 / 44.5 | 0.576 / 29.5 | 17.9 |
| 2026 | 222,383 | 0.522 | 0.518 | 0.586 / 0.570 | 0.573 / 27.6 | 0.576 / 28.9 | 15.8 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.059, 'n': 78157, 'hit_rate': 0.5464, 'mean_bps': 18.8, 'longs': 42663, 'shorts': 35494}
- p0.57: {'coverage': 0.0124, 'n': 16369, 'hit_rate': 0.5643, 'mean_bps': 34.9, 'longs': 8623, 'shorts': 7746}
- p0.60: {'coverage': 0.0015, 'n': 1966, 'hit_rate': 0.5961, 'mean_bps': 54.0, 'longs': 929, 'shorts': 1037}
- p0.63: {'coverage': 0.0001, 'n': 141, 'hit_rate': 0.6241, 'mean_bps': 106.2, 'longs': 66, 'shorts': 75}
- top3: {'k': 3, 'days': 1502, 'long_hit_rate': 0.5843, 'short_hit_rate': 0.5608, 'long_bps': 29.1, 'short_bps': 26.9, 'ls_bps': 28.0}
- topk: {'k': 5, 'days': 1502, 'long_hit_rate': 0.5772, 'short_hit_rate': 0.563, 'long_bps': 25.3, 'short_bps': 25.4, 'ls_bps': 25.3}
- top10: {'k': 10, 'days': 1502, 'long_hit_rate': 0.5686, 'short_hit_rate': 0.5506, 'long_bps': 21.0, 'short_bps': 19.4, 'ls_bps': 20.2}
- decile_spread_bps: 19.5
- auc_rel: 0.5284
- base_up_rate: 0.5042
- accuracy_at_half: 0.5176
- auc: 0.5246

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 1,037 | 0.388 | 0.426 |
| 0.40–0.45 | 34,457 | 0.438 | 0.469 |
| 0.45–0.48 | 294,060 | 0.469 | 0.479 |
| 0.48–0.50 | 376,790 | 0.490 | 0.496 |
| 0.50–0.52 | 335,744 | 0.509 | 0.513 |
| 0.52–0.55 | 239,082 | 0.532 | 0.532 |
| 0.55–0.60 | 41,734 | 0.561 | 0.557 |
| 0.60–1.00 | 929 | 0.612 | 0.621 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: gap_idio (28106), sector_gap_med (27713), mkt_gap_med (17832), gap_z (16980), sector_id (15886), spy_gap (12376), spy_mom5 (11474), spy_cc_prev (11023)
