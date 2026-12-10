# Playbook priors, backtested on the full panel

900 tickers, 2016-01-04 to 2026-12-09, 2,355,696 stock-days (2,304,103 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.8 bps, t = 1.44, n = 63,812) |
| long a stock that gapped up 5%+ (continuation) | supported: +21.9 bps/session for that side, clears 4 bps costs (t = 5.05, n = 12,975) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -20.0 bps/session for that side (t = -14.9, n = 60,380) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.0 bps/session for that side, clears 4 bps costs (t = 8.28, n = 12,207) |
| fade a +5% gap (short) | goes the other way: -21.9 bps/session for that side (t = -5.05, n = 12,975) |
| fade a -5% gap (long) | goes the other way: -43.0 bps/session for that side (t = -8.28, n = 12,207) |
| day-two fade after a +10% day (short) | supported: +11.7 bps/session for that side, clears 4 bps costs (t = 2.11, n = 7,716) |
| day-two bounce after a -10% day (long) | supported: +69.7 bps/session for that side, clears 4 bps costs (t = 9.04, n = 6,206) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.7 bps/session for that side, clears 4 bps costs (t = 5.0, n = 8,452) |
| 20-day momentum top decile (long) | positive but inside costs (+2.0 bps vs 4 bps, t = 4.24, n = 231,302) |
| 20-day momentum bottom decile (short) | goes the other way: -2.8 bps/session for that side (t = -5.57, n = 231,550) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,207 | -43.0 | -37.4 | 46.4% | 53.3% | -8.28 |
| -5% < gap <= -2% | full | 60,380 | +20.0 | +18.6 | 52.5% | 47.1% | 14.9 |
| -2% < gap <= -1% | full | 149,289 | +9.8 | +13.3 | 52.8% | 46.8% | 16.29 |
| -1% < gap <= -0.3% | full | 424,375 | +2.9 | +8.0 | 52.1% | 47.3% | 11.0 |
| flat (|gap| < 0.3%) | full | 870,660 | -0.1 | +2.1 | 50.5% | 48.5% | -0.61 |
| +0.3% <= gap < +1% | full | 537,130 | +0.3 | +0.0 | 49.6% | 49.6% | 1.36 |
| +1% <= gap < +2% | full | 173,275 | +5.9 | +3.6 | 50.6% | 50.6% | 11.01 |
| +2% <= gap < +5% | full | 63,812 | +1.8 | -5.4 | 49.0% | 49.0% | 1.44 |
| gap >= +5% | full | 12,975 | +21.9 | -2.5 | 49.6% | 49.6% | 5.05 |
| gap <= -5% | last_24m | 2,897 | -18.4 | -28.4 | 47.7% | 52.2% | -1.82 |
| -5% < gap <= -2% | last_24m | 15,218 | +25.1 | +35.9 | 55.0% | 44.7% | 8.98 |
| -2% < gap <= -1% | last_24m | 35,110 | +23.1 | +22.3 | 54.8% | 44.9% | 17.42 |
| -1% < gap <= -0.3% | last_24m | 87,444 | +6.9 | +8.4 | 52.3% | 47.3% | 10.9 |
| flat (|gap| < 0.3%) | last_24m | 150,210 | -0.9 | +0.0 | 49.7% | 48.3% | -2.18 |
| +0.3% <= gap < +1% | last_24m | 99,032 | -3.7 | -5.6 | 48.1% | 48.1% | -6.49 |
| +1% <= gap < +2% | last_24m | 39,622 | -3.3 | -7.8 | 48.1% | 48.1% | -2.89 |
| +2% <= gap < +5% | last_24m | 16,259 | -27.5 | -29.4 | 45.4% | 45.4% | -11.12 |
| gap >= +5% | last_24m | 3,214 | -50.9 | -58.5 | 42.9% | 42.9% | -6.28 |
| gap <= -5% | last_12m | 1,482 | +22.3 | +8.8 | 50.9% | 48.9% | 1.65 |
| -5% < gap <= -2% | last_12m | 8,192 | +18.0 | +28.6 | 54.0% | 45.6% | 4.86 |
| -2% < gap <= -1% | last_12m | 19,511 | +7.8 | +14.8 | 53.0% | 46.6% | 4.62 |
| -1% < gap <= -0.3% | last_12m | 44,030 | +2.9 | +5.5 | 51.3% | 48.3% | 3.21 |
| flat (|gap| < 0.3%) | last_12m | 67,873 | -2.9 | -3.2 | 48.8% | 48.1% | -4.27 |
| +0.3% <= gap < +1% | last_12m | 48,910 | -6.7 | -10.5 | 46.9% | 46.9% | -8.04 |
| +1% <= gap < +2% | last_12m | 24,020 | -5.3 | -13.7 | 46.8% | 46.8% | -3.56 |
| +2% <= gap < +5% | last_12m | 9,690 | +2.1 | -8.0 | 48.7% | 48.7% | 0.69 |
| gap >= +5% | last_12m | 1,857 | -29.6 | -38.5 | 44.5% | 44.5% | -2.84 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,716 | -11.7 | -16.2 | 47.9% | 47.9% | -2.11 |
| yesterday +5% to +10% | full | 38,541 | +1.1 | +0.0 | 49.6% | 49.6% | 0.68 |
| yesterday -5% to -10% | full | 36,495 | +19.3 | +15.3 | 52.0% | 47.6% | 10.24 |
| yesterday -10% or worse | full | 6,206 | +69.7 | +41.4 | 53.8% | 45.9% | 9.04 |
| yesterday +10% or more | last_24m | 1,828 | -54.3 | -59.3 | 42.9% | 42.9% | -5.64 |
| yesterday +5% to +10% | last_24m | 9,378 | +13.0 | +6.3 | 51.0% | 51.0% | 3.96 |
| yesterday -5% to -10% | last_24m | 8,854 | +31.3 | +21.3 | 53.3% | 46.5% | 7.96 |
| yesterday -10% or worse | last_24m | 1,568 | -7.8 | -4.2 | 49.1% | 50.8% | -0.67 |
| yesterday +10% or more | last_12m | 929 | +2.8 | -3.8 | 49.4% | 49.4% | 0.2 |
| yesterday +5% to +10% | last_12m | 5,705 | +22.5 | +19.1 | 52.6% | 52.6% | 5.24 |
| yesterday -5% to -10% | last_12m | 5,002 | -6.2 | -4.4 | 49.3% | 50.5% | -1.26 |
| yesterday -10% or worse | last_12m | 787 | -48.8 | -46.6 | 45.6% | 54.4% | -2.84 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,452 | +33.7 | +11.2 | 50.9% | 5.0 |
| 3-day return -15% to -10% | full | 20,335 | +18.3 | +9.0 | 51.0% | 6.52 |
| 3-day return >= +15% | full | 11,465 | +1.0 | -3.3 | 49.4% | 0.26 |
| 3-day return <= -15% | last_24m | 2,137 | +10.7 | -7.0 | 49.1% | 0.95 |
| 3-day return -15% to -10% | last_24m | 5,178 | +21.5 | +0.0 | 49.9% | 3.61 |
| 3-day return >= +15% | last_24m | 2,689 | +12.1 | +6.7 | 51.2% | 1.6 |
| 3-day return <= -15% | last_12m | 971 | +26.4 | +11.1 | 50.9% | 1.89 |
| 3-day return -15% to -10% | last_12m | 2,791 | -10.0 | -14.8 | 47.4% | -1.45 |
| 3-day return >= +15% | last_12m | 1,586 | +22.2 | +20.8 | 52.8% | 2.2 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 231,302 | +2.0 | +2.6 | 50.4% | 4.24 |
| momentum bottom decile (20d) | full | 231,550 | +2.8 | +1.8 | 50.2% | 5.57 |
| momentum top decile (20d) | last_24m | 45,085 | +2.7 | +2.7 | 50.4% | 2.22 |
| momentum bottom decile (20d) | last_24m | 45,090 | +0.2 | +0.0 | 49.7% | 0.17 |
| momentum top decile (20d) | last_12m | 22,590 | +4.2 | +0.0 | 49.8% | 2.31 |
| momentum bottom decile (20d) | last_12m | 22,590 | -4.7 | -3.3 | 49.1% | -2.55 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,753 | 52.8% | +10.4 |
| 2017 | 197,552 | 51.4% | +2.6 |
| 2018 | 201,342 | 49.3% | -6.4 |
| 2019 | 205,292 | 52.6% | +6.7 |
| 2020 | 210,127 | 49.7% | +0.5 |
| 2021 | 216,286 | 50.2% | +0.7 |
| 2022 | 217,918 | 50.0% | +1.2 |
| 2023 | 219,246 | 51.6% | +6.1 |
| 2024 | 223,959 | 50.3% | -0.8 |
| 2025 | 223,518 | 51.0% | +4.2 |
| 2026 | 212,110 | 49.3% | -0.6 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,750 | +1.9 | +5.5 | 54.0% | 1.19 |
| SPY gap >= +0.5% | full | 434 | +8.5 | +22.3 | 59.9% | 1.71 |
| SPY gap <= -0.5% | full | 353 | +6.3 | +8.0 | 53.8% | 0.93 |
| SPY after 3 up days | full | 440 | +1.4 | +4.7 | 52.9% | 0.56 |
| SPY after a -1% day | full | 302 | +6.9 | +0.9 | 51.3% | 0.88 |
| SPY all sessions | last_24m | 501 | +0.6 | +4.5 | 52.1% | 0.14 |
| SPY gap >= +0.5% | last_24m | 81 | -10.0 | -5.6 | 46.9% | -0.95 |
| SPY gap <= -0.5% | last_24m | 70 | +20.5 | +3.3 | 52.9% | 1.02 |
| SPY after 3 up days | last_24m | 76 | +2.0 | +1.7 | 51.3% | 0.31 |
| SPY after a -1% day | last_24m | 60 | +31.3 | +6.0 | 56.7% | 1.35 |
| SPY all sessions | last_12m | 251 | -2.3 | +2.6 | 51.4% | -0.5 |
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
| 2026 | 236 | 51.7% | -2.0 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
