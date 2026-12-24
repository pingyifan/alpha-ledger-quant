# Playbook priors, backtested on the full panel

900 tickers, 2016-01-04 to 2026-12-23, 2,364,510 stock-days (2,312,335 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +2.0 bps, t = 1.58, n = 64,028) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.4 bps/session for that side, clears 4 bps costs (t = 5.19, n = 13,028) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.8 bps/session for that side (t = -14.8, n = 60,592) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.0 bps/session for that side, clears 4 bps costs (t = 8.32, n = 12,232) |
| fade a +5% gap (short) | goes the other way: -22.4 bps/session for that side (t = -5.19, n = 13,028) |
| fade a -5% gap (long) | goes the other way: -43.0 bps/session for that side (t = -8.32, n = 12,232) |
| day-two fade after a +10% day (short) | supported: +12.4 bps/session for that side, clears 4 bps costs (t = 2.24, n = 7,723) |
| day-two bounce after a -10% day (long) | supported: +69.4 bps/session for that side, clears 4 bps costs (t = 9.01, n = 6,211) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.5 bps/session for that side, clears 4 bps costs (t = 4.96, n = 8,441) |
| 20-day momentum top decile (long) | positive but inside costs (+2.0 bps vs 4 bps, t = 4.13, n = 232,121) |
| 20-day momentum bottom decile (short) | goes the other way: -2.8 bps/session for that side (t = -5.56, n = 232,353) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,232 | -43.0 | -37.9 | 46.4% | 53.3% | -8.32 |
| -5% < gap <= -2% | full | 60,592 | +19.8 | +18.6 | 52.5% | 47.1% | 14.8 |
| -2% < gap <= -1% | full | 150,210 | +9.5 | +13.2 | 52.7% | 46.8% | 15.88 |
| -1% < gap <= -0.3% | full | 425,975 | +3.0 | +8.0 | 52.2% | 47.3% | 11.07 |
| flat (|gap| < 0.3%) | full | 872,561 | -0.1 | +2.1 | 50.5% | 48.5% | -0.67 |
| +0.3% <= gap < +1% | full | 539,630 | +0.2 | +0.0 | 49.6% | 49.6% | 0.75 |
| +1% <= gap < +2% | full | 174,079 | +5.7 | +3.4 | 50.6% | 50.6% | 10.51 |
| +2% <= gap < +5% | full | 64,028 | +2.0 | -5.1 | 49.0% | 49.0% | 1.58 |
| gap >= +5% | full | 13,028 | +22.4 | -1.5 | 49.7% | 49.7% | 5.19 |
| gap <= -5% | last_24m | 2,911 | -19.3 | -29.1 | 47.6% | 52.3% | -1.93 |
| -5% < gap <= -2% | last_24m | 15,339 | +23.4 | +34.3 | 54.8% | 44.9% | 8.43 |
| -2% < gap <= -1% | last_24m | 35,531 | +21.3 | +21.1 | 54.6% | 45.1% | 16.12 |
| -1% < gap <= -0.3% | last_24m | 86,581 | +7.0 | +8.5 | 52.3% | 47.3% | 11.02 |
| flat (|gap| < 0.3%) | last_24m | 149,163 | +0.2 | +0.0 | 50.0% | 48.3% | 0.55 |
| +0.3% <= gap < +1% | last_24m | 99,962 | -3.0 | -4.9 | 48.3% | 48.3% | -5.36 |
| +1% <= gap < +2% | last_24m | 39,864 | -2.8 | -7.2 | 48.3% | 48.3% | -2.48 |
| +2% <= gap < +5% | last_24m | 16,281 | -25.1 | -26.8 | 45.7% | 45.7% | -10.15 |
| gap >= +5% | last_24m | 3,259 | -46.2 | -53.0 | 43.5% | 43.5% | -5.79 |
| gap <= -5% | last_12m | 1,510 | +20.9 | +7.3 | 50.7% | 49.2% | 1.57 |
| -5% < gap <= -2% | last_12m | 8,365 | +16.3 | +26.9 | 53.7% | 45.9% | 4.5 |
| -2% < gap <= -1% | last_12m | 20,154 | +5.3 | +13.3 | 52.7% | 47.0% | 3.21 |
| -1% < gap <= -0.3% | last_12m | 44,239 | +2.5 | +5.3 | 51.3% | 48.4% | 2.75 |
| flat (|gap| < 0.3%) | last_12m | 66,199 | -3.9 | -3.8 | 48.5% | 48.2% | -5.72 |
| +0.3% <= gap < +1% | last_12m | 49,109 | -8.0 | -10.5 | 46.8% | 46.8% | -9.61 |
| +1% <= gap < +2% | last_12m | 24,239 | -6.0 | -13.6 | 46.9% | 46.9% | -4.06 |
| +2% <= gap < +5% | last_12m | 9,696 | +6.1 | -2.4 | 49.4% | 49.4% | 2.0 |
| gap >= +5% | last_12m | 1,888 | -20.8 | -33.1 | 45.7% | 45.7% | -2.04 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,723 | -12.4 | -16.4 | 47.9% | 47.9% | -2.24 |
| yesterday +5% to +10% | full | 38,657 | +1.5 | +0.0 | 49.7% | 49.7% | 0.93 |
| yesterday -5% to -10% | full | 36,629 | +19.5 | +15.4 | 52.1% | 47.6% | 10.36 |
| yesterday -10% or worse | full | 6,211 | +69.4 | +42.0 | 53.8% | 45.9% | 9.01 |
| yesterday +10% or more | last_24m | 1,834 | -54.2 | -59.4 | 42.9% | 42.9% | -5.67 |
| yesterday +5% to +10% | last_24m | 9,471 | +14.3 | +8.8 | 51.3% | 51.3% | 4.42 |
| yesterday -5% to -10% | last_24m | 8,834 | +35.3 | +25.8 | 54.0% | 45.8% | 9.0 |
| yesterday -10% or worse | last_24m | 1,557 | -6.0 | -3.9 | 49.3% | 50.6% | -0.51 |
| yesterday +10% or more | last_12m | 942 | +6.3 | +0.0 | 49.9% | 49.9% | 0.44 |
| yesterday +5% to +10% | last_12m | 5,758 | +23.2 | +21.6 | 52.9% | 52.9% | 5.47 |
| yesterday -5% to -10% | last_12m | 5,111 | -3.7 | -0.3 | 49.8% | 50.0% | -0.77 |
| yesterday -10% or worse | last_12m | 776 | -46.8 | -41.2 | 46.0% | 54.0% | -2.68 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,441 | +33.5 | +11.2 | 50.9% | 4.96 |
| 3-day return -15% to -10% | full | 20,335 | +18.8 | +9.1 | 51.0% | 6.69 |
| 3-day return >= +15% | full | 11,496 | +0.8 | -3.3 | 49.4% | 0.19 |
| 3-day return <= -15% | last_24m | 2,119 | +9.9 | -6.9 | 49.2% | 0.87 |
| 3-day return -15% to -10% | last_24m | 5,133 | +22.3 | -1.1 | 49.8% | 3.74 |
| 3-day return >= +15% | last_24m | 2,731 | +13.7 | +8.8 | 51.4% | 1.84 |
| 3-day return <= -15% | last_12m | 963 | +27.2 | +11.1 | 50.9% | 1.94 |
| 3-day return -15% to -10% | last_12m | 2,806 | -6.8 | -14.1 | 47.5% | -1.0 |
| 3-day return >= +15% | last_12m | 1,635 | +23.9 | +20.7 | 52.8% | 2.44 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 232,121 | +2.0 | +2.5 | 50.4% | 4.13 |
| momentum bottom decile (20d) | full | 232,353 | +2.8 | +1.8 | 50.2% | 5.56 |
| momentum top decile (20d) | last_24m | 45,068 | +3.5 | +3.1 | 50.5% | 2.87 |
| momentum bottom decile (20d) | last_24m | 45,072 | +1.3 | +0.0 | 49.9% | 1.02 |
| momentum top decile (20d) | last_12m | 22,572 | +4.5 | +0.0 | 49.9% | 2.47 |
| momentum bottom decile (20d) | last_12m | 22,572 | -5.2 | -3.7 | 48.9% | -2.86 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,693 | 52.8% | +10.4 |
| 2017 | 197,404 | 51.4% | +2.6 |
| 2018 | 201,091 | 49.3% | -6.5 |
| 2019 | 205,179 | 52.6% | +6.7 |
| 2020 | 210,127 | 49.7% | +0.6 |
| 2021 | 216,286 | 50.2% | +0.7 |
| 2022 | 217,918 | 50.0% | +1.2 |
| 2023 | 219,246 | 51.6% | +6.1 |
| 2024 | 223,959 | 50.3% | -0.8 |
| 2025 | 223,518 | 51.0% | +4.2 |
| 2026 | 220,914 | 49.3% | -1.4 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,760 | +1.9 | +5.5 | 54.0% | 1.19 |
| SPY gap >= +0.5% | full | 437 | +8.5 | +22.3 | 60.0% | 1.71 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 442 | +1.4 | +4.4 | 52.9% | 0.56 |
| SPY after a -1% day | full | 305 | +6.5 | +1.0 | 51.5% | 0.84 |
| SPY all sessions | last_24m | 501 | +1.0 | +5.0 | 52.3% | 0.25 |
| SPY gap >= +0.5% | last_24m | 83 | -8.4 | -5.6 | 48.2% | -0.78 |
| SPY gap <= -0.5% | last_24m | 71 | +17.4 | +0.9 | 52.1% | 0.87 |
| SPY after 3 up days | last_24m | 78 | +1.9 | +1.0 | 51.3% | 0.31 |
| SPY after a -1% day | last_24m | 62 | +30.4 | +6.9 | 58.1% | 1.34 |
| SPY all sessions | last_12m | 251 | -2.1 | +2.6 | 51.8% | -0.44 |
| SPY gap >= +0.5% | last_12m | 45 | -0.7 | -5.6 | 46.7% | -0.06 |
| SPY gap <= -0.5% | last_12m | 35 | -0.4 | -2.6 | 48.6% | -0.03 |
| SPY after 3 up days | last_12m | 32 | +1.6 | +4.7 | 53.1% | 0.18 |
| SPY after a -1% day | last_12m | 30 | -14.5 | -11.7 | 46.7% | -0.77 |

| Year | n | SPY share up (open-to-close) | Mean OC (bps) |
|---|---|---|---|
| 2016 | 252 | 55.2% | +6.0 |
| 2017 | 251 | 53.4% | +2.3 |
| 2018 | 251 | 50.6% | -6.8 |
| 2019 | 252 | 54.8% | +5.4 |
| 2020 | 253 | 58.1% | +2.0 |
| 2021 | 252 | 54.4% | +3.8 |
| 2022 | 251 | 50.6% | -1.5 |
| 2023 | 250 | 58.8% | +7.3 |
| 2024 | 252 | 53.6% | +0.5 |
| 2025 | 250 | 52.4% | +3.9 |
| 2026 | 246 | 52.0% | -1.9 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
