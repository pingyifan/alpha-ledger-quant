# Playbook priors, backtested on the full panel

902 tickers, 2016-01-04 to 2026-12-15, 2,363,903 stock-days (2,311,417 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.7 bps, t = 1.33, n = 64,017) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.2 bps/session for that side, clears 4 bps costs (t = 5.12, n = 13,010) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.5 bps/session for that side (t = -14.54, n = 60,625) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.2 bps/session for that side, clears 4 bps costs (t = 8.33, n = 12,246) |
| fade a +5% gap (short) | goes the other way: -22.2 bps/session for that side (t = -5.12, n = 13,010) |
| fade a -5% gap (long) | goes the other way: -43.2 bps/session for that side (t = -8.33, n = 12,246) |
| day-two fade after a +10% day (short) | supported: +12.1 bps/session for that side, clears 4 bps costs (t = 2.18, n = 7,737) |
| day-two bounce after a -10% day (long) | supported: +69.3 bps/session for that side, clears 4 bps costs (t = 9.01, n = 6,228) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.4 bps/session for that side, clears 4 bps costs (t = 4.96, n = 8,474) |
| 20-day momentum top decile (long) | positive but inside costs (+1.8 bps vs 4 bps, t = 3.87, n = 232,009) |
| 20-day momentum bottom decile (short) | goes the other way: -2.7 bps/session for that side (t = -5.2, n = 232,231) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,246 | -43.2 | -38.0 | 46.4% | 53.4% | -8.33 |
| -5% < gap <= -2% | full | 60,625 | +19.5 | +18.2 | 52.4% | 47.2% | 14.54 |
| -2% < gap <= -1% | full | 150,085 | +9.2 | +12.8 | 52.6% | 46.9% | 15.24 |
| -1% < gap <= -0.3% | full | 425,889 | +2.8 | +7.8 | 52.1% | 47.3% | 10.47 |
| flat (|gap| < 0.3%) | full | 872,579 | -0.1 | +2.0 | 50.5% | 48.5% | -0.84 |
| +0.3% <= gap < +1% | full | 538,943 | +0.2 | +0.0 | 49.5% | 49.5% | 0.77 |
| +1% <= gap < +2% | full | 174,023 | +5.7 | +3.4 | 50.6% | 50.6% | 10.62 |
| +2% <= gap < +5% | full | 64,017 | +1.7 | -5.6 | 49.0% | 49.0% | 1.33 |
| gap >= +5% | full | 13,010 | +22.2 | -2.5 | 49.6% | 49.6% | 5.12 |
| gap <= -5% | last_24m | 2,899 | -19.8 | -29.6 | 47.6% | 52.3% | -1.96 |
| -5% < gap <= -2% | last_24m | 15,325 | +23.1 | +34.0 | 54.7% | 45.0% | 8.28 |
| -2% < gap <= -1% | last_24m | 35,497 | +20.4 | +19.9 | 54.3% | 45.4% | 15.41 |
| -1% < gap <= -0.3% | last_24m | 87,545 | +6.5 | +8.2 | 52.2% | 47.4% | 10.33 |
| flat (|gap| < 0.3%) | last_24m | 149,463 | -0.7 | +0.0 | 49.8% | 48.3% | -1.56 |
| +0.3% <= gap < +1% | last_24m | 99,146 | -4.0 | -5.6 | 48.1% | 48.1% | -7.04 |
| +1% <= gap < +2% | last_24m | 39,773 | -4.1 | -8.2 | 48.0% | 48.0% | -3.61 |
| +2% <= gap < +5% | last_24m | 16,275 | -27.7 | -29.8 | 45.3% | 45.3% | -11.19 |
| gap >= +5% | last_24m | 3,213 | -50.6 | -58.7 | 42.9% | 42.9% | -6.24 |
| gap <= -5% | last_12m | 1,486 | +20.0 | +7.3 | 50.7% | 49.2% | 1.48 |
| -5% < gap <= -2% | last_12m | 8,302 | +14.6 | +25.1 | 53.4% | 46.2% | 3.99 |
| -2% < gap <= -1% | last_12m | 19,863 | +3.0 | +10.8 | 52.1% | 47.6% | 1.8 |
| -1% < gap <= -0.3% | last_12m | 44,339 | +1.3 | +4.1 | 50.9% | 48.7% | 1.4 |
| flat (|gap| < 0.3%) | last_12m | 67,047 | -4.3 | -4.2 | 48.4% | 48.2% | -6.33 |
| +0.3% <= gap < +1% | last_12m | 48,440 | -8.3 | -11.6 | 46.6% | 46.6% | -9.85 |
| +1% <= gap < +2% | last_12m | 24,141 | -6.4 | -14.2 | 46.7% | 46.7% | -4.35 |
| +2% <= gap < +5% | last_12m | 9,702 | +2.2 | -7.9 | 48.7% | 48.7% | 0.72 |
| gap >= +5% | last_12m | 1,855 | -28.7 | -38.5 | 44.5% | 44.5% | -2.75 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,737 | -12.1 | -16.4 | 47.9% | 47.9% | -2.18 |
| yesterday +5% to +10% | full | 38,661 | +0.9 | -0.5 | 49.6% | 49.6% | 0.57 |
| yesterday -5% to -10% | full | 36,745 | +19.3 | +15.4 | 52.0% | 47.6% | 10.28 |
| yesterday -10% or worse | full | 6,228 | +69.3 | +41.4 | 53.8% | 45.9% | 9.01 |
| yesterday +10% or more | last_24m | 1,828 | -55.3 | -59.6 | 42.7% | 42.7% | -5.73 |
| yesterday +5% to +10% | last_24m | 9,394 | +12.2 | +6.0 | 50.9% | 50.9% | 3.73 |
| yesterday -5% to -10% | last_24m | 8,989 | +31.8 | +22.6 | 53.5% | 46.3% | 8.2 |
| yesterday -10% or worse | last_24m | 1,569 | -7.5 | -4.1 | 49.2% | 50.7% | -0.64 |
| yesterday +10% or more | last_12m | 931 | +2.3 | -4.9 | 49.3% | 49.3% | 0.16 |
| yesterday +5% to +10% | last_12m | 5,683 | +20.2 | +16.5 | 52.3% | 52.3% | 4.69 |
| yesterday -5% to -10% | last_12m | 5,143 | -4.8 | -1.4 | 49.7% | 50.1% | -1.0 |
| yesterday -10% or worse | last_12m | 783 | -47.9 | -45.5 | 45.9% | 54.1% | -2.76 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,474 | +33.4 | +11.0 | 50.8% | 4.96 |
| 3-day return -15% to -10% | full | 20,402 | +18.5 | +9.0 | 51.0% | 6.6 |
| 3-day return >= +15% | full | 11,494 | +0.8 | -3.4 | 49.4% | 0.2 |
| 3-day return <= -15% | last_24m | 2,138 | +10.2 | -7.0 | 49.2% | 0.9 |
| 3-day return -15% to -10% | last_24m | 5,188 | +21.4 | -0.3 | 49.8% | 3.61 |
| 3-day return >= +15% | last_24m | 2,690 | +12.1 | +6.7 | 51.1% | 1.59 |
| 3-day return <= -15% | last_12m | 975 | +24.0 | +8.6 | 50.7% | 1.71 |
| 3-day return -15% to -10% | last_12m | 2,810 | -10.3 | -16.0 | 47.2% | -1.5 |
| 3-day return >= +15% | last_12m | 1,588 | +21.6 | +18.9 | 52.6% | 2.14 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 232,009 | +1.8 | +2.4 | 50.4% | 3.87 |
| momentum bottom decile (20d) | full | 232,231 | +2.7 | +1.6 | 50.2% | 5.2 |
| momentum top decile (20d) | last_24m | 45,091 | +2.2 | +2.3 | 50.4% | 1.81 |
| momentum bottom decile (20d) | last_24m | 45,116 | -0.2 | -0.6 | 49.6% | -0.14 |
| momentum top decile (20d) | last_12m | 22,591 | +2.5 | -1.6 | 49.5% | 1.4 |
| momentum bottom decile (20d) | last_12m | 22,616 | -6.2 | -5.2 | 48.8% | -3.39 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,985 | 52.8% | +10.4 |
| 2017 | 197,800 | 51.4% | +2.6 |
| 2018 | 201,593 | 49.3% | -6.5 |
| 2019 | 205,683 | 52.6% | +6.6 |
| 2020 | 210,633 | 49.7% | +0.6 |
| 2021 | 216,790 | 50.2% | +0.7 |
| 2022 | 218,420 | 50.0% | +1.2 |
| 2023 | 219,746 | 51.6% | +6.1 |
| 2024 | 224,463 | 50.3% | -0.8 |
| 2025 | 224,018 | 51.0% | +4.2 |
| 2026 | 215,286 | 49.0% | -2.1 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,753 | +1.8 | +5.4 | 53.9% | 1.12 |
| SPY gap >= +0.5% | full | 434 | +8.5 | +22.3 | 59.9% | 1.71 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 440 | +1.4 | +4.7 | 52.9% | 0.56 |
| SPY after a -1% day | full | 303 | +7.0 | +1.0 | 51.5% | 0.89 |
| SPY all sessions | last_24m | 500 | +0.1 | +4.8 | 52.2% | 0.03 |
| SPY gap >= +0.5% | last_24m | 81 | -10.0 | -5.6 | 46.9% | -0.95 |
| SPY gap <= -0.5% | last_24m | 71 | +17.4 | +0.9 | 52.1% | 0.87 |
| SPY after 3 up days | last_24m | 76 | +2.0 | +1.7 | 51.3% | 0.31 |
| SPY after a -1% day | last_24m | 61 | +31.4 | +6.4 | 57.4% | 1.37 |
| SPY all sessions | last_12m | 251 | -3.7 | +0.9 | 51.0% | -0.79 |
| SPY gap >= +0.5% | last_12m | 44 | -3.3 | -8.5 | 43.2% | -0.28 |
| SPY gap <= -0.5% | last_12m | 35 | -0.4 | -2.6 | 48.6% | -0.03 |
| SPY after 3 up days | last_12m | 31 | +3.5 | +7.7 | 54.8% | 0.39 |
| SPY after a -1% day | last_12m | 30 | -13.5 | -14.8 | 43.3% | -0.76 |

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
| 2026 | 239 | 51.5% | -3.3 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
