# Playbook priors, backtested on the full panel

900 tickers, 2016-01-04 to 2026-12-02, 2,352,351 stock-days (2,301,105 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +2.0 bps, t = 1.57, n = 63,540) |
| long a stock that gapped up 5%+ (continuation) | supported: +21.7 bps/session for that side, clears 4 bps costs (t = 4.98, n = 12,934) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -20.0 bps/session for that side (t = -14.84, n = 59,946) |
| short a stock that gapped down 5%+ (continuation) | supported: +42.9 bps/session for that side, clears 4 bps costs (t = 8.22, n = 12,116) |
| fade a +5% gap (short) | goes the other way: -21.7 bps/session for that side (t = -4.98, n = 12,934) |
| fade a -5% gap (long) | goes the other way: -42.9 bps/session for that side (t = -8.22, n = 12,116) |
| day-two fade after a +10% day (short) | supported: +12.1 bps/session for that side, clears 4 bps costs (t = 2.18, n = 7,675) |
| day-two bounce after a -10% day (long) | supported: +70.5 bps/session for that side, clears 4 bps costs (t = 9.12, n = 6,181) |
| oversold bounce after a -15% three-day drop (long) | supported: +34.0 bps/session for that side, clears 4 bps costs (t = 5.03, n = 8,419) |
| 20-day momentum top decile (long) | positive but inside costs (+2.1 bps vs 4 bps, t = 4.34, n = 230,981) |
| 20-day momentum bottom decile (short) | goes the other way: -2.8 bps/session for that side (t = -5.4, n = 231,185) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,116 | -42.9 | -36.7 | 46.4% | 53.3% | -8.22 |
| -5% < gap <= -2% | full | 59,946 | +20.0 | +18.8 | 52.5% | 47.1% | 14.84 |
| -2% < gap <= -1% | full | 148,671 | +9.8 | +13.3 | 52.8% | 46.8% | 16.2 |
| -1% < gap <= -0.3% | full | 423,816 | +2.8 | +7.9 | 52.1% | 47.3% | 10.64 |
| flat (|gap| < 0.3%) | full | 870,853 | -0.1 | +2.1 | 50.5% | 48.5% | -0.33 |
| +0.3% <= gap < +1% | full | 536,709 | +0.4 | +0.0 | 49.6% | 49.6% | 1.56 |
| +1% <= gap < +2% | full | 172,520 | +6.2 | +4.0 | 50.7% | 50.7% | 11.42 |
| +2% <= gap < +5% | full | 63,540 | +2.0 | -5.1 | 49.0% | 49.0% | 1.57 |
| gap >= +5% | full | 12,934 | +21.7 | -2.4 | 49.6% | 49.6% | 4.98 |
| gap <= -5% | last_24m | 2,837 | -17.9 | -25.7 | 48.1% | 51.8% | -1.73 |
| -5% < gap <= -2% | last_24m | 14,931 | +25.0 | +36.4 | 55.1% | 44.6% | 8.82 |
| -2% < gap <= -1% | last_24m | 34,742 | +23.0 | +22.2 | 54.8% | 44.9% | 17.22 |
| -1% < gap <= -0.3% | last_24m | 87,326 | +6.1 | +7.7 | 52.1% | 47.5% | 9.72 |
| flat (|gap| < 0.3%) | last_24m | 151,389 | -1.4 | +0.0 | 49.5% | 48.3% | -3.32 |
| +0.3% <= gap < +1% | last_24m | 99,297 | -3.9 | -5.8 | 48.1% | 48.1% | -6.74 |
| +1% <= gap < +2% | last_24m | 39,327 | -3.1 | -7.3 | 48.3% | 48.3% | -2.7 |
| +2% <= gap < +5% | last_24m | 16,212 | -27.6 | -29.2 | 45.4% | 45.4% | -11.15 |
| gap >= +5% | last_24m | 3,210 | -52.6 | -58.0 | 42.9% | 42.9% | -6.48 |
| gap <= -5% | last_12m | 1,428 | +27.4 | +16.9 | 52.0% | 47.8% | 1.96 |
| -5% < gap <= -2% | last_12m | 7,917 | +17.8 | +29.3 | 54.1% | 45.5% | 4.71 |
| -2% < gap <= -1% | last_12m | 19,158 | +7.7 | +14.6 | 53.0% | 46.6% | 4.51 |
| -1% < gap <= -0.3% | last_12m | 44,005 | +2.6 | +5.1 | 51.2% | 48.4% | 2.84 |
| flat (|gap| < 0.3%) | last_12m | 69,283 | -2.5 | -2.7 | 48.9% | 48.2% | -3.79 |
| +0.3% <= gap < +1% | last_12m | 48,798 | -5.6 | -9.7 | 47.1% | 47.1% | -6.75 |
| +1% <= gap < +2% | last_12m | 23,572 | -4.2 | -12.2 | 47.2% | 47.2% | -2.82 |
| +2% <= gap < +5% | last_12m | 9,596 | +2.3 | -7.4 | 48.8% | 48.8% | 0.75 |
| gap >= +5% | last_12m | 1,848 | -30.2 | -38.3 | 44.5% | 44.5% | -2.9 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,675 | -12.1 | -16.2 | 47.9% | 47.9% | -2.18 |
| yesterday +5% to +10% | full | 38,321 | +1.1 | +0.0 | 49.6% | 49.6% | 0.65 |
| yesterday -5% to -10% | full | 36,207 | +19.8 | +15.8 | 52.1% | 47.5% | 10.42 |
| yesterday -10% or worse | full | 6,181 | +70.5 | +42.3 | 53.9% | 45.8% | 9.12 |
| yesterday +10% or more | last_24m | 1,823 | -57.8 | -60.2 | 42.7% | 42.7% | -5.97 |
| yesterday +5% to +10% | last_24m | 9,315 | +12.7 | +6.1 | 50.9% | 50.9% | 3.86 |
| yesterday -5% to -10% | last_24m | 8,738 | +31.5 | +22.5 | 53.4% | 46.4% | 7.94 |
| yesterday -10% or worse | last_24m | 1,562 | -7.9 | -5.1 | 48.9% | 50.9% | -0.67 |
| yesterday +10% or more | last_12m | 925 | +3.7 | +0.0 | 50.0% | 50.0% | 0.26 |
| yesterday +5% to +10% | last_12m | 5,680 | +23.7 | +21.6 | 52.9% | 52.9% | 5.5 |
| yesterday -5% to -10% | last_12m | 4,875 | -6.1 | -3.8 | 49.3% | 50.4% | -1.2 |
| yesterday -10% or worse | last_12m | 782 | -47.6 | -45.7 | 45.6% | 54.4% | -2.75 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,419 | +34.0 | +11.5 | 50.9% | 5.03 |
| 3-day return -15% to -10% | full | 20,177 | +18.0 | +9.0 | 51.0% | 6.4 |
| 3-day return >= +15% | full | 11,379 | +1.5 | -2.6 | 49.5% | 0.38 |
| 3-day return <= -15% | last_24m | 2,132 | +10.4 | -7.1 | 49.0% | 0.92 |
| 3-day return -15% to -10% | last_24m | 5,111 | +18.8 | -2.8 | 49.5% | 3.13 |
| 3-day return >= +15% | last_24m | 2,665 | +13.2 | +8.3 | 51.4% | 1.72 |
| 3-day return <= -15% | last_12m | 966 | +25.4 | +9.5 | 50.7% | 1.81 |
| 3-day return -15% to -10% | last_12m | 2,716 | -15.8 | -19.2 | 46.7% | -2.26 |
| 3-day return >= +15% | last_12m | 1,571 | +26.8 | +25.2 | 53.5% | 2.64 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 230,981 | +2.1 | +2.6 | 50.4% | 4.34 |
| momentum bottom decile (20d) | full | 231,185 | +2.8 | +1.8 | 50.2% | 5.4 |
| momentum top decile (20d) | last_24m | 45,090 | +2.4 | +2.5 | 50.4% | 1.95 |
| momentum bottom decile (20d) | last_24m | 45,090 | -0.5 | -1.1 | 49.5% | -0.37 |
| momentum top decile (20d) | last_12m | 22,590 | +4.7 | +0.0 | 50.0% | 2.62 |
| momentum bottom decile (20d) | last_12m | 22,590 | -4.2 | -2.6 | 49.2% | -2.3 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,753 | 52.8% | +10.4 |
| 2017 | 197,552 | 51.4% | +2.6 |
| 2018 | 201,342 | 49.4% | -6.4 |
| 2019 | 205,494 | 52.7% | +6.7 |
| 2020 | 210,532 | 49.7% | +0.6 |
| 2021 | 216,538 | 50.2% | +0.7 |
| 2022 | 218,167 | 50.0% | +1.2 |
| 2023 | 219,251 | 51.5% | +6.0 |
| 2024 | 224,063 | 50.3% | -0.8 |
| 2025 | 223,768 | 51.0% | +4.2 |
| 2026 | 207,645 | 49.5% | -0.4 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,745 | +1.9 | +5.4 | 53.9% | 1.19 |
| SPY gap >= +0.5% | full | 434 | +8.5 | +22.3 | 59.9% | 1.71 |
| SPY gap <= -0.5% | full | 351 | +6.4 | +8.0 | 53.8% | 0.93 |
| SPY after 3 up days | full | 440 | +1.5 | +4.7 | 52.9% | 0.58 |
| SPY after a -1% day | full | 301 | +7.1 | +1.0 | 51.5% | 0.9 |
| SPY all sessions | last_24m | 501 | +0.6 | +4.5 | 52.1% | 0.14 |
| SPY gap >= +0.5% | last_24m | 81 | -10.0 | -5.6 | 46.9% | -0.95 |
| SPY gap <= -0.5% | last_24m | 68 | +21.1 | +3.3 | 52.9% | 1.03 |
| SPY after 3 up days | last_24m | 78 | +2.4 | +1.7 | 51.3% | 0.38 |
| SPY after a -1% day | last_24m | 59 | +32.7 | +6.4 | 57.6% | 1.39 |
| SPY all sessions | last_12m | 251 | -2.2 | +0.9 | 51.0% | -0.49 |
| SPY gap >= +0.5% | last_12m | 44 | -3.3 | -8.5 | 43.2% | -0.28 |
| SPY gap <= -0.5% | last_12m | 32 | +5.8 | -1.0 | 50.0% | 0.4 |
| SPY after 3 up days | last_12m | 33 | +2.7 | +7.4 | 54.5% | 0.32 |
| SPY after a -1% day | last_12m | 28 | -13.9 | -14.8 | 42.9% | -0.73 |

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
| 2026 | 231 | 51.5% | -2.0 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
