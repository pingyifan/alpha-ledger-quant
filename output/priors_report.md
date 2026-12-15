# Playbook priors, backtested on the full panel

901 tickers, 2016-01-04 to 2026-12-15, 2,362,050 stock-days (2,309,658 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.6 bps, t = 1.31, n = 63,832) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.4 bps/session for that side, clears 4 bps costs (t = 5.16, n = 12,968) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.5 bps/session for that side (t = -14.53, n = 60,466) |
| short a stock that gapped down 5%+ (continuation) | supported: +42.9 bps/session for that side, clears 4 bps costs (t = 8.27, n = 12,209) |
| fade a +5% gap (short) | goes the other way: -22.4 bps/session for that side (t = -5.16, n = 12,968) |
| fade a -5% gap (long) | goes the other way: -42.9 bps/session for that side (t = -8.27, n = 12,209) |
| day-two fade after a +10% day (short) | supported: +12.1 bps/session for that side, clears 4 bps costs (t = 2.17, n = 7,713) |
| day-two bounce after a -10% day (long) | supported: +69.4 bps/session for that side, clears 4 bps costs (t = 9.01, n = 6,210) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.3 bps/session for that side, clears 4 bps costs (t = 4.94, n = 8,454) |
| 20-day momentum top decile (long) | positive but inside costs (+1.9 bps vs 4 bps, t = 3.93, n = 231,812) |
| 20-day momentum bottom decile (short) | goes the other way: -2.7 bps/session for that side (t = -5.23, n = 232,103) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,209 | -42.9 | -37.4 | 46.4% | 53.3% | -8.27 |
| -5% < gap <= -2% | full | 60,466 | +19.5 | +18.3 | 52.5% | 47.1% | 14.53 |
| -2% < gap <= -1% | full | 149,851 | +9.2 | +12.8 | 52.6% | 46.9% | 15.24 |
| -1% < gap <= -0.3% | full | 425,534 | +2.8 | +7.8 | 52.1% | 47.3% | 10.49 |
| flat (|gap| < 0.3%) | full | 872,381 | -0.2 | +2.0 | 50.4% | 48.5% | -1.13 |
| +0.3% <= gap < +1% | full | 538,639 | +0.1 | +0.0 | 49.5% | 49.5% | 0.54 |
| +1% <= gap < +2% | full | 173,778 | +5.7 | +3.4 | 50.6% | 50.6% | 10.56 |
| +2% <= gap < +5% | full | 63,832 | +1.6 | -5.6 | 49.0% | 49.0% | 1.31 |
| gap >= +5% | full | 12,968 | +22.4 | -2.4 | 49.7% | 49.7% | 5.16 |
| gap <= -5% | last_24m | 2,879 | -19.7 | -29.1 | 47.7% | 52.2% | -1.95 |
| -5% < gap <= -2% | last_24m | 15,273 | +23.1 | +34.1 | 54.8% | 45.0% | 8.29 |
| -2% < gap <= -1% | last_24m | 35,478 | +20.3 | +19.9 | 54.3% | 45.4% | 15.35 |
| -1% < gap <= -0.3% | last_24m | 87,568 | +6.5 | +8.1 | 52.2% | 47.4% | 10.23 |
| flat (|gap| < 0.3%) | last_24m | 149,797 | -1.0 | +0.0 | 49.7% | 48.3% | -2.21 |
| +0.3% <= gap < +1% | last_24m | 99,338 | -4.2 | -5.9 | 48.1% | 48.1% | -7.4 |
| +1% <= gap < +2% | last_24m | 39,800 | -4.3 | -8.3 | 48.0% | 48.0% | -3.77 |
| +2% <= gap < +5% | last_24m | 16,218 | -27.7 | -29.8 | 45.3% | 45.3% | -11.17 |
| gap >= +5% | last_24m | 3,184 | -49.9 | -58.6 | 42.9% | 42.9% | -6.12 |
| gap <= -5% | last_12m | 1,470 | +20.3 | +7.5 | 50.7% | 49.1% | 1.5 |
| -5% < gap <= -2% | last_12m | 8,268 | +14.5 | +25.0 | 53.5% | 46.2% | 3.96 |
| -2% < gap <= -1% | last_12m | 19,877 | +2.9 | +10.7 | 52.1% | 47.6% | 1.74 |
| -1% < gap <= -0.3% | last_12m | 44,396 | +1.1 | +3.9 | 50.9% | 48.8% | 1.25 |
| flat (|gap| < 0.3%) | last_12m | 67,421 | -4.8 | -4.8 | 48.2% | 48.2% | -7.17 |
| +0.3% <= gap < +1% | last_12m | 48,682 | -8.7 | -12.2 | 46.5% | 46.5% | -10.39 |
| +1% <= gap < +2% | last_12m | 24,207 | -6.6 | -14.4 | 46.7% | 46.7% | -4.49 |
| +2% <= gap < +5% | last_12m | 9,668 | +2.2 | -7.9 | 48.7% | 48.7% | 0.74 |
| gap >= +5% | last_12m | 1,835 | -28.0 | -38.1 | 44.5% | 44.5% | -2.67 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,713 | -12.1 | -16.4 | 47.9% | 47.9% | -2.17 |
| yesterday +5% to +10% | full | 38,556 | +1.0 | -0.5 | 49.6% | 49.6% | 0.59 |
| yesterday -5% to -10% | full | 36,631 | +19.3 | +15.3 | 52.0% | 47.6% | 10.27 |
| yesterday -10% or worse | full | 6,210 | +69.4 | +41.4 | 53.8% | 45.9% | 9.01 |
| yesterday +10% or more | last_24m | 1,818 | -55.4 | -59.4 | 42.7% | 42.7% | -5.74 |
| yesterday +5% to +10% | last_24m | 9,362 | +12.0 | +5.8 | 50.9% | 50.9% | 3.67 |
| yesterday -5% to -10% | last_24m | 8,964 | +31.7 | +21.6 | 53.5% | 46.4% | 8.18 |
| yesterday -10% or worse | last_24m | 1,559 | -6.4 | -3.5 | 49.3% | 50.5% | -0.54 |
| yesterday +10% or more | last_12m | 924 | +1.4 | -4.9 | 49.2% | 49.2% | 0.09 |
| yesterday +5% to +10% | last_12m | 5,661 | +20.2 | +15.9 | 52.2% | 52.2% | 4.69 |
| yesterday -5% to -10% | last_12m | 5,129 | -5.0 | -1.7 | 49.6% | 50.2% | -1.03 |
| yesterday -10% or worse | last_12m | 776 | -45.8 | -41.2 | 46.1% | 53.9% | -2.62 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,454 | +33.3 | +11.0 | 50.8% | 4.94 |
| 3-day return -15% to -10% | full | 20,357 | +18.6 | +9.0 | 51.0% | 6.63 |
| 3-day return >= +15% | full | 11,446 | +0.8 | -3.3 | 49.4% | 0.21 |
| 3-day return <= -15% | last_24m | 2,130 | +10.5 | -6.8 | 49.2% | 0.93 |
| 3-day return -15% to -10% | last_24m | 5,192 | +21.7 | +0.0 | 49.8% | 3.66 |
| 3-day return >= +15% | last_24m | 2,671 | +11.7 | +6.7 | 51.2% | 1.54 |
| 3-day return <= -15% | last_12m | 969 | +24.6 | +10.4 | 50.8% | 1.75 |
| 3-day return -15% to -10% | last_12m | 2,819 | -9.9 | -15.6 | 47.3% | -1.44 |
| 3-day return >= +15% | last_12m | 1,574 | +20.7 | +18.4 | 52.6% | 2.04 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 231,812 | +1.9 | +2.4 | 50.4% | 3.93 |
| momentum bottom decile (20d) | full | 232,103 | +2.7 | +1.6 | 50.2% | 5.23 |
| momentum top decile (20d) | last_24m | 45,090 | +2.1 | +2.2 | 50.3% | 1.75 |
| momentum bottom decile (20d) | last_24m | 45,181 | -0.2 | -1.0 | 49.6% | -0.2 |
| momentum top decile (20d) | last_12m | 22,590 | +2.3 | -2.0 | 49.4% | 1.29 |
| momentum bottom decile (20d) | last_12m | 22,681 | -6.4 | -5.8 | 48.6% | -3.5 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,812 | 52.8% | +10.4 |
| 2017 | 197,549 | 51.4% | +2.6 |
| 2018 | 201,342 | 49.3% | -6.4 |
| 2019 | 205,447 | 52.7% | +6.6 |
| 2020 | 210,380 | 49.7% | +0.6 |
| 2021 | 216,538 | 50.2% | +0.7 |
| 2022 | 218,169 | 50.0% | +1.2 |
| 2023 | 219,496 | 51.6% | +6.1 |
| 2024 | 224,211 | 50.3% | -0.8 |
| 2025 | 223,768 | 51.0% | +4.2 |
| 2026 | 215,946 | 48.9% | -2.4 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,754 | +1.8 | +5.4 | 53.9% | 1.1 |
| SPY gap >= +0.5% | full | 435 | +8.3 | +22.3 | 59.8% | 1.67 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 440 | +1.4 | +4.7 | 52.9% | 0.56 |
| SPY after a -1% day | full | 304 | +6.6 | +0.9 | 51.3% | 0.85 |
| SPY all sessions | last_24m | 501 | -0.1 | +4.5 | 52.1% | -0.01 |
| SPY gap >= +0.5% | last_24m | 82 | -11.1 | -6.4 | 46.3% | -1.06 |
| SPY gap <= -0.5% | last_24m | 71 | +17.4 | +0.9 | 52.1% | 0.87 |
| SPY after 3 up days | last_24m | 76 | +2.0 | +1.7 | 51.3% | 0.31 |
| SPY after a -1% day | last_24m | 62 | +29.3 | +6.0 | 56.5% | 1.3 |
| SPY all sessions | last_12m | 251 | -3.8 | +0.9 | 51.0% | -0.81 |
| SPY gap >= +0.5% | last_12m | 44 | -3.9 | -8.5 | 43.2% | -0.33 |
| SPY gap <= -0.5% | last_12m | 35 | -0.4 | -2.6 | 48.6% | -0.03 |
| SPY after 3 up days | last_12m | 31 | +3.5 | +7.7 | 54.8% | 0.39 |
| SPY after a -1% day | last_12m | 30 | -14.4 | -14.8 | 43.3% | -0.8 |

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
| 2026 | 240 | 51.2% | -3.7 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
