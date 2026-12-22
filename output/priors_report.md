# Playbook priors, backtested on the full panel

902 tickers, 2016-01-04 to 2026-12-21, 2,368,412 stock-days (2,315,925 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +2.1 bps, t = 1.65, n = 64,208) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.8 bps/session for that side, clears 4 bps costs (t = 5.26, n = 13,066) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.5 bps/session for that side (t = -14.59, n = 60,672) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.1 bps/session for that side, clears 4 bps costs (t = 8.31, n = 12,252) |
| fade a +5% gap (short) | goes the other way: -22.8 bps/session for that side (t = -5.26, n = 13,066) |
| fade a -5% gap (long) | goes the other way: -43.1 bps/session for that side (t = -8.31, n = 12,252) |
| day-two fade after a +10% day (short) | supported: +11.3 bps/session for that side, clears 4 bps costs (t = 2.04, n = 7,763) |
| day-two bounce after a -10% day (long) | supported: +69.2 bps/session for that side, clears 4 bps costs (t = 9.0, n = 6,229) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.4 bps/session for that side, clears 4 bps costs (t = 4.96, n = 8,481) |
| 20-day momentum top decile (long) | positive but inside costs (+1.9 bps vs 4 bps, t = 4.03, n = 232,459) |
| 20-day momentum bottom decile (short) | goes the other way: -2.7 bps/session for that side (t = -5.28, n = 232,686) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,252 | -43.1 | -37.7 | 46.4% | 53.3% | -8.31 |
| -5% < gap <= -2% | full | 60,672 | +19.5 | +18.2 | 52.4% | 47.1% | 14.59 |
| -2% < gap <= -1% | full | 150,479 | +9.4 | +13.0 | 52.7% | 46.8% | 15.6 |
| -1% < gap <= -0.3% | full | 426,732 | +2.9 | +8.0 | 52.1% | 47.3% | 10.87 |
| flat (|gap| < 0.3%) | full | 874,064 | -0.1 | +2.1 | 50.5% | 48.5% | -0.85 |
| +0.3% <= gap < +1% | full | 540,049 | +0.2 | +0.0 | 49.6% | 49.6% | 0.71 |
| +1% <= gap < +2% | full | 174,403 | +5.7 | +3.4 | 50.6% | 50.6% | 10.63 |
| +2% <= gap < +5% | full | 64,208 | +2.1 | -5.1 | 49.0% | 49.0% | 1.65 |
| gap >= +5% | full | 13,066 | +22.8 | -1.3 | 49.8% | 49.8% | 5.26 |
| gap <= -5% | last_24m | 2,895 | -19.7 | -29.6 | 47.6% | 52.3% | -1.95 |
| -5% < gap <= -2% | last_24m | 15,330 | +23.0 | +34.1 | 54.7% | 45.0% | 8.27 |
| -2% < gap <= -1% | last_24m | 35,592 | +20.8 | +20.7 | 54.5% | 45.2% | 15.77 |
| -1% < gap <= -0.3% | last_24m | 87,026 | +7.1 | +8.9 | 52.4% | 47.2% | 11.26 |
| flat (|gap| < 0.3%) | last_24m | 149,322 | +0.2 | +0.0 | 50.0% | 48.3% | 0.56 |
| +0.3% <= gap < +1% | last_24m | 99,548 | -3.0 | -5.0 | 48.3% | 48.3% | -5.28 |
| +1% <= gap < +2% | last_24m | 39,828 | -2.7 | -7.1 | 48.3% | 48.3% | -2.35 |
| +2% <= gap < +5% | last_24m | 16,366 | -24.9 | -26.9 | 45.7% | 45.7% | -10.1 |
| gap >= +5% | last_24m | 3,264 | -46.8 | -53.1 | 43.5% | 43.5% | -5.83 |
| gap <= -5% | last_12m | 1,485 | +20.1 | +7.5 | 50.8% | 49.1% | 1.48 |
| -5% < gap <= -2% | last_12m | 8,333 | +15.6 | +26.4 | 53.6% | 46.1% | 4.27 |
| -2% < gap <= -1% | last_12m | 20,170 | +4.8 | +12.3 | 52.5% | 47.1% | 2.89 |
| -1% < gap <= -0.3% | last_12m | 44,551 | +2.5 | +5.4 | 51.3% | 48.3% | 2.77 |
| flat (|gap| < 0.3%) | last_12m | 66,851 | -3.9 | -3.8 | 48.6% | 48.2% | -5.81 |
| +0.3% <= gap < +1% | last_12m | 48,788 | -7.9 | -10.7 | 46.9% | 46.9% | -9.45 |
| +1% <= gap < +2% | last_12m | 24,228 | -5.9 | -13.5 | 46.9% | 46.9% | -4.0 |
| +2% <= gap < +5% | last_12m | 9,782 | +6.0 | -2.7 | 49.3% | 49.3% | 1.99 |
| gap >= +5% | last_12m | 1,895 | -22.7 | -33.8 | 45.5% | 45.5% | -2.21 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,763 | -11.3 | -16.0 | 48.0% | 48.0% | -2.04 |
| yesterday +5% to +10% | full | 38,807 | +1.4 | +0.0 | 49.7% | 49.7% | 0.89 |
| yesterday -5% to -10% | full | 36,784 | +19.2 | +15.3 | 52.0% | 47.6% | 10.24 |
| yesterday -10% or worse | full | 6,229 | +69.2 | +41.4 | 53.8% | 45.9% | 9.0 |
| yesterday +10% or more | last_24m | 1,849 | -51.9 | -58.1 | 43.1% | 43.1% | -5.43 |
| yesterday +5% to +10% | last_24m | 9,518 | +14.3 | +8.7 | 51.3% | 51.3% | 4.4 |
| yesterday -5% to -10% | last_24m | 8,868 | +34.8 | +25.1 | 53.9% | 45.9% | 8.87 |
| yesterday -10% or worse | last_24m | 1,562 | -7.2 | -4.1 | 49.2% | 50.7% | -0.61 |
| yesterday +10% or more | last_12m | 955 | +7.8 | +2.6 | 50.0% | 50.0% | 0.55 |
| yesterday +5% to +10% | last_12m | 5,807 | +23.1 | +21.0 | 52.8% | 52.8% | 5.44 |
| yesterday -5% to -10% | last_12m | 5,132 | -4.8 | -1.7 | 49.6% | 50.2% | -0.99 |
| yesterday -10% or worse | last_12m | 778 | -48.1 | -44.4 | 45.9% | 54.1% | -2.75 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,481 | +33.4 | +10.9 | 50.8% | 4.96 |
| 3-day return -15% to -10% | full | 20,450 | +18.5 | +9.0 | 51.0% | 6.63 |
| 3-day return >= +15% | full | 11,567 | +1.1 | -3.3 | 49.4% | 0.27 |
| 3-day return <= -15% | last_24m | 2,137 | +9.6 | -7.0 | 49.1% | 0.85 |
| 3-day return -15% to -10% | last_24m | 5,184 | +21.5 | -1.8 | 49.7% | 3.62 |
| 3-day return >= +15% | last_24m | 2,758 | +13.1 | +8.2 | 51.3% | 1.76 |
| 3-day return <= -15% | last_12m | 972 | +26.9 | +9.5 | 50.7% | 1.93 |
| 3-day return -15% to -10% | last_12m | 2,829 | -8.1 | -15.5 | 47.4% | -1.2 |
| 3-day return >= +15% | last_12m | 1,662 | +22.4 | +18.9 | 52.8% | 2.31 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 232,459 | +1.9 | +2.4 | 50.4% | 4.03 |
| momentum bottom decile (20d) | full | 232,686 | +2.7 | +1.7 | 50.2% | 5.28 |
| momentum top decile (20d) | last_24m | 45,091 | +3.3 | +2.9 | 50.5% | 2.7 |
| momentum bottom decile (20d) | last_24m | 45,121 | +0.9 | +0.0 | 49.8% | 0.69 |
| momentum top decile (20d) | last_12m | 22,681 | +3.9 | +0.0 | 49.8% | 2.16 |
| momentum bottom decile (20d) | last_12m | 22,711 | -5.5 | -3.9 | 48.9% | -3.03 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,985 | 52.8% | +10.4 |
| 2017 | 197,803 | 51.4% | +2.6 |
| 2018 | 201,593 | 49.3% | -6.5 |
| 2019 | 205,684 | 52.6% | +6.6 |
| 2020 | 210,633 | 49.7% | +0.6 |
| 2021 | 216,790 | 50.2% | +0.7 |
| 2022 | 218,420 | 50.0% | +1.2 |
| 2023 | 219,746 | 51.6% | +6.1 |
| 2024 | 224,463 | 50.3% | -0.8 |
| 2025 | 224,018 | 51.0% | +4.2 |
| 2026 | 219,790 | 49.2% | -1.6 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,758 | +1.9 | +5.5 | 54.0% | 1.17 |
| SPY gap >= +0.5% | full | 437 | +8.5 | +22.3 | 60.0% | 1.71 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 441 | +1.4 | +4.5 | 53.1% | 0.57 |
| SPY after a -1% day | full | 305 | +6.5 | +1.0 | 51.5% | 0.84 |
| SPY all sessions | last_24m | 500 | +1.0 | +5.2 | 52.4% | 0.24 |
| SPY gap >= +0.5% | last_24m | 83 | -8.4 | -5.6 | 48.2% | -0.78 |
| SPY gap <= -0.5% | last_24m | 71 | +17.4 | +0.9 | 52.1% | 0.87 |
| SPY after 3 up days | last_24m | 77 | +2.0 | +1.9 | 51.9% | 0.31 |
| SPY after a -1% day | last_24m | 62 | +30.4 | +6.9 | 58.1% | 1.34 |
| SPY all sessions | last_12m | 251 | -2.1 | +4.5 | 52.2% | -0.44 |
| SPY gap >= +0.5% | last_12m | 45 | -0.7 | -5.6 | 46.7% | -0.06 |
| SPY gap <= -0.5% | last_12m | 35 | -0.4 | -2.6 | 48.6% | -0.03 |
| SPY after 3 up days | last_12m | 32 | +3.5 | +7.6 | 56.2% | 0.4 |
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
| 2026 | 244 | 52.0% | -2.3 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
