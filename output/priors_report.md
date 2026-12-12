# Playbook priors, backtested on the full panel

901 tickers, 2016-01-04 to 2026-12-11, 2,360,248 stock-days (2,307,785 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.7 bps, t = 1.39, n = 63,879) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.1 bps/session for that side, clears 4 bps costs (t = 5.08, n = 12,990) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.4 bps/session for that side (t = -14.47, n = 60,523) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.3 bps/session for that side, clears 4 bps costs (t = 8.34, n = 12,222) |
| fade a +5% gap (short) | goes the other way: -22.1 bps/session for that side (t = -5.08, n = 12,990) |
| fade a -5% gap (long) | goes the other way: -43.3 bps/session for that side (t = -8.34, n = 12,222) |
| day-two fade after a +10% day (short) | supported: +11.8 bps/session for that side, clears 4 bps costs (t = 2.12, n = 7,724) |
| day-two bounce after a -10% day (long) | supported: +69.4 bps/session for that side, clears 4 bps costs (t = 9.01, n = 6,211) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.4 bps/session for that side, clears 4 bps costs (t = 4.96, n = 8,457) |
| 20-day momentum top decile (long) | positive but inside costs (+1.9 bps vs 4 bps, t = 4.01, n = 231,627) |
| 20-day momentum bottom decile (short) | goes the other way: -2.7 bps/session for that side (t = -5.32, n = 231,919) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,222 | -43.3 | -38.1 | 46.3% | 53.4% | -8.34 |
| -5% < gap <= -2% | full | 60,523 | +19.4 | +18.1 | 52.4% | 47.2% | 14.47 |
| -2% < gap <= -1% | full | 149,826 | +9.2 | +12.8 | 52.6% | 46.9% | 15.25 |
| -1% < gap <= -0.3% | full | 425,305 | +2.8 | +7.8 | 52.1% | 47.3% | 10.52 |
| flat (|gap| < 0.3%) | full | 871,660 | -0.1 | +2.1 | 50.5% | 48.5% | -0.73 |
| +0.3% <= gap < +1% | full | 537,865 | +0.3 | +0.0 | 49.6% | 49.6% | 1.36 |
| +1% <= gap < +2% | full | 173,515 | +6.0 | +3.6 | 50.6% | 50.6% | 11.07 |
| +2% <= gap < +5% | full | 63,879 | +1.7 | -5.4 | 49.0% | 49.0% | 1.39 |
| gap >= +5% | full | 12,990 | +22.1 | -2.5 | 49.6% | 49.6% | 5.08 |
| gap <= -5% | last_24m | 2,900 | -19.9 | -29.8 | 47.6% | 52.3% | -1.97 |
| -5% < gap <= -2% | last_24m | 15,318 | +23.0 | +34.1 | 54.7% | 45.0% | 8.26 |
| -2% < gap <= -1% | last_24m | 35,517 | +20.4 | +19.9 | 54.3% | 45.4% | 15.44 |
| -1% < gap <= -0.3% | last_24m | 87,824 | +6.4 | +8.0 | 52.1% | 47.5% | 10.19 |
| flat (|gap| < 0.3%) | last_24m | 150,051 | -0.8 | +0.0 | 49.8% | 48.4% | -1.96 |
| +0.3% <= gap < +1% | last_24m | 98,871 | -3.5 | -5.3 | 48.2% | 48.2% | -6.11 |
| +1% <= gap < +2% | last_24m | 39,563 | -3.2 | -7.7 | 48.2% | 48.2% | -2.84 |
| +2% <= gap < +5% | last_24m | 16,260 | -27.5 | -29.4 | 45.3% | 45.3% | -11.1 |
| gap >= +5% | last_24m | 3,217 | -50.4 | -58.6 | 42.9% | 42.9% | -6.22 |
| gap <= -5% | last_12m | 1,488 | +19.6 | +7.3 | 50.7% | 49.2% | 1.45 |
| -5% < gap <= -2% | last_12m | 8,295 | +13.9 | +25.0 | 53.4% | 46.2% | 3.79 |
| -2% < gap <= -1% | last_12m | 19,863 | +2.6 | +10.7 | 52.0% | 47.6% | 1.56 |
| -1% < gap <= -0.3% | last_12m | 44,329 | +1.1 | +4.1 | 50.9% | 48.7% | 1.18 |
| flat (|gap| < 0.3%) | last_12m | 67,419 | -4.7 | -4.5 | 48.3% | 48.2% | -6.99 |
| +0.3% <= gap < +1% | last_12m | 48,769 | -7.9 | -11.4 | 46.7% | 46.7% | -9.41 |
| +1% <= gap < +2% | last_12m | 24,084 | -5.5 | -13.9 | 46.8% | 46.8% | -3.74 |
| +2% <= gap < +5% | last_12m | 9,714 | +1.8 | -8.3 | 48.6% | 48.6% | 0.58 |
| gap >= +5% | last_12m | 1,859 | -28.9 | -38.5 | 44.5% | 44.5% | -2.78 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,724 | -11.8 | -16.3 | 47.9% | 47.9% | -2.12 |
| yesterday +5% to +10% | full | 38,577 | +1.0 | -0.4 | 49.6% | 49.6% | 0.6 |
| yesterday -5% to -10% | full | 36,665 | +19.4 | +15.5 | 52.1% | 47.6% | 10.31 |
| yesterday -10% or worse | full | 6,211 | +69.4 | +41.4 | 53.8% | 45.9% | 9.01 |
| yesterday +10% or more | last_24m | 1,827 | -54.7 | -59.4 | 42.8% | 42.8% | -5.67 |
| yesterday +5% to +10% | last_24m | 9,387 | +12.6 | +6.1 | 50.9% | 50.9% | 3.84 |
| yesterday -5% to -10% | last_24m | 8,970 | +31.8 | +22.8 | 53.6% | 46.2% | 8.18 |
| yesterday -10% or worse | last_24m | 1,566 | -7.4 | -4.1 | 49.2% | 50.7% | -0.63 |
| yesterday +10% or more | last_12m | 930 | +2.5 | -4.3 | 49.4% | 49.4% | 0.17 |
| yesterday +5% to +10% | last_12m | 5,680 | +20.3 | +16.6 | 52.3% | 52.3% | 4.72 |
| yesterday -5% to -10% | last_12m | 5,153 | -5.7 | -2.4 | 49.5% | 50.3% | -1.18 |
| yesterday -10% or worse | last_12m | 788 | -50.6 | -47.5 | 45.6% | 54.4% | -2.94 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,457 | +33.4 | +10.9 | 50.8% | 4.96 |
| 3-day return -15% to -10% | full | 20,347 | +18.3 | +9.0 | 51.0% | 6.51 |
| 3-day return >= +15% | full | 11,473 | +0.9 | -3.3 | 49.4% | 0.23 |
| 3-day return <= -15% | last_24m | 2,135 | +10.3 | -7.0 | 49.1% | 0.91 |
| 3-day return -15% to -10% | last_24m | 5,179 | +21.2 | +0.0 | 49.8% | 3.56 |
| 3-day return >= +15% | last_24m | 2,691 | +12.2 | +6.7 | 51.1% | 1.6 |
| 3-day return <= -15% | last_12m | 972 | +24.0 | +8.0 | 50.6% | 1.71 |
| 3-day return -15% to -10% | last_12m | 2,794 | -11.0 | -15.8 | 47.2% | -1.59 |
| 3-day return >= +15% | last_12m | 1,588 | +21.4 | +18.9 | 52.6% | 2.12 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 231,627 | +1.9 | +2.5 | 50.4% | 4.01 |
| momentum bottom decile (20d) | full | 231,919 | +2.7 | +1.7 | 50.2% | 5.32 |
| momentum top decile (20d) | last_24m | 45,090 | +2.4 | +2.4 | 50.4% | 1.96 |
| momentum bottom decile (20d) | last_24m | 45,181 | -0.1 | -0.4 | 49.6% | -0.09 |
| momentum top decile (20d) | last_12m | 22,590 | +1.8 | -2.0 | 49.4% | 1.01 |
| momentum bottom decile (20d) | last_12m | 22,681 | -6.5 | -5.3 | 48.8% | -3.57 |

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
| 2026 | 214,146 | 49.2% | -1.5 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,752 | +1.9 | +5.5 | 54.0% | 1.15 |
| SPY gap >= +0.5% | full | 434 | +8.5 | +22.3 | 59.9% | 1.71 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 440 | +1.4 | +4.7 | 52.9% | 0.56 |
| SPY after a -1% day | full | 303 | +7.0 | +1.0 | 51.5% | 0.89 |
| SPY all sessions | last_24m | 501 | +0.3 | +4.5 | 52.1% | 0.07 |
| SPY gap >= +0.5% | last_24m | 81 | -10.0 | -5.6 | 46.9% | -0.95 |
| SPY gap <= -0.5% | last_24m | 71 | +17.4 | +0.9 | 52.1% | 0.87 |
| SPY after 3 up days | last_24m | 76 | +2.0 | +1.7 | 51.3% | 0.31 |
| SPY after a -1% day | last_24m | 61 | +31.4 | +6.4 | 57.4% | 1.37 |
| SPY all sessions | last_12m | 251 | -3.5 | +0.9 | 51.0% | -0.75 |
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
| 2026 | 238 | 51.7% | -2.7 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
