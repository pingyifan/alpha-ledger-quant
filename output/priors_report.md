# Playbook priors, backtested on the full panel

901 tickers, 2016-01-04 to 2026-11-30, 2,351,956 stock-days (2,300,687 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.6 bps, t = 1.27, n = 63,550) |
| long a stock that gapped up 5%+ (continuation) | supported: +21.7 bps/session for that side, clears 4 bps costs (t = 4.99, n = 12,931) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -20.0 bps/session for that side (t = -14.83, n = 59,995) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.2 bps/session for that side, clears 4 bps costs (t = 8.27, n = 12,118) |
| fade a +5% gap (short) | goes the other way: -21.7 bps/session for that side (t = -4.99, n = 12,931) |
| fade a -5% gap (long) | goes the other way: -43.2 bps/session for that side (t = -8.27, n = 12,118) |
| day-two fade after a +10% day (short) | supported: +12.6 bps/session for that side, clears 4 bps costs (t = 2.28, n = 7,673) |
| day-two bounce after a -10% day (long) | supported: +70.5 bps/session for that side, clears 4 bps costs (t = 9.12, n = 6,185) |
| oversold bounce after a -15% three-day drop (long) | supported: +34.1 bps/session for that side, clears 4 bps costs (t = 5.04, n = 8,427) |
| 20-day momentum top decile (long) | positive but inside costs (+2.0 bps vs 4 bps, t = 4.27, n = 230,871) |
| 20-day momentum bottom decile (short) | goes the other way: -2.7 bps/session for that side (t = -5.2, n = 231,180) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,118 | -43.2 | -37.3 | 46.4% | 53.3% | -8.27 |
| -5% < gap <= -2% | full | 59,995 | +20.0 | +18.6 | 52.5% | 47.1% | 14.83 |
| -2% < gap <= -1% | full | 148,723 | +9.7 | +13.2 | 52.8% | 46.8% | 16.16 |
| -1% < gap <= -0.3% | full | 423,758 | +2.8 | +7.9 | 52.1% | 47.3% | 10.61 |
| flat (|gap| < 0.3%) | full | 870,518 | -0.1 | +2.1 | 50.5% | 48.5% | -0.42 |
| +0.3% <= gap < +1% | full | 536,504 | +0.3 | +0.0 | 49.6% | 49.6% | 1.5 |
| +1% <= gap < +2% | full | 172,590 | +6.1 | +3.8 | 50.7% | 50.7% | 11.22 |
| +2% <= gap < +5% | full | 63,550 | +1.6 | -5.4 | 49.0% | 49.0% | 1.27 |
| gap >= +5% | full | 12,931 | +21.7 | -2.4 | 49.7% | 49.7% | 4.99 |
| gap <= -5% | last_24m | 2,835 | -18.8 | -25.9 | 48.0% | 51.8% | -1.82 |
| -5% < gap <= -2% | last_24m | 14,933 | +25.0 | +35.7 | 55.0% | 44.8% | 8.79 |
| -2% < gap <= -1% | last_24m | 34,705 | +22.9 | +22.0 | 54.8% | 44.9% | 17.12 |
| -1% < gap <= -0.3% | last_24m | 87,283 | +6.1 | +7.6 | 52.0% | 47.5% | 9.65 |
| flat (|gap| < 0.3%) | last_24m | 151,337 | -1.6 | -0.6 | 49.5% | 48.3% | -3.71 |
| +0.3% <= gap < +1% | last_24m | 99,139 | -4.1 | -6.1 | 48.0% | 48.0% | -7.12 |
| +1% <= gap < +2% | last_24m | 39,260 | -3.6 | -7.7 | 48.2% | 48.2% | -3.11 |
| +2% <= gap < +5% | last_24m | 16,166 | -28.9 | -30.0 | 45.2% | 45.2% | -11.66 |
| gap >= +5% | last_24m | 3,209 | -52.1 | -57.7 | 42.9% | 42.9% | -6.41 |
| gap <= -5% | last_12m | 1,424 | +27.1 | +16.0 | 52.0% | 47.9% | 1.93 |
| -5% < gap <= -2% | last_12m | 7,932 | +17.3 | +28.3 | 53.9% | 45.7% | 4.56 |
| -2% < gap <= -1% | last_12m | 19,290 | +7.9 | +14.9 | 53.1% | 46.5% | 4.68 |
| -1% < gap <= -0.3% | last_12m | 44,251 | +2.5 | +4.9 | 51.2% | 48.5% | 2.74 |
| flat (|gap| < 0.3%) | last_12m | 69,282 | -3.0 | -3.3 | 48.7% | 48.2% | -4.51 |
| +0.3% <= gap < +1% | last_12m | 48,754 | -6.3 | -10.5 | 46.9% | 46.9% | -7.56 |
| +1% <= gap < +2% | last_12m | 23,522 | -5.1 | -13.0 | 47.0% | 47.0% | -3.38 |
| +2% <= gap < +5% | last_12m | 9,553 | +0.3 | -9.5 | 48.5% | 48.5% | 0.1 |
| gap >= +5% | last_12m | 1,847 | -29.5 | -38.0 | 44.6% | 44.6% | -2.82 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,673 | -12.6 | -16.8 | 47.8% | 47.8% | -2.28 |
| yesterday +5% to +10% | full | 38,297 | +0.6 | -1.2 | 49.5% | 49.5% | 0.37 |
| yesterday -5% to -10% | full | 36,246 | +19.8 | +15.8 | 52.1% | 47.5% | 10.44 |
| yesterday -10% or worse | full | 6,185 | +70.5 | +42.3 | 53.9% | 45.8% | 9.12 |
| yesterday +10% or more | last_24m | 1,818 | -59.9 | -64.3 | 42.5% | 42.5% | -6.18 |
| yesterday +5% to +10% | last_24m | 9,257 | +10.7 | +4.4 | 50.6% | 50.6% | 3.23 |
| yesterday -5% to -10% | last_24m | 8,745 | +31.9 | +22.7 | 53.4% | 46.4% | 8.02 |
| yesterday -10% or worse | last_24m | 1,565 | -7.8 | -5.7 | 48.9% | 50.9% | -0.66 |
| yesterday +10% or more | last_12m | 919 | +0.6 | -1.9 | 49.5% | 49.5% | 0.04 |
| yesterday +5% to +10% | last_12m | 5,616 | +20.8 | +16.7 | 52.3% | 52.3% | 4.78 |
| yesterday -5% to -10% | last_12m | 4,883 | -5.9 | -3.7 | 49.4% | 50.4% | -1.17 |
| yesterday -10% or worse | last_12m | 783 | -47.7 | -45.8 | 45.6% | 54.4% | -2.76 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,427 | +34.1 | +11.3 | 50.9% | 5.04 |
| 3-day return -15% to -10% | full | 20,210 | +17.9 | +8.9 | 51.0% | 6.36 |
| 3-day return >= +15% | full | 11,341 | +0.6 | -4.1 | 49.3% | 0.15 |
| 3-day return <= -15% | last_24m | 2,138 | +11.5 | -7.0 | 49.1% | 1.01 |
| 3-day return -15% to -10% | last_24m | 5,125 | +18.4 | -3.4 | 49.4% | 3.08 |
| 3-day return >= +15% | last_24m | 2,625 | +8.9 | +4.7 | 50.6% | 1.16 |
| 3-day return <= -15% | last_12m | 970 | +24.4 | +9.5 | 50.7% | 1.74 |
| 3-day return -15% to -10% | last_12m | 2,722 | -16.2 | -19.8 | 46.6% | -2.33 |
| 3-day return >= +15% | last_12m | 1,532 | +20.7 | +13.1 | 52.3% | 2.0 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 230,871 | +2.0 | +2.6 | 50.4% | 4.27 |
| momentum bottom decile (20d) | full | 231,180 | +2.7 | +1.7 | 50.2% | 5.2 |
| momentum top decile (20d) | last_24m | 45,000 | +2.0 | +2.0 | 50.3% | 1.62 |
| momentum bottom decile (20d) | last_24m | 45,095 | -0.9 | -1.4 | 49.5% | -0.7 |
| momentum top decile (20d) | last_12m | 22,590 | +4.3 | +0.0 | 49.8% | 2.37 |
| momentum bottom decile (20d) | last_12m | 22,685 | -5.1 | -3.3 | 49.0% | -2.83 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,753 | 52.8% | +10.4 |
| 2017 | 197,549 | 51.4% | +2.6 |
| 2018 | 201,342 | 49.4% | -6.4 |
| 2019 | 205,494 | 52.7% | +6.7 |
| 2020 | 210,532 | 49.7% | +0.6 |
| 2021 | 216,688 | 50.2% | +0.7 |
| 2022 | 218,418 | 50.0% | +1.2 |
| 2023 | 219,501 | 51.5% | +6.0 |
| 2024 | 224,315 | 50.3% | -0.9 |
| 2025 | 224,018 | 51.0% | +4.2 |
| 2026 | 206,077 | 49.4% | -0.8 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,743 | +1.9 | +5.3 | 53.9% | 1.18 |
| SPY gap >= +0.5% | full | 434 | +8.5 | +22.3 | 59.9% | 1.71 |
| SPY gap <= -0.5% | full | 351 | +6.4 | +8.0 | 53.8% | 0.93 |
| SPY after 3 up days | full | 439 | +1.4 | +4.5 | 52.8% | 0.55 |
| SPY after a -1% day | full | 301 | +7.1 | +1.0 | 51.5% | 0.9 |
| SPY all sessions | last_24m | 500 | +0.4 | +3.9 | 52.0% | 0.1 |
| SPY gap >= +0.5% | last_24m | 81 | -10.0 | -5.6 | 46.9% | -0.95 |
| SPY gap <= -0.5% | last_24m | 68 | +21.1 | +3.3 | 52.9% | 1.03 |
| SPY after 3 up days | last_24m | 77 | +2.0 | +0.1 | 50.6% | 0.32 |
| SPY after a -1% day | last_24m | 59 | +32.7 | +6.4 | 57.6% | 1.39 |
| SPY all sessions | last_12m | 251 | -2.5 | +0.9 | 50.6% | -0.55 |
| SPY gap >= +0.5% | last_12m | 44 | -3.3 | -8.5 | 43.2% | -0.28 |
| SPY gap <= -0.5% | last_12m | 33 | +6.3 | +0.5 | 51.5% | 0.45 |
| SPY after 3 up days | last_12m | 33 | +2.4 | +7.4 | 54.5% | 0.28 |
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
| 2026 | 229 | 51.1% | -2.4 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
