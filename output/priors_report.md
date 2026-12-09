# Playbook priors, backtested on the full panel

901 tickers, 2016-01-04 to 2026-12-08, 2,357,545 stock-days (2,305,085 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.8 bps, t = 1.43, n = 63,839) |
| long a stock that gapped up 5%+ (continuation) | supported: +21.8 bps/session for that side, clears 4 bps costs (t = 5.02, n = 12,980) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.9 bps/session for that side (t = -14.86, n = 60,398) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.0 bps/session for that side, clears 4 bps costs (t = 8.28, n = 12,214) |
| fade a +5% gap (short) | goes the other way: -21.8 bps/session for that side (t = -5.02, n = 12,980) |
| fade a -5% gap (long) | goes the other way: -43.0 bps/session for that side (t = -8.28, n = 12,214) |
| day-two fade after a +10% day (short) | supported: +11.7 bps/session for that side, clears 4 bps costs (t = 2.11, n = 7,720) |
| day-two bounce after a -10% day (long) | supported: +69.5 bps/session for that side, clears 4 bps costs (t = 9.02, n = 6,207) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.5 bps/session for that side, clears 4 bps costs (t = 4.97, n = 8,449) |
| 20-day momentum top decile (long) | positive but inside costs (+2.0 bps vs 4 bps, t = 4.22, n = 231,357) |
| 20-day momentum bottom decile (short) | goes the other way: -2.8 bps/session for that side (t = -5.39, n = 231,649) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,214 | -43.0 | -37.5 | 46.4% | 53.3% | -8.28 |
| -5% < gap <= -2% | full | 60,398 | +19.9 | +18.6 | 52.5% | 47.1% | 14.86 |
| -2% < gap <= -1% | full | 149,364 | +9.7 | +13.2 | 52.8% | 46.8% | 16.14 |
| -1% < gap <= -0.3% | full | 424,564 | +2.9 | +7.9 | 52.1% | 47.3% | 10.79 |
| flat (|gap| < 0.3%) | full | 870,875 | -0.1 | +2.1 | 50.5% | 48.5% | -0.63 |
| +0.3% <= gap < +1% | full | 537,465 | +0.3 | +0.0 | 49.6% | 49.6% | 1.36 |
| +1% <= gap < +2% | full | 173,386 | +5.9 | +3.6 | 50.6% | 50.6% | 11.01 |
| +2% <= gap < +5% | full | 63,839 | +1.8 | -5.4 | 49.0% | 49.0% | 1.43 |
| gap >= +5% | full | 12,980 | +21.8 | -2.5 | 49.6% | 49.6% | 5.02 |
| gap <= -5% | last_24m | 2,898 | -18.5 | -28.4 | 47.8% | 52.1% | -1.83 |
| -5% < gap <= -2% | last_24m | 15,218 | +24.8 | +35.7 | 55.0% | 44.7% | 8.88 |
| -2% < gap <= -1% | last_24m | 35,110 | +22.7 | +21.9 | 54.7% | 44.9% | 17.08 |
| -1% < gap <= -0.3% | last_24m | 87,431 | +6.5 | +8.1 | 52.2% | 47.4% | 10.33 |
| flat (|gap| < 0.3%) | last_24m | 150,389 | -1.2 | +0.0 | 49.7% | 48.3% | -2.78 |
| +0.3% <= gap < +1% | last_24m | 99,240 | -3.8 | -5.7 | 48.1% | 48.1% | -6.67 |
| +1% <= gap < +2% | last_24m | 39,706 | -3.4 | -8.0 | 48.1% | 48.1% | -3.02 |
| +2% <= gap < +5% | last_24m | 16,290 | -27.6 | -29.4 | 45.3% | 45.3% | -11.15 |
| gap >= +5% | last_24m | 3,218 | -52.6 | -59.1 | 42.8% | 42.8% | -6.5 |
| gap <= -5% | last_12m | 1,486 | +22.6 | +10.2 | 51.1% | 48.8% | 1.68 |
| -5% < gap <= -2% | last_12m | 8,197 | +18.0 | +28.6 | 54.1% | 45.6% | 4.87 |
| -2% < gap <= -1% | last_12m | 19,530 | +7.4 | +14.5 | 53.0% | 46.7% | 4.41 |
| -1% < gap <= -0.3% | last_12m | 44,064 | +2.6 | +5.4 | 51.3% | 48.3% | 2.87 |
| flat (|gap| < 0.3%) | last_12m | 67,955 | -3.0 | -3.3 | 48.8% | 48.1% | -4.51 |
| +0.3% <= gap < +1% | last_12m | 49,002 | -6.9 | -10.7 | 46.8% | 46.8% | -8.22 |
| +1% <= gap < +2% | last_12m | 24,032 | -5.4 | -14.0 | 46.8% | 46.8% | -3.66 |
| +2% <= gap < +5% | last_12m | 9,691 | +2.0 | -7.9 | 48.7% | 48.7% | 0.67 |
| gap >= +5% | last_12m | 1,857 | -31.1 | -40.2 | 44.3% | 44.3% | -3.0 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,720 | -11.7 | -16.3 | 47.9% | 47.9% | -2.11 |
| yesterday +5% to +10% | full | 38,540 | +1.0 | +0.0 | 49.6% | 49.6% | 0.64 |
| yesterday -5% to -10% | full | 36,501 | +19.3 | +15.2 | 52.0% | 47.6% | 10.23 |
| yesterday -10% or worse | full | 6,207 | +69.5 | +41.4 | 53.8% | 45.9% | 9.02 |
| yesterday +10% or more | last_24m | 1,829 | -54.8 | -59.4 | 42.9% | 42.9% | -5.68 |
| yesterday +5% to +10% | last_24m | 9,380 | +12.3 | +6.0 | 50.9% | 50.9% | 3.75 |
| yesterday -5% to -10% | last_24m | 8,858 | +31.1 | +21.2 | 53.3% | 46.5% | 7.91 |
| yesterday -10% or worse | last_24m | 1,569 | -8.1 | -4.4 | 49.0% | 50.9% | -0.69 |
| yesterday +10% or more | last_12m | 929 | +3.4 | -1.9 | 49.5% | 49.5% | 0.23 |
| yesterday +5% to +10% | last_12m | 5,695 | +22.3 | +19.1 | 52.7% | 52.7% | 5.19 |
| yesterday -5% to -10% | last_12m | 5,013 | -6.4 | -4.6 | 49.2% | 50.6% | -1.3 |
| yesterday -10% or worse | last_12m | 786 | -49.0 | -47.5 | 45.6% | 54.4% | -2.85 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,449 | +33.5 | +11.1 | 50.8% | 4.97 |
| 3-day return -15% to -10% | full | 20,301 | +17.6 | +8.5 | 50.9% | 6.27 |
| 3-day return >= +15% | full | 11,466 | +1.0 | -3.3 | 49.4% | 0.25 |
| 3-day return <= -15% | last_24m | 2,133 | +10.0 | -7.3 | 49.0% | 0.89 |
| 3-day return -15% to -10% | last_24m | 5,147 | +18.7 | -2.8 | 49.5% | 3.14 |
| 3-day return >= +15% | last_24m | 2,692 | +11.8 | +6.7 | 51.1% | 1.56 |
| 3-day return <= -15% | last_12m | 966 | +25.6 | +10.8 | 50.8% | 1.82 |
| 3-day return -15% to -10% | last_12m | 2,757 | -15.4 | -17.7 | 46.8% | -2.22 |
| 3-day return >= +15% | last_12m | 1,587 | +22.5 | +20.7 | 52.7% | 2.23 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 231,357 | +2.0 | +2.6 | 50.4% | 4.22 |
| momentum bottom decile (20d) | full | 231,649 | +2.8 | +1.7 | 50.2% | 5.39 |
| momentum top decile (20d) | last_24m | 45,090 | +2.2 | +2.4 | 50.4% | 1.83 |
| momentum bottom decile (20d) | last_24m | 45,181 | -0.1 | -0.7 | 49.6% | -0.12 |
| momentum top decile (20d) | last_12m | 22,590 | +4.5 | +0.0 | 49.9% | 2.46 |
| momentum bottom decile (20d) | last_12m | 22,681 | -5.4 | -4.1 | 48.9% | -2.98 |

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
| 2026 | 211,446 | 49.3% | -0.8 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,749 | +1.9 | +5.4 | 53.9% | 1.18 |
| SPY gap >= +0.5% | full | 434 | +8.5 | +22.3 | 59.9% | 1.71 |
| SPY gap <= -0.5% | full | 353 | +6.3 | +8.0 | 53.8% | 0.93 |
| SPY after 3 up days | full | 440 | +1.4 | +4.7 | 52.9% | 0.56 |
| SPY after a -1% day | full | 302 | +6.9 | +0.9 | 51.3% | 0.88 |
| SPY all sessions | last_24m | 501 | +0.4 | +3.2 | 51.9% | 0.1 |
| SPY gap >= +0.5% | last_24m | 81 | -10.0 | -5.6 | 46.9% | -0.95 |
| SPY gap <= -0.5% | last_24m | 70 | +20.5 | +3.3 | 52.9% | 1.02 |
| SPY after 3 up days | last_24m | 76 | +2.0 | +1.7 | 51.3% | 0.31 |
| SPY after a -1% day | last_24m | 60 | +31.3 | +6.0 | 56.7% | 1.35 |
| SPY all sessions | last_12m | 251 | -2.4 | +0.9 | 51.0% | -0.53 |
| SPY gap >= +0.5% | last_12m | 44 | -3.3 | -8.5 | 43.2% | -0.28 |
| SPY gap <= -0.5% | last_12m | 34 | +5.5 | -1.0 | 50.0% | 0.39 |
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
| 2026 | 235 | 51.5% | -2.2 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
