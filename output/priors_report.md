# Playbook priors, backtested on the full panel

901 tickers, 2016-01-04 to 2026-12-16, 2,362,951 stock-days (2,310,485 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.7 bps, t = 1.36, n = 64,027) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.6 bps/session for that side, clears 4 bps costs (t = 5.21, n = 13,025) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.5 bps/session for that side (t = -14.52, n = 60,598) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.1 bps/session for that side, clears 4 bps costs (t = 8.31, n = 12,237) |
| fade a +5% gap (short) | goes the other way: -22.6 bps/session for that side (t = -5.21, n = 13,025) |
| fade a -5% gap (long) | goes the other way: -43.1 bps/session for that side (t = -8.31, n = 12,237) |
| day-two fade after a +10% day (short) | supported: +12.1 bps/session for that side, clears 4 bps costs (t = 2.18, n = 7,726) |
| day-two bounce after a -10% day (long) | supported: +69.3 bps/session for that side, clears 4 bps costs (t = 9.0, n = 6,220) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.7 bps/session for that side, clears 4 bps costs (t = 5.0, n = 8,471) |
| 20-day momentum top decile (long) | positive but inside costs (+1.8 bps vs 4 bps, t = 3.77, n = 231,897) |
| 20-day momentum bottom decile (short) | goes the other way: -2.7 bps/session for that side (t = -5.19, n = 232,189) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,237 | -43.1 | -37.8 | 46.4% | 53.3% | -8.31 |
| -5% < gap <= -2% | full | 60,598 | +19.5 | +18.2 | 52.4% | 47.2% | 14.52 |
| -2% < gap <= -1% | full | 150,114 | +9.3 | +12.9 | 52.7% | 46.9% | 15.48 |
| -1% < gap <= -0.3% | full | 425,686 | +2.8 | +7.9 | 52.1% | 47.3% | 10.45 |
| flat (|gap| < 0.3%) | full | 872,178 | -0.2 | +2.0 | 50.4% | 48.5% | -1.2 |
| +0.3% <= gap < +1% | full | 538,673 | +0.1 | +0.0 | 49.5% | 49.5% | 0.37 |
| +1% <= gap < +2% | full | 173,947 | +5.6 | +3.4 | 50.6% | 50.6% | 10.44 |
| +2% <= gap < +5% | full | 64,027 | +1.7 | -5.6 | 49.0% | 49.0% | 1.36 |
| gap >= +5% | full | 13,025 | +22.6 | -1.8 | 49.7% | 49.7% | 5.21 |
| gap <= -5% | last_24m | 2,896 | -20.0 | -29.8 | 47.6% | 52.3% | -1.98 |
| -5% < gap <= -2% | last_24m | 15,336 | +23.0 | +34.0 | 54.7% | 45.0% | 8.26 |
| -2% < gap <= -1% | last_24m | 35,642 | +20.7 | +20.3 | 54.4% | 45.3% | 15.72 |
| -1% < gap <= -0.3% | last_24m | 87,594 | +6.6 | +8.3 | 52.2% | 47.4% | 10.37 |
| flat (|gap| < 0.3%) | last_24m | 149,369 | -1.0 | +0.0 | 49.8% | 48.4% | -2.31 |
| +0.3% <= gap < +1% | last_24m | 99,282 | -4.5 | -6.0 | 48.0% | 48.0% | -7.89 |
| +1% <= gap < +2% | last_24m | 39,846 | -4.5 | -8.4 | 48.0% | 48.0% | -3.92 |
| +2% <= gap < +5% | last_24m | 16,331 | -27.4 | -29.4 | 45.3% | 45.3% | -11.09 |
| gap >= +5% | last_24m | 3,246 | -48.4 | -55.6 | 43.2% | 43.2% | -6.02 |
| gap <= -5% | last_12m | 1,483 | +20.2 | +7.5 | 50.7% | 49.2% | 1.49 |
| -5% < gap <= -2% | last_12m | 8,320 | +14.8 | +25.1 | 53.4% | 46.2% | 4.04 |
| -2% < gap <= -1% | last_12m | 20,016 | +4.0 | +11.6 | 52.3% | 47.3% | 2.37 |
| -1% < gap <= -0.3% | last_12m | 44,488 | +1.5 | +4.3 | 51.0% | 48.6% | 1.64 |
| flat (|gap| < 0.3%) | last_12m | 67,087 | -4.8 | -4.3 | 48.4% | 48.2% | -7.04 |
| +0.3% <= gap < +1% | last_12m | 48,552 | -9.0 | -11.9 | 46.5% | 46.5% | -10.63 |
| +1% <= gap < +2% | last_12m | 24,228 | -6.8 | -14.4 | 46.7% | 46.7% | -4.58 |
| +2% <= gap < +5% | last_12m | 9,764 | +2.9 | -7.5 | 48.8% | 48.8% | 0.95 |
| gap >= +5% | last_12m | 1,888 | -25.0 | -35.4 | 45.1% | 45.1% | -2.43 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,726 | -12.1 | -16.4 | 47.9% | 47.9% | -2.18 |
| yesterday +5% to +10% | full | 38,632 | +0.9 | -0.5 | 49.6% | 49.6% | 0.55 |
| yesterday -5% to -10% | full | 36,738 | +19.2 | +15.2 | 52.0% | 47.6% | 10.22 |
| yesterday -10% or worse | full | 6,220 | +69.3 | +41.7 | 53.8% | 45.9% | 9.0 |
| yesterday +10% or more | last_24m | 1,824 | -55.8 | -60.0 | 42.6% | 42.6% | -5.79 |
| yesterday +5% to +10% | last_24m | 9,395 | +12.0 | +5.9 | 50.9% | 50.9% | 3.68 |
| yesterday -5% to -10% | last_24m | 9,012 | +31.3 | +21.6 | 53.4% | 46.4% | 8.08 |
| yesterday -10% or worse | last_24m | 1,569 | -8.5 | -4.2 | 49.1% | 50.7% | -0.72 |
| yesterday +10% or more | last_12m | 931 | +2.3 | -4.9 | 49.3% | 49.3% | 0.16 |
| yesterday +5% to +10% | last_12m | 5,688 | +20.0 | +15.9 | 52.2% | 52.2% | 4.66 |
| yesterday -5% to -10% | last_12m | 5,162 | -5.5 | -2.4 | 49.5% | 50.2% | -1.15 |
| yesterday -10% or worse | last_12m | 782 | -49.9 | -46.2 | 45.6% | 54.4% | -2.88 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,471 | +33.7 | +11.1 | 50.8% | 5.0 |
| 3-day return -15% to -10% | full | 20,421 | +18.4 | +8.9 | 51.0% | 6.58 |
| 3-day return >= +15% | full | 11,475 | +0.8 | -3.3 | 49.4% | 0.21 |
| 3-day return <= -15% | last_24m | 2,144 | +10.1 | -7.0 | 49.2% | 0.9 |
| 3-day return -15% to -10% | last_24m | 5,222 | +21.0 | -1.5 | 49.7% | 3.55 |
| 3-day return >= +15% | last_24m | 2,685 | +11.7 | +6.7 | 51.1% | 1.55 |
| 3-day return <= -15% | last_12m | 979 | +23.0 | +6.7 | 50.5% | 1.64 |
| 3-day return -15% to -10% | last_12m | 2,842 | -10.9 | -16.7 | 47.0% | -1.6 |
| 3-day return >= +15% | last_12m | 1,589 | +21.6 | +19.0 | 52.7% | 2.14 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 231,897 | +1.8 | +2.4 | 50.4% | 3.77 |
| momentum bottom decile (20d) | full | 232,189 | +2.7 | +1.6 | 50.2% | 5.19 |
| momentum top decile (20d) | last_24m | 45,090 | +1.8 | +2.0 | 50.3% | 1.49 |
| momentum bottom decile (20d) | last_24m | 45,181 | -0.1 | +0.0 | 49.7% | -0.12 |
| momentum top decile (20d) | last_12m | 22,590 | +2.4 | -1.4 | 49.5% | 1.31 |
| momentum bottom decile (20d) | last_12m | 22,681 | -6.3 | -5.1 | 48.8% | -3.46 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,753 | 52.8% | +10.4 |
| 2017 | 197,549 | 51.4% | +2.6 |
| 2018 | 201,342 | 49.4% | -6.4 |
| 2019 | 205,433 | 52.6% | +6.6 |
| 2020 | 210,380 | 49.7% | +0.6 |
| 2021 | 216,538 | 50.2% | +0.7 |
| 2022 | 218,169 | 50.0% | +1.2 |
| 2023 | 219,496 | 51.5% | +6.1 |
| 2024 | 224,211 | 50.3% | -0.8 |
| 2025 | 223,768 | 51.0% | +4.2 |
| 2026 | 216,846 | 49.0% | -2.5 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,755 | +1.8 | +5.4 | 53.9% | 1.09 |
| SPY gap >= +0.5% | full | 435 | +8.1 | +22.3 | 59.8% | 1.62 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 440 | +1.4 | +4.7 | 52.9% | 0.56 |
| SPY after a -1% day | full | 305 | +6.5 | +1.0 | 51.5% | 0.84 |
| SPY all sessions | last_24m | 501 | -0.1 | +4.5 | 52.1% | -0.03 |
| SPY gap >= +0.5% | last_24m | 82 | -12.1 | -6.4 | 46.3% | -1.14 |
| SPY gap <= -0.5% | last_24m | 71 | +17.4 | +0.9 | 52.1% | 0.87 |
| SPY after 3 up days | last_24m | 76 | +2.0 | +1.7 | 51.3% | 0.31 |
| SPY after a -1% day | last_24m | 63 | +28.5 | +6.4 | 57.1% | 1.27 |
| SPY all sessions | last_12m | 251 | -3.8 | +2.6 | 51.4% | -0.81 |
| SPY gap >= +0.5% | last_12m | 44 | -5.8 | -8.5 | 43.2% | -0.47 |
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
| 2026 | 241 | 51.4% | -3.7 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
