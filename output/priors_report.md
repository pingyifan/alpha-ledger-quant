# Playbook priors, backtested on the full panel

898 tickers, 2016-01-04 to 2026-12-04, 2,348,659 stock-days (2,297,450 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.9 bps, t = 1.51, n = 63,504) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.0 bps/session for that side, clears 4 bps costs (t = 5.06, n = 12,925) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -20.0 bps/session for that side (t = -14.89, n = 60,016) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.2 bps/session for that side, clears 4 bps costs (t = 8.3, n = 12,145) |
| fade a +5% gap (short) | goes the other way: -22.0 bps/session for that side (t = -5.06, n = 12,925) |
| fade a -5% gap (long) | goes the other way: -43.2 bps/session for that side (t = -8.3, n = 12,145) |
| day-two fade after a +10% day (short) | supported: +11.7 bps/session for that side, clears 4 bps costs (t = 2.11, n = 7,677) |
| day-two bounce after a -10% day (long) | supported: +70.0 bps/session for that side, clears 4 bps costs (t = 9.06, n = 6,176) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.8 bps/session for that side, clears 4 bps costs (t = 5.0, n = 8,409) |
| 20-day momentum top decile (long) | positive but inside costs (+2.1 bps vs 4 bps, t = 4.34, n = 230,560) |
| 20-day momentum bottom decile (short) | goes the other way: -2.8 bps/session for that side (t = -5.54, n = 230,886) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,145 | -43.2 | -38.0 | 46.4% | 53.4% | -8.3 |
| -5% < gap <= -2% | full | 60,016 | +20.0 | +18.9 | 52.5% | 47.0% | 14.89 |
| -2% < gap <= -1% | full | 148,641 | +9.9 | +13.4 | 52.8% | 46.7% | 16.42 |
| -1% < gap <= -0.3% | full | 423,193 | +2.9 | +7.9 | 52.1% | 47.3% | 10.89 |
| flat (|gap| < 0.3%) | full | 868,823 | -0.1 | +2.1 | 50.5% | 48.5% | -0.33 |
| +0.3% <= gap < +1% | full | 535,735 | +0.4 | +0.0 | 49.6% | 49.6% | 1.54 |
| +1% <= gap < +2% | full | 172,468 | +6.1 | +3.8 | 50.7% | 50.7% | 11.31 |
| +2% <= gap < +5% | full | 63,504 | +1.9 | -5.3 | 49.0% | 49.0% | 1.51 |
| gap >= +5% | full | 12,925 | +22.0 | -2.2 | 49.7% | 49.7% | 5.06 |
| gap <= -5% | last_24m | 2,874 | -19.6 | -29.3 | 47.7% | 52.2% | -1.93 |
| -5% < gap <= -2% | last_24m | 15,064 | +25.2 | +37.0 | 55.1% | 44.6% | 8.96 |
| -2% < gap <= -1% | last_24m | 34,901 | +23.1 | +22.4 | 54.8% | 44.8% | 17.4 |
| -1% < gap <= -0.3% | last_24m | 87,159 | +6.4 | +7.9 | 52.1% | 47.4% | 10.11 |
| flat (|gap| < 0.3%) | last_24m | 150,335 | -1.3 | +0.0 | 49.6% | 48.3% | -2.95 |
| +0.3% <= gap < +1% | last_24m | 99,062 | -3.8 | -5.7 | 48.1% | 48.1% | -6.62 |
| +1% <= gap < +2% | last_24m | 39,470 | -3.2 | -7.7 | 48.1% | 48.1% | -2.79 |
| +2% <= gap < +5% | last_24m | 16,213 | -27.4 | -29.3 | 45.4% | 45.4% | -11.08 |
| gap >= +5% | last_24m | 3,207 | -51.5 | -58.3 | 42.9% | 42.9% | -6.33 |
| gap <= -5% | last_12m | 1,464 | +23.1 | +11.3 | 51.1% | 48.8% | 1.69 |
| -5% < gap <= -2% | last_12m | 8,070 | +18.3 | +29.9 | 54.2% | 45.4% | 4.92 |
| -2% < gap <= -1% | last_12m | 19,378 | +8.0 | +15.3 | 53.1% | 46.5% | 4.74 |
| -1% < gap <= -0.3% | last_12m | 43,997 | +2.6 | +5.3 | 51.3% | 48.3% | 2.87 |
| flat (|gap| < 0.3%) | last_12m | 68,261 | -2.9 | -3.2 | 48.8% | 48.2% | -4.42 |
| +0.3% <= gap < +1% | last_12m | 48,654 | -6.3 | -10.2 | 47.0% | 47.0% | -7.59 |
| +1% <= gap < +2% | last_12m | 23,801 | -4.6 | -12.8 | 47.0% | 47.0% | -3.07 |
| +2% <= gap < +5% | last_12m | 9,634 | +2.4 | -7.8 | 48.7% | 48.7% | 0.78 |
| gap >= +5% | last_12m | 1,850 | -29.3 | -38.0 | 44.6% | 44.6% | -2.82 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,677 | -11.7 | -16.2 | 47.9% | 47.9% | -2.11 |
| yesterday +5% to +10% | full | 38,276 | +1.1 | -0.1 | 49.6% | 49.6% | 0.64 |
| yesterday -5% to -10% | full | 36,149 | +19.8 | +15.7 | 52.1% | 47.5% | 10.42 |
| yesterday -10% or worse | full | 6,176 | +70.0 | +42.1 | 53.9% | 45.8% | 9.06 |
| yesterday +10% or more | last_24m | 1,827 | -55.0 | -59.4 | 42.8% | 42.8% | -5.7 |
| yesterday +5% to +10% | last_24m | 9,318 | +12.2 | +5.7 | 50.9% | 50.9% | 3.7 |
| yesterday -5% to -10% | last_24m | 8,722 | +31.6 | +22.3 | 53.4% | 46.4% | 7.96 |
| yesterday -10% or worse | last_24m | 1,562 | -8.5 | -5.1 | 48.9% | 50.9% | -0.72 |
| yesterday +10% or more | last_12m | 931 | +5.2 | +0.0 | 49.8% | 49.8% | 0.36 |
| yesterday +5% to +10% | last_12m | 5,668 | +22.3 | +19.2 | 52.6% | 52.6% | 5.19 |
| yesterday -5% to -10% | last_12m | 4,882 | -5.9 | -3.8 | 49.3% | 50.4% | -1.17 |
| yesterday -10% or worse | last_12m | 779 | -49.4 | -46.6 | 45.6% | 54.4% | -2.85 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,409 | +33.8 | +11.5 | 50.9% | 5.0 |
| 3-day return -15% to -10% | full | 20,149 | +17.9 | +8.9 | 51.0% | 6.33 |
| 3-day return >= +15% | full | 11,379 | +1.3 | -3.3 | 49.4% | 0.32 |
| 3-day return <= -15% | last_24m | 2,130 | +10.2 | -7.3 | 49.0% | 0.91 |
| 3-day return -15% to -10% | last_24m | 5,108 | +18.5 | -3.2 | 49.4% | 3.09 |
| 3-day return >= +15% | last_24m | 2,670 | +12.6 | +6.7 | 51.2% | 1.66 |
| 3-day return <= -15% | last_12m | 965 | +24.8 | +8.6 | 50.7% | 1.77 |
| 3-day return -15% to -10% | last_12m | 2,720 | -16.5 | -19.8 | 46.6% | -2.36 |
| 3-day return >= +15% | last_12m | 1,578 | +24.2 | +21.0 | 53.0% | 2.39 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 230,560 | +2.1 | +2.6 | 50.4% | 4.34 |
| momentum bottom decile (20d) | full | 230,886 | +2.8 | +1.8 | 50.2% | 5.54 |
| momentum top decile (20d) | last_24m | 45,014 | +2.2 | +2.2 | 50.3% | 1.83 |
| momentum bottom decile (20d) | last_24m | 45,085 | -0.2 | -0.6 | 49.6% | -0.13 |
| momentum top decile (20d) | last_12m | 22,590 | +4.4 | +0.0 | 49.9% | 2.46 |
| momentum bottom decile (20d) | last_12m | 22,590 | -4.9 | -3.2 | 49.0% | -2.71 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,289 | 52.8% | +10.4 |
| 2017 | 197,047 | 51.4% | +2.6 |
| 2018 | 200,840 | 49.3% | -6.4 |
| 2019 | 204,990 | 52.6% | +6.7 |
| 2020 | 210,026 | 49.7% | +0.6 |
| 2021 | 216,034 | 50.2% | +0.7 |
| 2022 | 217,665 | 50.0% | +1.2 |
| 2023 | 218,751 | 51.6% | +6.1 |
| 2024 | 223,559 | 50.3% | -0.8 |
| 2025 | 223,268 | 51.0% | +4.2 |
| 2026 | 208,981 | 49.5% | -0.3 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,747 | +1.9 | +5.4 | 53.9% | 1.19 |
| SPY gap >= +0.5% | full | 434 | +8.5 | +22.3 | 59.9% | 1.71 |
| SPY gap <= -0.5% | full | 353 | +6.3 | +8.0 | 53.8% | 0.93 |
| SPY after 3 up days | full | 440 | +1.4 | +4.7 | 52.9% | 0.56 |
| SPY after a -1% day | full | 301 | +7.1 | +1.0 | 51.5% | 0.9 |
| SPY all sessions | last_24m | 501 | +0.4 | +3.2 | 51.9% | 0.11 |
| SPY gap >= +0.5% | last_24m | 81 | -10.0 | -5.6 | 46.9% | -0.95 |
| SPY gap <= -0.5% | last_24m | 70 | +20.5 | +3.3 | 52.9% | 1.02 |
| SPY after 3 up days | last_24m | 77 | +1.7 | +0.1 | 50.6% | 0.27 |
| SPY after a -1% day | last_24m | 59 | +32.7 | +6.4 | 57.6% | 1.39 |
| SPY all sessions | last_12m | 251 | -2.5 | +0.9 | 51.0% | -0.54 |
| SPY gap >= +0.5% | last_12m | 44 | -3.3 | -8.5 | 43.2% | -0.28 |
| SPY gap <= -0.5% | last_12m | 34 | +5.5 | -1.0 | 50.0% | 0.39 |
| SPY after 3 up days | last_12m | 33 | +2.1 | +7.4 | 54.5% | 0.24 |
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
| 2026 | 233 | 51.5% | -2.1 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
