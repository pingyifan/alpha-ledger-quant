# Playbook priors, backtested on the full panel

901 tickers, 2016-01-04 to 2026-12-10, 2,359,347 stock-days (2,306,890 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.8 bps, t = 1.43, n = 63,849) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.0 bps/session for that side, clears 4 bps costs (t = 5.06, n = 12,985) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.5 bps/session for that side (t = -14.54, n = 60,488) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.1 bps/session for that side, clears 4 bps costs (t = 8.29, n = 12,216) |
| fade a +5% gap (short) | goes the other way: -22.0 bps/session for that side (t = -5.06, n = 12,985) |
| fade a -5% gap (long) | goes the other way: -43.1 bps/session for that side (t = -8.29, n = 12,216) |
| day-two fade after a +10% day (short) | supported: +11.7 bps/session for that side, clears 4 bps costs (t = 2.12, n = 7,725) |
| day-two bounce after a -10% day (long) | supported: +69.5 bps/session for that side, clears 4 bps costs (t = 9.03, n = 6,211) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.5 bps/session for that side, clears 4 bps costs (t = 4.97, n = 8,458) |
| 20-day momentum top decile (long) | positive but inside costs (+1.9 bps vs 4 bps, t = 4.0, n = 231,540) |
| 20-day momentum bottom decile (short) | goes the other way: -2.7 bps/session for that side (t = -5.33, n = 231,830) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,216 | -43.1 | -37.9 | 46.4% | 53.3% | -8.29 |
| -5% < gap <= -2% | full | 60,488 | +19.5 | +18.2 | 52.4% | 47.1% | 14.54 |
| -2% < gap <= -1% | full | 149,783 | +9.2 | +12.8 | 52.6% | 46.9% | 15.29 |
| -1% < gap <= -0.3% | full | 425,141 | +2.8 | +7.9 | 52.1% | 47.3% | 10.56 |
| flat (|gap| < 0.3%) | full | 871,390 | -0.1 | +2.1 | 50.5% | 48.5% | -0.71 |
| +0.3% <= gap < +1% | full | 537,612 | +0.3 | +0.0 | 49.6% | 49.6% | 1.36 |
| +1% <= gap < +2% | full | 173,426 | +6.0 | +3.6 | 50.6% | 50.6% | 11.02 |
| +2% <= gap < +5% | full | 63,849 | +1.8 | -5.4 | 49.0% | 49.0% | 1.43 |
| gap >= +5% | full | 12,985 | +22.0 | -2.5 | 49.6% | 49.6% | 5.06 |
| gap <= -5% | last_24m | 2,895 | -18.3 | -28.3 | 47.8% | 52.1% | -1.81 |
| -5% < gap <= -2% | last_24m | 15,287 | +23.5 | +34.5 | 54.8% | 44.9% | 8.42 |
| -2% < gap <= -1% | last_24m | 35,476 | +20.5 | +20.0 | 54.3% | 45.4% | 15.5 |
| -1% < gap <= -0.3% | last_24m | 87,703 | +6.5 | +8.1 | 52.2% | 47.4% | 10.25 |
| flat (|gap| < 0.3%) | last_24m | 150,045 | -0.9 | +0.0 | 49.7% | 48.4% | -2.06 |
| +0.3% <= gap < +1% | last_24m | 98,984 | -3.6 | -5.5 | 48.2% | 48.2% | -6.26 |
| +1% <= gap < +2% | last_24m | 39,649 | -3.3 | -7.8 | 48.1% | 48.1% | -2.89 |
| +2% <= gap < +5% | last_24m | 16,261 | -27.4 | -29.2 | 45.4% | 45.4% | -11.07 |
| gap >= +5% | last_24m | 3,214 | -51.0 | -58.6 | 42.9% | 42.9% | -6.28 |
| gap <= -5% | last_12m | 1,482 | +22.3 | +8.8 | 50.9% | 48.9% | 1.65 |
| -5% < gap <= -2% | last_12m | 8,273 | +14.8 | +26.4 | 53.6% | 46.1% | 4.03 |
| -2% < gap <= -1% | last_12m | 19,876 | +3.1 | +11.0 | 52.1% | 47.5% | 1.85 |
| -1% < gap <= -0.3% | last_12m | 44,310 | +1.5 | +4.5 | 51.0% | 48.6% | 1.67 |
| flat (|gap| < 0.3%) | last_12m | 67,514 | -4.2 | -4.1 | 48.5% | 48.2% | -6.24 |
| +0.3% <= gap < +1% | last_12m | 48,785 | -7.4 | -11.0 | 46.8% | 46.8% | -8.9 |
| +1% <= gap < +2% | last_12m | 24,032 | -5.6 | -13.9 | 46.8% | 46.8% | -3.75 |
| +2% <= gap < +5% | last_12m | 9,689 | +1.8 | -8.3 | 48.6% | 48.6% | 0.59 |
| gap >= +5% | last_12m | 1,857 | -29.6 | -38.5 | 44.5% | 44.5% | -2.84 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,725 | -11.7 | -16.2 | 47.9% | 47.9% | -2.12 |
| yesterday +5% to +10% | full | 38,573 | +1.0 | -0.5 | 49.6% | 49.6% | 0.59 |
| yesterday -5% to -10% | full | 36,517 | +19.4 | +15.3 | 52.0% | 47.6% | 10.26 |
| yesterday -10% or worse | full | 6,211 | +69.5 | +41.4 | 53.8% | 45.9% | 9.03 |
| yesterday +10% or more | last_24m | 1,829 | -54.4 | -59.3 | 42.8% | 42.8% | -5.65 |
| yesterday +5% to +10% | last_24m | 9,389 | +12.7 | +6.1 | 50.9% | 50.9% | 3.87 |
| yesterday -5% to -10% | last_24m | 8,839 | +31.7 | +21.7 | 53.4% | 46.4% | 8.05 |
| yesterday -10% or worse | last_24m | 1,566 | -7.3 | -4.2 | 49.1% | 50.8% | -0.62 |
| yesterday +10% or more | last_12m | 932 | +2.2 | -4.9 | 49.2% | 49.2% | 0.16 |
| yesterday +5% to +10% | last_12m | 5,718 | +21.3 | +17.9 | 52.5% | 52.5% | 4.96 |
| yesterday -5% to -10% | last_12m | 5,012 | -6.6 | -4.6 | 49.2% | 50.6% | -1.34 |
| yesterday -10% or worse | last_12m | 786 | -49.4 | -47.5 | 45.6% | 54.4% | -2.88 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,458 | +33.5 | +11.0 | 50.8% | 4.97 |
| 3-day return -15% to -10% | full | 20,341 | +18.3 | +9.0 | 51.0% | 6.51 |
| 3-day return >= +15% | full | 11,472 | +0.9 | -3.3 | 49.4% | 0.23 |
| 3-day return <= -15% | last_24m | 2,138 | +10.4 | -7.0 | 49.1% | 0.92 |
| 3-day return -15% to -10% | last_24m | 5,178 | +21.6 | +0.0 | 49.8% | 3.63 |
| 3-day return >= +15% | last_24m | 2,690 | +12.1 | +6.7 | 51.1% | 1.59 |
| 3-day return <= -15% | last_12m | 973 | +24.9 | +8.6 | 50.7% | 1.78 |
| 3-day return -15% to -10% | last_12m | 2,790 | -10.5 | -15.5 | 47.3% | -1.52 |
| 3-day return >= +15% | last_12m | 1,589 | +21.1 | +18.8 | 52.6% | 2.09 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 231,540 | +1.9 | +2.5 | 50.4% | 4.0 |
| momentum bottom decile (20d) | full | 231,830 | +2.7 | +1.7 | 50.2% | 5.33 |
| momentum top decile (20d) | last_24m | 45,090 | +2.5 | +2.5 | 50.4% | 2.02 |
| momentum bottom decile (20d) | last_24m | 45,181 | -0.2 | -0.7 | 49.6% | -0.17 |
| momentum top decile (20d) | last_12m | 22,590 | +2.3 | -1.8 | 49.5% | 1.25 |
| momentum bottom decile (20d) | last_12m | 22,681 | -6.1 | -4.9 | 48.8% | -3.34 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,753 | 52.8% | +10.4 |
| 2017 | 197,552 | 51.4% | +2.6 |
| 2018 | 201,342 | 49.3% | -6.4 |
| 2019 | 205,433 | 52.6% | +6.6 |
| 2020 | 210,380 | 49.7% | +0.5 |
| 2021 | 216,538 | 50.2% | +0.7 |
| 2022 | 218,169 | 50.0% | +1.2 |
| 2023 | 219,496 | 51.6% | +6.1 |
| 2024 | 224,213 | 50.3% | -0.8 |
| 2025 | 223,768 | 51.0% | +4.2 |
| 2026 | 213,246 | 49.2% | -1.4 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,751 | +1.8 | +5.4 | 53.9% | 1.14 |
| SPY gap >= +0.5% | full | 434 | +8.5 | +22.3 | 59.9% | 1.71 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 440 | +1.4 | +4.7 | 52.9% | 0.56 |
| SPY after a -1% day | full | 302 | +6.9 | +0.9 | 51.3% | 0.88 |
| SPY all sessions | last_24m | 501 | +0.3 | +4.5 | 52.1% | 0.06 |
| SPY gap >= +0.5% | last_24m | 81 | -10.0 | -5.6 | 46.9% | -0.95 |
| SPY gap <= -0.5% | last_24m | 71 | +17.4 | +0.9 | 52.1% | 0.87 |
| SPY after 3 up days | last_24m | 76 | +2.0 | +1.7 | 51.3% | 0.31 |
| SPY after a -1% day | last_24m | 60 | +31.3 | +6.0 | 56.7% | 1.35 |
| SPY all sessions | last_12m | 251 | -3.4 | +0.9 | 51.0% | -0.73 |
| SPY gap >= +0.5% | last_12m | 44 | -3.3 | -8.5 | 43.2% | -0.28 |
| SPY gap <= -0.5% | last_12m | 35 | -0.4 | -2.6 | 48.6% | -0.03 |
| SPY after 3 up days | last_12m | 31 | +3.5 | +7.7 | 54.8% | 0.39 |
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
| 2026 | 237 | 51.5% | -2.9 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
