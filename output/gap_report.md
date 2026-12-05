# Gap model (open-aware direction) — data to 2026-12-04

P(open-to-close return beats the day's median) from what is known at the 9:30 open: the overnight gap (raw, vs SPY, vs the stock's ATR), yesterday's move, 5/20/60-day momentum, volume, range position, SPY's gap and momentum, the market's and the sector's median gap, day of week.

## Walk-forward by year (train on earlier years, test on the year shown; tradable names only; before costs)

| year | rows | AUC (vs median) | AUC (abs) | top-3 long / short hit | top-5 long hit / bps | bottom-5 short hit / bps | D10−D1 bps/day |
|---|---|---|---|---|---|---|---|
| 2021 | 215,295 | 0.537 | 0.528 | 0.568 / 0.610 | 0.592 / 24.9 | 0.597 / 39.9 | 36.0 |
| 2022 | 217,529 | 0.524 | 0.527 | 0.540 / 0.572 | 0.527 / 2.9 | 0.551 / 18.8 | 15.2 |
| 2023 | 218,398 | 0.524 | 0.517 | 0.577 / 0.539 | 0.567 / 11.7 | 0.542 / 8.9 | 15.2 |
| 2024 | 223,267 | 0.531 | 0.529 | 0.602 / 0.540 | 0.589 / 32.1 | 0.554 / 11.7 | 18.3 |
| 2025 | 223,152 | 0.532 | 0.522 | 0.597 / 0.589 | 0.574 / 27.5 | 0.586 / 36.4 | 19.4 |
| 2026 | 208,871 | 0.522 | 0.518 | 0.582 / 0.556 | 0.569 / 21.2 | 0.564 / 24.4 | 15.7 |

## Pooled out-of-sample

- p0.55: {'coverage': 0.0659, 'n': 86042, 'hit_rate': 0.5431, 'mean_bps': 17.9, 'longs': 45678, 'shorts': 40364}
- p0.57: {'coverage': 0.0126, 'n': 16477, 'hit_rate': 0.5617, 'mean_bps': 32.9, 'longs': 8480, 'shorts': 7997}
- p0.60: {'coverage': 0.0013, 'n': 1656, 'hit_rate': 0.6141, 'mean_bps': 51.7, 'longs': 821, 'shorts': 835}
- p0.63: {'coverage': 0.0001, 'n': 121, 'hit_rate': 0.6777, 'mean_bps': 155.5, 'longs': 72, 'shorts': 49}
- top3: {'k': 3, 'days': 1488, 'long_hit_rate': 0.5777, 'short_hit_rate': 0.5679, 'long_bps': 23.4, 'short_bps': 29.1, 'ls_bps': 26.2}
- topk: {'k': 5, 'days': 1488, 'long_hit_rate': 0.5696, 'short_hit_rate': 0.5656, 'long_bps': 20.1, 'short_bps': 23.3, 'ls_bps': 21.7}
- top10: {'k': 10, 'days': 1488, 'long_hit_rate': 0.5664, 'short_hit_rate': 0.5515, 'long_bps': 17.2, 'short_bps': 18.8, 'ls_bps': 18.0}
- decile_spread_bps: 20.0
- auc_rel: 0.5284
- base_up_rate: 0.5044
- accuracy_at_half: 0.5173
- auc: 0.5237

## Calibration (out of sample): predicted P(up) bin -> observed up rate

| bin | n | mean p | up rate |
|---|---|---|---|
| 0.00–0.40 | 835 | 0.389 | 0.393 |
| 0.40–0.45 | 39,529 | 0.439 | 0.473 |
| 0.45–0.48 | 295,587 | 0.469 | 0.481 |
| 0.48–0.50 | 362,743 | 0.490 | 0.495 |
| 0.50–0.52 | 324,145 | 0.509 | 0.513 |
| 0.52–0.55 | 237,995 | 0.532 | 0.531 |
| 0.55–0.60 | 44,857 | 0.561 | 0.554 |
| 0.60–1.00 | 821 | 0.613 | 0.621 |

Gate: pooled walk-forward top-5 long hit rate >= 0.55 AND top-5 short hit rate >= 0.53 AND long-short >= +10 bps/day before costs, and the latest test year's top-5 long >= 0.53 → **PASS**

Top features by gain: sector_gap_med (27742), gap_idio (26981), gap_z (17878), mkt_gap_med (16964), sector_id (14778), spy_gap (13198), spy_mom5 (11839), spy_cc_prev (11209)
