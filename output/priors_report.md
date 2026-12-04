# Playbook priors, backtested on the full panel

898 tickers, 2016-01-04 to 2026-12-03, 2,347,752 stock-days (2,296,543 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.9 bps, t = 1.5, n = 63,460) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.1 bps/session for that side, clears 4 bps costs (t = 5.06, n = 12,920) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -20.2 bps/session for that side (t = -14.97, n = 59,964) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.0 bps/session for that side, clears 4 bps costs (t = 8.22, n = 12,106) |
| fade a +5% gap (short) | goes the other way: -22.1 bps/session for that side (t = -5.06, n = 12,920) |
| fade a -5% gap (long) | goes the other way: -43.0 bps/session for that side (t = -8.22, n = 12,106) |
| day-two fade after a +10% day (short) | supported: +11.9 bps/session for that side, clears 4 bps costs (t = 2.14, n = 7,660) |
| day-two bounce after a -10% day (long) | supported: +70.1 bps/session for that side, clears 4 bps costs (t = 9.06, n = 6,170) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.9 bps/session for that side, clears 4 bps costs (t = 5.01, n = 8,406) |
| 20-day momentum top decile (long) | positive but inside costs (+2.1 bps vs 4 bps, t = 4.39, n = 230,470) |
| 20-day momentum bottom decile (short) | goes the other way: -2.8 bps/session for that side (t = -5.56, n = 230,796) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,106 | -43.0 | -36.8 | 46.4% | 53.3% | -8.22 |
| -5% < gap <= -2% | full | 59,964 | +20.2 | +19.0 | 52.6% | 47.0% | 14.97 |
| -2% < gap <= -1% | full | 148,595 | +9.9 | +13.5 | 52.8% | 46.7% | 16.46 |
| -1% < gap <= -0.3% | full | 423,125 | +2.9 | +7.9 | 52.1% | 47.3% | 10.9 |
| flat (|gap| < 0.3%) | full | 868,670 | -0.1 | +2.1 | 50.5% | 48.5% | -0.33 |
| +0.3% <= gap < +1% | full | 535,491 | +0.4 | +0.0 | 49.6% | 49.6% | 1.63 |
| +1% <= gap < +2% | full | 172,212 | +6.2 | +3.9 | 50.7% | 50.7% | 11.44 |
| +2% <= gap < +5% | full | 63,460 | +1.9 | -5.2 | 49.0% | 49.0% | 1.5 |
| gap >= +5% | full | 12,920 | +22.1 | -2.3 | 49.7% | 49.7% | 5.06 |
| gap <= -5% | last_24m | 2,837 | -18.0 | -25.8 | 48.1% | 51.8% | -1.75 |
| -5% < gap <= -2% | last_24m | 15,014 | +25.8 | +37.7 | 55.2% | 44.5% | 9.15 |
| -2% < gap <= -1% | last_24m | 34,872 | +23.3 | +22.5 | 54.9% | 44.8% | 17.48 |
| -1% < gap <= -0.3% | last_24m | 87,289 | +6.4 | +8.0 | 52.1% | 47.4% | 10.14 |
| flat (|gap| < 0.3%) | last_24m | 150,648 | -1.3 | +0.0 | 49.6% | 48.3% | -2.94 |
| +0.3% <= gap < +1% | last_24m | 98,943 | -3.7 | -5.5 | 48.1% | 48.1% | -6.4 |
| +1% <= gap < +2% | last_24m | 39,263 | -2.9 | -7.2 | 48.3% | 48.3% | -2.51 |
| +2% <= gap < +5% | last_24m | 16,196 | -27.5 | -29.1 | 45.4% | 45.4% | -11.09 |
| gap >= +5% | last_24m | 3,207 | -51.2 | -57.7 | 42.9% | 42.9% | -6.3 |
| gap <= -5% | last_12m | 1,426 | +27.3 | +16.0 | 52.0% | 47.9% | 1.96 |
| -5% < gap <= -2% | last_12m | 8,026 | +19.3 | +30.8 | 54.4% | 45.2% | 5.15 |
| -2% < gap <= -1% | last_12m | 19,365 | +8.4 | +15.7 | 53.2% | 46.4% | 4.94 |
| -1% < gap <= -0.3% | last_12m | 44,130 | +2.9 | +5.5 | 51.3% | 48.3% | 3.15 |
| flat (|gap| < 0.3%) | last_12m | 68,596 | -2.8 | -3.1 | 48.8% | 48.1% | -4.27 |
| +0.3% <= gap < +1% | last_12m | 48,541 | -6.2 | -10.0 | 47.0% | 47.0% | -7.36 |
| +1% <= gap < +2% | last_12m | 23,564 | -4.2 | -12.2 | 47.2% | 47.2% | -2.79 |
| +2% <= gap < +5% | last_12m | 9,599 | +2.3 | -7.6 | 48.7% | 48.7% | 0.76 |
| gap >= +5% | last_12m | 1,851 | -27.6 | -37.9 | 44.6% | 44.6% | -2.64 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,660 | -11.9 | -16.2 | 47.9% | 47.9% | -2.14 |
| yesterday +5% to +10% | full | 38,253 | +1.1 | +0.0 | 49.6% | 49.6% | 0.67 |
| yesterday -5% to -10% | full | 36,140 | +19.7 | +15.7 | 52.1% | 47.5% | 10.4 |
| yesterday -10% or worse | full | 6,170 | +70.1 | +42.0 | 53.9% | 45.8% | 9.06 |
| yesterday +10% or more | last_24m | 1,815 | -56.3 | -60.0 | 42.8% | 42.8% | -5.8 |
| yesterday +5% to +10% | last_24m | 9,295 | +12.5 | +6.0 | 50.9% | 50.9% | 3.79 |
| yesterday -5% to -10% | last_24m | 8,719 | +31.4 | +21.9 | 53.4% | 46.4% | 7.89 |
| yesterday -10% or worse | last_24m | 1,558 | -8.3 | -5.7 | 48.8% | 51.0% | -0.7 |
| yesterday +10% or more | last_12m | 921 | +4.4 | +2.6 | 50.0% | 50.0% | 0.3 |
| yesterday +5% to +10% | last_12m | 5,669 | +23.0 | +20.5 | 52.8% | 52.8% | 5.35 |
| yesterday -5% to -10% | last_12m | 4,875 | -5.7 | -3.7 | 49.4% | 50.4% | -1.13 |
| yesterday -10% or worse | last_12m | 778 | -48.5 | -47.5 | 45.5% | 54.5% | -2.81 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,406 | +33.9 | +11.6 | 50.9% | 5.01 |
| 3-day return -15% to -10% | full | 20,144 | +17.9 | +8.9 | 51.0% | 6.33 |
| 3-day return >= +15% | full | 11,366 | +1.3 | -3.2 | 49.4% | 0.33 |
| 3-day return <= -15% | last_24m | 2,127 | +10.6 | -7.3 | 49.0% | 0.94 |
| 3-day return -15% to -10% | last_24m | 5,103 | +18.3 | -3.4 | 49.4% | 3.05 |
| 3-day return >= +15% | last_24m | 2,658 | +12.9 | +6.8 | 51.2% | 1.69 |
| 3-day return <= -15% | last_12m | 963 | +26.3 | +10.4 | 50.8% | 1.87 |
| 3-day return -15% to -10% | last_12m | 2,718 | -16.1 | -19.6 | 46.7% | -2.31 |
| 3-day return >= +15% | last_12m | 1,571 | +25.0 | +23.2 | 53.2% | 2.46 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 230,470 | +2.1 | +2.6 | 50.4% | 4.39 |
| momentum bottom decile (20d) | full | 230,796 | +2.8 | +1.9 | 50.2% | 5.56 |
| momentum top decile (20d) | last_24m | 45,013 | +2.4 | +2.5 | 50.4% | 1.99 |
| momentum bottom decile (20d) | last_24m | 45,085 | -0.2 | -0.7 | 49.6% | -0.12 |
| momentum top decile (20d) | last_12m | 22,590 | +4.7 | +0.0 | 50.0% | 2.61 |
| momentum bottom decile (20d) | last_12m | 22,590 | -4.4 | -2.7 | 49.1% | -2.43 |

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
| 2026 | 208,074 | 49.5% | -0.1 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,746 | +2.0 | +5.5 | 54.0% | 1.21 |
| SPY gap >= +0.5% | full | 434 | +8.5 | +22.3 | 59.9% | 1.71 |
| SPY gap <= -0.5% | full | 352 | +6.6 | +8.9 | 54.0% | 0.97 |
| SPY after 3 up days | full | 440 | +1.4 | +4.7 | 52.9% | 0.56 |
| SPY after a -1% day | full | 301 | +7.1 | +1.0 | 51.5% | 0.9 |
| SPY all sessions | last_24m | 501 | +0.7 | +4.5 | 52.1% | 0.16 |
| SPY gap >= +0.5% | last_24m | 81 | -10.0 | -5.6 | 46.9% | -0.95 |
| SPY gap <= -0.5% | last_24m | 69 | +22.0 | +5.6 | 53.6% | 1.09 |
| SPY after 3 up days | last_24m | 78 | +2.2 | +1.7 | 51.3% | 0.34 |
| SPY after a -1% day | last_24m | 59 | +32.7 | +6.4 | 57.6% | 1.39 |
| SPY all sessions | last_12m | 251 | -2.2 | +0.9 | 51.0% | -0.48 |
| SPY gap >= +0.5% | last_12m | 44 | -3.3 | -8.5 | 43.2% | -0.28 |
| SPY gap <= -0.5% | last_12m | 33 | +8.2 | +0.5 | 51.5% | 0.58 |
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
| 2026 | 232 | 51.7% | -1.7 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
