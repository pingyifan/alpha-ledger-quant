# Playbook priors, backtested on the full panel

901 tickers, 2016-01-04 to 2026-12-07, 2,356,644 stock-days (2,304,185 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.8 bps, t = 1.43, n = 63,826) |
| long a stock that gapped up 5%+ (continuation) | supported: +21.8 bps/session for that side, clears 4 bps costs (t = 5.02, n = 12,981) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.9 bps/session for that side (t = -14.86, n = 60,390) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.1 bps/session for that side, clears 4 bps costs (t = 8.29, n = 12,213) |
| fade a +5% gap (short) | goes the other way: -21.8 bps/session for that side (t = -5.02, n = 12,981) |
| fade a -5% gap (long) | goes the other way: -43.1 bps/session for that side (t = -8.29, n = 12,213) |
| day-two fade after a +10% day (short) | supported: +11.7 bps/session for that side, clears 4 bps costs (t = 2.11, n = 7,720) |
| day-two bounce after a -10% day (long) | supported: +69.5 bps/session for that side, clears 4 bps costs (t = 9.02, n = 6,206) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.5 bps/session for that side, clears 4 bps costs (t = 4.96, n = 8,447) |
| 20-day momentum top decile (long) | positive but inside costs (+2.0 bps vs 4 bps, t = 4.19, n = 231,267) |
| 20-day momentum bottom decile (short) | goes the other way: -2.8 bps/session for that side (t = -5.39, n = 231,559) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,213 | -43.1 | -37.8 | 46.4% | 53.3% | -8.29 |
| -5% < gap <= -2% | full | 60,390 | +19.9 | +18.6 | 52.5% | 47.1% | 14.86 |
| -2% < gap <= -1% | full | 149,338 | +9.7 | +13.2 | 52.8% | 46.8% | 16.16 |
| -1% < gap <= -0.3% | full | 424,343 | +2.9 | +7.9 | 52.1% | 47.3% | 10.76 |
| flat (|gap| < 0.3%) | full | 870,544 | -0.1 | +2.1 | 50.5% | 48.5% | -0.62 |
| +0.3% <= gap < +1% | full | 537,234 | +0.3 | +0.0 | 49.6% | 49.6% | 1.41 |
| +1% <= gap < +2% | full | 173,316 | +6.0 | +3.6 | 50.6% | 50.6% | 11.04 |
| +2% <= gap < +5% | full | 63,826 | +1.8 | -5.4 | 49.0% | 49.0% | 1.43 |
| gap >= +5% | full | 12,981 | +21.8 | -2.6 | 49.6% | 49.6% | 5.02 |
| gap <= -5% | last_24m | 2,897 | -18.7 | -28.4 | 47.7% | 52.2% | -1.85 |
| -5% < gap <= -2% | last_24m | 15,209 | +24.9 | +35.9 | 55.0% | 44.7% | 8.9 |
| -2% < gap <= -1% | last_24m | 35,084 | +22.7 | +22.0 | 54.8% | 44.9% | 17.08 |
| -1% < gap <= -0.3% | last_24m | 87,213 | +6.5 | +8.1 | 52.2% | 47.4% | 10.28 |
| flat (|gap| < 0.3%) | last_24m | 150,057 | -1.2 | +0.0 | 49.7% | 48.4% | -2.76 |
| +0.3% <= gap < +1% | last_24m | 99,015 | -3.8 | -5.6 | 48.1% | 48.1% | -6.61 |
| +1% <= gap < +2% | last_24m | 39,633 | -3.3 | -7.8 | 48.1% | 48.1% | -2.91 |
| +2% <= gap < +5% | last_24m | 16,274 | -27.6 | -29.4 | 45.3% | 45.3% | -11.14 |
| gap >= +5% | last_24m | 3,218 | -52.6 | -59.1 | 42.8% | 42.8% | -6.5 |
| gap <= -5% | last_12m | 1,486 | +22.3 | +10.2 | 51.1% | 48.8% | 1.66 |
| -5% < gap <= -2% | last_12m | 8,195 | +17.9 | +28.7 | 54.1% | 45.6% | 4.87 |
| -2% < gap <= -1% | last_12m | 19,536 | +7.3 | +14.4 | 52.9% | 46.7% | 4.32 |
| -1% < gap <= -0.3% | last_12m | 44,047 | +2.2 | +5.0 | 51.2% | 48.4% | 2.44 |
| flat (|gap| < 0.3%) | last_12m | 68,046 | -3.4 | -3.6 | 48.6% | 48.2% | -5.08 |
| +0.3% <= gap < +1% | last_12m | 48,944 | -7.0 | -10.7 | 46.8% | 46.8% | -8.4 |
| +1% <= gap < +2% | last_12m | 24,000 | -5.3 | -13.6 | 46.8% | 46.8% | -3.6 |
| +2% <= gap < +5% | last_12m | 9,696 | +1.9 | -8.3 | 48.7% | 48.7% | 0.63 |
| gap >= +5% | last_12m | 1,862 | -30.5 | -39.0 | 44.4% | 44.4% | -2.94 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,720 | -11.7 | -16.2 | 47.9% | 47.9% | -2.11 |
| yesterday +5% to +10% | full | 38,531 | +1.1 | +0.0 | 49.6% | 49.6% | 0.64 |
| yesterday -5% to -10% | full | 36,446 | +19.4 | +15.4 | 52.0% | 47.6% | 10.28 |
| yesterday -10% or worse | full | 6,206 | +69.5 | +41.2 | 53.8% | 45.9% | 9.02 |
| yesterday +10% or more | last_24m | 1,829 | -54.8 | -59.4 | 42.9% | 42.9% | -5.68 |
| yesterday +5% to +10% | last_24m | 9,374 | +12.3 | +6.0 | 50.9% | 50.9% | 3.74 |
| yesterday -5% to -10% | last_24m | 8,803 | +31.4 | +21.9 | 53.4% | 46.4% | 7.96 |
| yesterday -10% or worse | last_24m | 1,566 | -8.4 | -5.1 | 49.0% | 50.9% | -0.71 |
| yesterday +10% or more | last_12m | 931 | +3.3 | -1.9 | 49.5% | 49.5% | 0.23 |
| yesterday +5% to +10% | last_12m | 5,703 | +21.9 | +18.9 | 52.6% | 52.6% | 5.1 |
| yesterday -5% to -10% | last_12m | 4,964 | -6.2 | -4.3 | 49.3% | 50.5% | -1.25 |
| yesterday -10% or worse | last_12m | 785 | -50.4 | -48.7 | 45.4% | 54.6% | -2.93 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,447 | +33.5 | +11.1 | 50.8% | 4.96 |
| 3-day return -15% to -10% | full | 20,285 | +17.7 | +8.5 | 51.0% | 6.3 |
| 3-day return >= +15% | full | 11,462 | +0.9 | -3.3 | 49.4% | 0.24 |
| 3-day return <= -15% | last_24m | 2,131 | +9.9 | -7.3 | 49.0% | 0.88 |
| 3-day return -15% to -10% | last_24m | 5,128 | +18.8 | -2.8 | 49.5% | 3.14 |
| 3-day return >= +15% | last_24m | 2,688 | +11.6 | +6.6 | 51.1% | 1.53 |
| 3-day return <= -15% | last_12m | 968 | +24.9 | +9.5 | 50.7% | 1.77 |
| 3-day return -15% to -10% | last_12m | 2,738 | -15.4 | -17.8 | 46.8% | -2.22 |
| 3-day return >= +15% | last_12m | 1,588 | +22.0 | +19.8 | 52.7% | 2.18 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 231,267 | +2.0 | +2.6 | 50.4% | 4.19 |
| momentum bottom decile (20d) | full | 231,559 | +2.8 | +1.7 | 50.2% | 5.39 |
| momentum top decile (20d) | last_24m | 45,000 | +2.2 | +2.3 | 50.4% | 1.78 |
| momentum bottom decile (20d) | last_24m | 45,091 | -0.2 | -0.6 | 49.6% | -0.12 |
| momentum top decile (20d) | last_12m | 22,590 | +4.0 | +0.0 | 49.8% | 2.21 |
| momentum bottom decile (20d) | last_12m | 22,681 | -5.6 | -4.2 | 48.9% | -3.06 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,753 | 52.8% | +10.4 |
| 2017 | 197,549 | 51.4% | +2.6 |
| 2018 | 201,342 | 49.3% | -6.4 |
| 2019 | 205,433 | 52.6% | +6.6 |
| 2020 | 210,380 | 49.7% | +0.5 |
| 2021 | 216,538 | 50.2% | +0.7 |
| 2022 | 218,169 | 50.0% | +1.2 |
| 2023 | 219,496 | 51.6% | +6.1 |
| 2024 | 224,211 | 50.3% | -0.8 |
| 2025 | 223,768 | 51.0% | +4.2 |
| 2026 | 210,546 | 49.3% | -0.8 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,748 | +1.9 | +5.4 | 53.9% | 1.18 |
| SPY gap >= +0.5% | full | 434 | +8.5 | +22.3 | 59.9% | 1.71 |
| SPY gap <= -0.5% | full | 353 | +6.3 | +8.0 | 53.8% | 0.93 |
| SPY after 3 up days | full | 440 | +1.4 | +4.7 | 52.9% | 0.56 |
| SPY after a -1% day | full | 302 | +6.9 | +0.9 | 51.3% | 0.88 |
| SPY all sessions | last_24m | 500 | +0.4 | +3.2 | 51.8% | 0.09 |
| SPY gap >= +0.5% | last_24m | 81 | -10.0 | -5.6 | 46.9% | -0.95 |
| SPY gap <= -0.5% | last_24m | 70 | +20.5 | +3.3 | 52.9% | 1.02 |
| SPY after 3 up days | last_24m | 76 | +2.0 | +1.7 | 51.3% | 0.31 |
| SPY after a -1% day | last_24m | 60 | +31.3 | +6.0 | 56.7% | 1.35 |
| SPY all sessions | last_12m | 251 | -2.7 | +0.9 | 50.6% | -0.59 |
| SPY gap >= +0.5% | last_12m | 44 | -3.3 | -8.5 | 43.2% | -0.28 |
| SPY gap <= -0.5% | last_12m | 34 | +5.5 | -1.0 | 50.0% | 0.39 |
| SPY after 3 up days | last_12m | 32 | +2.1 | +7.6 | 53.1% | 0.23 |
| SPY after a -1% day | last_12m | 29 | -15.2 | -15.9 | 41.4% | -0.83 |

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
| 2026 | 234 | 51.3% | -2.3 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
