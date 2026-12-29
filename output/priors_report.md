# Playbook priors, backtested on the full panel

901 tickers, 2016-01-04 to 2026-12-28, 2,365,106 stock-days (2,312,206 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.9 bps, t = 1.53, n = 64,131) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.9 bps/session for that side, clears 4 bps costs (t = 5.27, n = 13,069) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.9 bps/session for that side (t = -14.83, n = 60,669) |
| short a stock that gapped down 5%+ (continuation) | supported: +42.0 bps/session for that side, clears 4 bps costs (t = 8.09, n = 12,255) |
| fade a +5% gap (short) | goes the other way: -22.9 bps/session for that side (t = -5.27, n = 13,069) |
| fade a -5% gap (long) | goes the other way: -42.0 bps/session for that side (t = -8.09, n = 12,255) |
| day-two fade after a +10% day (short) | supported: +11.2 bps/session for that side, clears 4 bps costs (t = 2.02, n = 7,799) |
| day-two bounce after a -10% day (long) | supported: +68.9 bps/session for that side, clears 4 bps costs (t = 8.97, n = 6,238) |
| oversold bounce after a -15% three-day drop (long) | supported: +34.0 bps/session for that side, clears 4 bps costs (t = 5.06, n = 8,500) |
| 20-day momentum top decile (long) | positive but inside costs (+2.1 bps vs 4 bps, t = 4.33, n = 232,077) |
| 20-day momentum bottom decile (short) | goes the other way: -2.9 bps/session for that side (t = -5.68, n = 232,358) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,255 | -42.0 | -36.5 | 46.5% | 53.3% | -8.09 |
| -5% < gap <= -2% | full | 60,669 | +19.9 | +18.8 | 52.5% | 47.1% | 14.83 |
| -2% < gap <= -1% | full | 150,221 | +9.7 | +13.3 | 52.8% | 46.8% | 16.14 |
| -1% < gap <= -0.3% | full | 425,821 | +3.0 | +8.1 | 52.2% | 47.2% | 11.33 |
| flat (|gap| < 0.3%) | full | 872,283 | -0.1 | +2.1 | 50.5% | 48.5% | -0.61 |
| +0.3% <= gap < +1% | full | 539,580 | +0.2 | +0.0 | 49.6% | 49.6% | 0.84 |
| +1% <= gap < +2% | full | 174,177 | +5.6 | +3.3 | 50.5% | 50.5% | 10.3 |
| +2% <= gap < +5% | full | 64,131 | +1.9 | -5.3 | 49.0% | 49.0% | 1.53 |
| gap >= +5% | full | 13,069 | +22.9 | -1.7 | 49.7% | 49.7% | 5.27 |
| gap <= -5% | last_24m | 2,921 | -19.1 | -29.1 | 47.6% | 52.3% | -1.9 |
| -5% < gap <= -2% | last_24m | 15,386 | +24.2 | +35.3 | 54.9% | 44.8% | 8.71 |
| -2% < gap <= -1% | last_24m | 35,504 | +21.6 | +21.6 | 54.6% | 45.0% | 16.37 |
| -1% < gap <= -0.3% | last_24m | 85,445 | +6.9 | +8.2 | 52.2% | 47.4% | 10.73 |
| flat (|gap| < 0.3%) | last_24m | 149,154 | +0.1 | +0.0 | 49.9% | 48.4% | 0.3 |
| +0.3% <= gap < +1% | last_24m | 100,303 | -2.9 | -4.8 | 48.4% | 48.4% | -5.13 |
| +1% <= gap < +2% | last_24m | 39,939 | -2.9 | -7.4 | 48.2% | 48.2% | -2.6 |
| +2% <= gap < +5% | last_24m | 16,318 | -25.4 | -27.0 | 45.7% | 45.7% | -10.28 |
| gap >= +5% | last_24m | 3,270 | -46.3 | -52.5 | 43.6% | 43.6% | -5.78 |
| gap <= -5% | last_12m | 1,511 | +20.3 | +7.1 | 50.6% | 49.2% | 1.53 |
| -5% < gap <= -2% | last_12m | 8,396 | +17.3 | +27.5 | 53.9% | 45.7% | 4.76 |
| -2% < gap <= -1% | last_12m | 20,256 | +6.0 | +13.9 | 52.8% | 46.8% | 3.64 |
| -1% < gap <= -0.3% | last_12m | 44,330 | +2.8 | +5.5 | 51.4% | 48.3% | 3.05 |
| flat (|gap| < 0.3%) | last_12m | 65,827 | -3.8 | -4.0 | 48.5% | 48.4% | -5.53 |
| +0.3% <= gap < +1% | last_12m | 49,441 | -7.4 | -9.8 | 47.1% | 47.1% | -8.97 |
| +1% <= gap < +2% | last_12m | 24,260 | -6.1 | -13.7 | 46.9% | 46.9% | -4.15 |
| +2% <= gap < +5% | last_12m | 9,712 | +5.7 | -2.6 | 49.4% | 49.4% | 1.88 |
| gap >= +5% | last_12m | 1,897 | -22.2 | -33.6 | 45.6% | 45.6% | -2.16 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,799 | -11.2 | -16.0 | 47.9% | 47.9% | -2.02 |
| yesterday +5% to +10% | full | 38,862 | +1.8 | +0.0 | 49.7% | 49.7% | 1.13 |
| yesterday -5% to -10% | full | 36,788 | +19.8 | +15.4 | 52.0% | 47.6% | 10.46 |
| yesterday -10% or worse | full | 6,238 | +68.9 | +41.4 | 53.8% | 45.9% | 8.97 |
| yesterday +10% or more | last_24m | 1,850 | -51.8 | -58.1 | 43.2% | 43.2% | -5.4 |
| yesterday +5% to +10% | last_24m | 9,504 | +14.8 | +9.1 | 51.4% | 51.4% | 4.56 |
| yesterday -5% to -10% | last_24m | 8,859 | +35.5 | +26.4 | 54.1% | 45.7% | 9.07 |
| yesterday -10% or worse | last_24m | 1,561 | -5.0 | -3.1 | 49.5% | 50.4% | -0.42 |
| yesterday +10% or more | last_12m | 953 | +7.2 | +0.0 | 50.0% | 50.0% | 0.51 |
| yesterday +5% to +10% | last_12m | 5,783 | +23.4 | +21.8 | 52.9% | 52.9% | 5.49 |
| yesterday -5% to -10% | last_12m | 5,125 | -3.5 | +0.0 | 49.8% | 50.0% | -0.71 |
| yesterday -10% or worse | last_12m | 778 | -44.1 | -35.7 | 46.4% | 53.6% | -2.53 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,500 | +34.0 | +11.2 | 50.9% | 5.06 |
| 3-day return -15% to -10% | full | 20,475 | +19.2 | +9.2 | 51.1% | 6.84 |
| 3-day return >= +15% | full | 11,655 | +0.8 | -3.3 | 49.4% | 0.21 |
| 3-day return <= -15% | last_24m | 2,123 | +9.7 | -7.4 | 49.0% | 0.85 |
| 3-day return -15% to -10% | last_24m | 5,167 | +22.0 | +0.0 | 49.9% | 3.7 |
| 3-day return >= +15% | last_24m | 2,766 | +13.6 | +8.6 | 51.4% | 1.84 |
| 3-day return <= -15% | last_12m | 965 | +27.9 | +10.4 | 50.8% | 1.99 |
| 3-day return -15% to -10% | last_12m | 2,828 | -7.3 | -13.7 | 47.6% | -1.08 |
| 3-day return >= +15% | last_12m | 1,656 | +22.8 | +18.9 | 52.7% | 2.34 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 232,077 | +2.1 | +2.5 | 50.4% | 4.33 |
| momentum bottom decile (20d) | full | 232,358 | +2.9 | +1.9 | 50.2% | 5.68 |
| momentum top decile (20d) | last_24m | 44,996 | +3.4 | +2.6 | 50.4% | 2.79 |
| momentum bottom decile (20d) | last_24m | 45,019 | +1.2 | +0.0 | 49.9% | 0.96 |
| momentum top decile (20d) | last_12m | 22,590 | +4.5 | +0.0 | 49.9% | 2.49 |
| momentum bottom decile (20d) | last_12m | 22,609 | -5.0 | -3.6 | 49.0% | -2.71 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,064 | 52.8% | +10.4 |
| 2017 | 197,004 | 51.4% | +2.6 |
| 2018 | 200,820 | 49.3% | -6.5 |
| 2019 | 204,890 | 52.6% | +6.6 |
| 2020 | 209,874 | 49.7% | +0.6 |
| 2021 | 216,074 | 50.2% | +0.6 |
| 2022 | 217,818 | 50.0% | +1.2 |
| 2023 | 219,246 | 51.6% | +6.1 |
| 2024 | 223,959 | 50.3% | -0.8 |
| 2025 | 223,518 | 51.0% | +4.3 |
| 2026 | 222,939 | 49.4% | -1.0 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,762 | +1.9 | +5.5 | 54.0% | 1.2 |
| SPY gap >= +0.5% | full | 437 | +8.5 | +22.3 | 60.0% | 1.71 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 442 | +1.4 | +4.4 | 52.9% | 0.56 |
| SPY after a -1% day | full | 305 | +6.5 | +1.0 | 51.5% | 0.84 |
| SPY all sessions | last_24m | 500 | +1.0 | +5.2 | 52.4% | 0.25 |
| SPY gap >= +0.5% | last_24m | 83 | -8.4 | -5.6 | 48.2% | -0.78 |
| SPY gap <= -0.5% | last_24m | 70 | +18.2 | +3.3 | 52.9% | 0.9 |
| SPY after 3 up days | last_24m | 76 | +2.1 | +1.0 | 51.3% | 0.33 |
| SPY after a -1% day | last_24m | 62 | +30.4 | +6.9 | 58.1% | 1.34 |
| SPY all sessions | last_12m | 251 | -1.9 | +4.5 | 52.2% | -0.4 |
| SPY gap >= +0.5% | last_12m | 45 | -0.7 | -5.6 | 46.7% | -0.06 |
| SPY gap <= -0.5% | last_12m | 35 | -0.4 | -2.6 | 48.6% | -0.03 |
| SPY after 3 up days | last_12m | 30 | +0.6 | +4.7 | 53.3% | 0.07 |
| SPY after a -1% day | last_12m | 30 | -14.5 | -11.7 | 46.7% | -0.77 |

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
| 2026 | 248 | 52.4% | -1.6 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
