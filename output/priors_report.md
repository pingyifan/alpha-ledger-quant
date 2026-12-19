# Playbook priors, backtested on the full panel

902 tickers, 2016-01-04 to 2026-12-18, 2,366,609 stock-days (2,314,122 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +2.0 bps, t = 1.62, n = 64,183) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.8 bps/session for that side, clears 4 bps costs (t = 5.27, n = 13,066) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.5 bps/session for that side (t = -14.55, n = 60,658) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.1 bps/session for that side, clears 4 bps costs (t = 8.32, n = 12,249) |
| fade a +5% gap (short) | goes the other way: -22.8 bps/session for that side (t = -5.27, n = 13,066) |
| fade a -5% gap (long) | goes the other way: -43.1 bps/session for that side (t = -8.32, n = 12,249) |
| day-two fade after a +10% day (short) | supported: +11.6 bps/session for that side, clears 4 bps costs (t = 2.09, n = 7,748) |
| day-two bounce after a -10% day (long) | supported: +69.3 bps/session for that side, clears 4 bps costs (t = 9.01, n = 6,230) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.4 bps/session for that side, clears 4 bps costs (t = 4.96, n = 8,481) |
| 20-day momentum top decile (long) | positive but inside costs (+1.9 bps vs 4 bps, t = 3.9, n = 232,279) |
| 20-day momentum bottom decile (short) | goes the other way: -2.7 bps/session for that side (t = -5.26, n = 232,504) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,249 | -43.1 | -37.8 | 46.4% | 53.3% | -8.32 |
| -5% < gap <= -2% | full | 60,658 | +19.5 | +18.2 | 52.4% | 47.2% | 14.55 |
| -2% < gap <= -1% | full | 150,393 | +9.3 | +13.0 | 52.7% | 46.9% | 15.5 |
| -1% < gap <= -0.3% | full | 426,474 | +2.9 | +7.9 | 52.1% | 47.3% | 10.77 |
| flat (|gap| < 0.3%) | full | 873,324 | -0.2 | +2.0 | 50.5% | 48.5% | -1.1 |
| +0.3% <= gap < +1% | full | 539,494 | +0.1 | +0.0 | 49.5% | 49.5% | 0.49 |
| +1% <= gap < +2% | full | 174,281 | +5.7 | +3.4 | 50.6% | 50.6% | 10.64 |
| +2% <= gap < +5% | full | 64,183 | +2.0 | -5.1 | 49.0% | 49.0% | 1.62 |
| gap >= +5% | full | 13,066 | +22.8 | -1.3 | 49.8% | 49.8% | 5.27 |
| gap <= -5% | last_24m | 2,898 | -20.0 | -29.8 | 47.6% | 52.3% | -1.98 |
| -5% < gap <= -2% | last_24m | 15,341 | +23.2 | +34.2 | 54.7% | 45.0% | 8.34 |
| -2% < gap <= -1% | last_24m | 35,639 | +21.3 | +21.1 | 54.6% | 45.1% | 16.19 |
| -1% < gap <= -0.3% | last_24m | 87,247 | +7.7 | +9.2 | 52.5% | 47.1% | 12.1 |
| flat (|gap| < 0.3%) | last_24m | 149,101 | +0.1 | +0.0 | 50.0% | 48.3% | 0.33 |
| +0.3% <= gap < +1% | last_24m | 99,306 | -3.4 | -5.4 | 48.2% | 48.2% | -5.97 |
| +1% <= gap < +2% | last_24m | 39,943 | -3.5 | -7.8 | 48.1% | 48.1% | -3.06 |
| +2% <= gap < +5% | last_24m | 16,413 | -25.7 | -27.9 | 45.6% | 45.6% | -10.45 |
| gap >= +5% | last_24m | 3,269 | -47.0 | -53.2 | 43.5% | 43.5% | -5.86 |
| gap <= -5% | last_12m | 1,486 | +20.2 | +7.5 | 50.7% | 49.1% | 1.49 |
| -5% < gap <= -2% | last_12m | 8,319 | +15.1 | +25.5 | 53.5% | 46.2% | 4.14 |
| -2% < gap <= -1% | last_12m | 20,093 | +4.4 | +12.1 | 52.4% | 47.2% | 2.67 |
| -1% < gap <= -0.3% | last_12m | 44,481 | +2.3 | +5.0 | 51.2% | 48.4% | 2.51 |
| flat (|gap| < 0.3%) | last_12m | 66,620 | -4.2 | -4.1 | 48.5% | 48.2% | -6.22 |
| +0.3% <= gap < +1% | last_12m | 48,370 | -8.2 | -11.1 | 46.8% | 46.8% | -9.63 |
| +1% <= gap < +2% | last_12m | 24,157 | -5.8 | -13.5 | 46.9% | 46.9% | -3.92 |
| +2% <= gap < +5% | last_12m | 9,759 | +6.0 | -2.7 | 49.3% | 49.3% | 1.97 |
| gap >= +5% | last_12m | 1,896 | -22.2 | -33.7 | 45.5% | 45.5% | -2.16 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,748 | -11.6 | -16.2 | 47.9% | 47.9% | -2.09 |
| yesterday +5% to +10% | full | 38,717 | +1.2 | +0.0 | 49.6% | 49.6% | 0.75 |
| yesterday -5% to -10% | full | 36,779 | +19.3 | +15.3 | 52.0% | 47.6% | 10.25 |
| yesterday -10% or worse | full | 6,230 | +69.3 | +41.4 | 53.8% | 45.9% | 9.01 |
| yesterday +10% or more | last_24m | 1,834 | -53.4 | -59.3 | 42.9% | 42.9% | -5.54 |
| yesterday +5% to +10% | last_24m | 9,437 | +13.4 | +7.2 | 51.1% | 51.1% | 4.11 |
| yesterday -5% to -10% | last_24m | 9,004 | +32.0 | +22.3 | 53.5% | 46.3% | 8.26 |
| yesterday -10% or worse | last_24m | 1,568 | -7.4 | -4.1 | 49.2% | 50.7% | -0.63 |
| yesterday +10% or more | last_12m | 940 | +6.2 | +0.0 | 49.8% | 49.8% | 0.44 |
| yesterday +5% to +10% | last_12m | 5,734 | +22.3 | +18.4 | 52.5% | 52.5% | 5.2 |
| yesterday -5% to -10% | last_12m | 5,130 | -4.8 | -1.7 | 49.6% | 50.2% | -0.99 |
| yesterday -10% or worse | last_12m | 778 | -48.1 | -44.4 | 45.9% | 54.1% | -2.75 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,481 | +33.4 | +10.9 | 50.8% | 4.96 |
| 3-day return -15% to -10% | full | 20,448 | +18.4 | +8.9 | 51.0% | 6.6 |
| 3-day return >= +15% | full | 11,498 | +0.9 | -3.3 | 49.4% | 0.22 |
| 3-day return <= -15% | last_24m | 2,142 | +10.2 | -6.8 | 49.2% | 0.9 |
| 3-day return -15% to -10% | last_24m | 5,223 | +21.6 | -0.5 | 49.8% | 3.66 |
| 3-day return >= +15% | last_24m | 2,688 | +12.6 | +7.2 | 51.2% | 1.66 |
| 3-day return <= -15% | last_12m | 972 | +26.9 | +9.5 | 50.7% | 1.93 |
| 3-day return -15% to -10% | last_12m | 2,832 | -7.8 | -14.7 | 47.5% | -1.15 |
| 3-day return >= +15% | last_12m | 1,592 | +22.0 | +19.8 | 52.7% | 2.19 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 232,279 | +1.9 | +2.4 | 50.4% | 3.9 |
| momentum bottom decile (20d) | full | 232,504 | +2.7 | +1.7 | 50.2% | 5.26 |
| momentum top decile (20d) | last_24m | 45,091 | +3.2 | +2.8 | 50.4% | 2.61 |
| momentum bottom decile (20d) | last_24m | 45,119 | +0.8 | +0.0 | 49.8% | 0.67 |
| momentum top decile (20d) | last_12m | 22,591 | +3.7 | +0.0 | 49.7% | 2.02 |
| momentum bottom decile (20d) | last_12m | 22,619 | -5.3 | -3.8 | 48.9% | -2.92 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,985 | 52.8% | +10.4 |
| 2017 | 197,800 | 51.4% | +2.6 |
| 2018 | 201,593 | 49.3% | -6.5 |
| 2019 | 205,685 | 52.6% | +6.6 |
| 2020 | 210,633 | 49.7% | +0.6 |
| 2021 | 216,790 | 50.2% | +0.7 |
| 2022 | 218,420 | 50.0% | +1.2 |
| 2023 | 219,746 | 51.6% | +6.1 |
| 2024 | 224,463 | 50.3% | -0.8 |
| 2025 | 224,018 | 51.0% | +4.2 |
| 2026 | 217,989 | 49.1% | -2.0 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,756 | +1.8 | +5.5 | 54.0% | 1.14 |
| SPY gap >= +0.5% | full | 436 | +8.6 | +22.3 | 59.9% | 1.71 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 440 | +1.4 | +4.7 | 52.9% | 0.56 |
| SPY after a -1% day | full | 305 | +6.5 | +1.0 | 51.5% | 0.84 |
| SPY all sessions | last_24m | 501 | +0.3 | +5.0 | 52.1% | 0.06 |
| SPY gap >= +0.5% | last_24m | 83 | -9.5 | -5.6 | 47.0% | -0.88 |
| SPY gap <= -0.5% | last_24m | 71 | +17.4 | +0.9 | 52.1% | 0.87 |
| SPY after 3 up days | last_24m | 76 | +2.0 | +1.7 | 51.3% | 0.31 |
| SPY after a -1% day | last_24m | 63 | +28.5 | +6.4 | 57.1% | 1.27 |
| SPY all sessions | last_12m | 251 | -2.5 | +4.5 | 51.8% | -0.53 |
| SPY gap >= +0.5% | last_12m | 45 | -1.1 | -7.2 | 44.4% | -0.09 |
| SPY gap <= -0.5% | last_12m | 35 | -0.4 | -2.6 | 48.6% | -0.03 |
| SPY after 3 up days | last_12m | 31 | +3.5 | +7.7 | 54.8% | 0.39 |
| SPY after a -1% day | last_12m | 31 | -14.5 | -13.6 | 45.2% | -0.8 |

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
| 2026 | 242 | 51.6% | -2.9 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
