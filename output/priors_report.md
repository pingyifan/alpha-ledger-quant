# Playbook priors, backtested on the full panel

899 tickers, 2016-01-04 to 2026-12-03, 2,350,498 stock-days (2,299,269 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.9 bps, t = 1.54, n = 63,506) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.0 bps/session for that side, clears 4 bps costs (t = 5.06, n = 12,926) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -20.2 bps/session for that side (t = -15.03, n = 60,015) |
| short a stock that gapped down 5%+ (continuation) | supported: +42.7 bps/session for that side, clears 4 bps costs (t = 8.18, n = 12,112) |
| fade a +5% gap (short) | goes the other way: -22.0 bps/session for that side (t = -5.06, n = 12,926) |
| fade a -5% gap (long) | goes the other way: -42.7 bps/session for that side (t = -8.18, n = 12,112) |
| day-two fade after a +10% day (short) | supported: +12.0 bps/session for that side, clears 4 bps costs (t = 2.15, n = 7,668) |
| day-two bounce after a -10% day (long) | supported: +70.3 bps/session for that side, clears 4 bps costs (t = 9.09, n = 6,175) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.9 bps/session for that side, clears 4 bps costs (t = 5.01, n = 8,407) |
| 20-day momentum top decile (long) | positive but inside costs (+2.1 bps vs 4 bps, t = 4.38, n = 230,796) |
| 20-day momentum bottom decile (short) | goes the other way: -2.8 bps/session for that side (t = -5.53, n = 231,068) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,112 | -42.7 | -36.7 | 46.5% | 53.3% | -8.18 |
| -5% < gap <= -2% | full | 60,015 | +20.2 | +19.1 | 52.6% | 47.0% | 15.03 |
| -2% < gap <= -1% | full | 148,750 | +9.9 | +13.4 | 52.8% | 46.7% | 16.44 |
| -1% < gap <= -0.3% | full | 423,588 | +2.9 | +7.9 | 52.1% | 47.3% | 10.84 |
| flat (|gap| < 0.3%) | full | 869,823 | -0.1 | +2.1 | 50.5% | 48.5% | -0.32 |
| +0.3% <= gap < +1% | full | 536,155 | +0.4 | +0.0 | 49.6% | 49.6% | 1.62 |
| +1% <= gap < +2% | full | 172,394 | +6.2 | +3.9 | 50.7% | 50.7% | 11.43 |
| +2% <= gap < +5% | full | 63,506 | +1.9 | -5.2 | 49.0% | 49.0% | 1.54 |
| gap >= +5% | full | 12,926 | +22.0 | -2.4 | 49.7% | 49.7% | 5.06 |
| gap <= -5% | last_24m | 2,838 | -17.7 | -25.8 | 48.1% | 51.8% | -1.71 |
| -5% < gap <= -2% | last_24m | 15,034 | +25.8 | +37.7 | 55.3% | 44.5% | 9.17 |
| -2% < gap <= -1% | last_24m | 34,912 | +23.3 | +22.6 | 54.9% | 44.8% | 17.48 |
| -1% < gap <= -0.3% | last_24m | 87,366 | +6.4 | +7.9 | 52.1% | 47.5% | 10.1 |
| flat (|gap| < 0.3%) | last_24m | 150,878 | -1.2 | +0.0 | 49.6% | 48.3% | -2.9 |
| +0.3% <= gap < +1% | last_24m | 99,020 | -3.7 | -5.5 | 48.1% | 48.1% | -6.42 |
| +1% <= gap < +2% | last_24m | 39,303 | -2.9 | -7.2 | 48.3% | 48.3% | -2.52 |
| +2% <= gap < +5% | last_24m | 16,210 | -27.5 | -29.2 | 45.4% | 45.4% | -11.09 |
| gap >= +5% | last_24m | 3,209 | -51.3 | -57.7 | 42.9% | 42.9% | -6.31 |
| gap <= -5% | last_12m | 1,426 | +27.3 | +16.0 | 52.0% | 47.9% | 1.96 |
| -5% < gap <= -2% | last_12m | 8,030 | +19.4 | +30.9 | 54.5% | 45.2% | 5.18 |
| -2% < gap <= -1% | last_12m | 19,388 | +8.5 | +15.8 | 53.2% | 46.4% | 4.99 |
| -1% < gap <= -0.3% | last_12m | 44,155 | +2.8 | +5.4 | 51.3% | 48.3% | 3.12 |
| flat (|gap| < 0.3%) | last_12m | 68,748 | -2.9 | -3.1 | 48.8% | 48.2% | -4.32 |
| +0.3% <= gap < +1% | last_12m | 48,563 | -6.1 | -10.0 | 47.0% | 47.0% | -7.32 |
| +1% <= gap < +2% | last_12m | 23,582 | -4.2 | -12.2 | 47.2% | 47.2% | -2.81 |
| +2% <= gap < +5% | last_12m | 9,605 | +2.3 | -7.6 | 48.8% | 48.8% | 0.76 |
| gap >= +5% | last_12m | 1,852 | -27.5 | -37.6 | 44.6% | 44.6% | -2.63 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,668 | -12.0 | -16.2 | 47.9% | 47.9% | -2.15 |
| yesterday +5% to +10% | full | 38,291 | +1.1 | +0.0 | 49.6% | 49.6% | 0.7 |
| yesterday -5% to -10% | full | 36,170 | +19.8 | +15.7 | 52.1% | 47.5% | 10.44 |
| yesterday -10% or worse | full | 6,175 | +70.3 | +42.1 | 53.9% | 45.8% | 9.09 |
| yesterday +10% or more | last_24m | 1,817 | -56.6 | -60.0 | 42.8% | 42.8% | -5.83 |
| yesterday +5% to +10% | last_24m | 9,309 | +12.5 | +5.9 | 50.9% | 50.9% | 3.79 |
| yesterday -5% to -10% | last_24m | 8,732 | +31.6 | +22.3 | 53.4% | 46.4% | 7.95 |
| yesterday -10% or worse | last_24m | 1,560 | -7.5 | -5.1 | 48.9% | 50.9% | -0.64 |
| yesterday +10% or more | last_12m | 922 | +4.4 | +2.7 | 50.1% | 50.1% | 0.31 |
| yesterday +5% to +10% | last_12m | 5,676 | +22.8 | +20.2 | 52.8% | 52.8% | 5.32 |
| yesterday -5% to -10% | last_12m | 4,878 | -5.8 | -3.8 | 49.3% | 50.4% | -1.15 |
| yesterday -10% or worse | last_12m | 780 | -47.0 | -46.2 | 45.6% | 54.4% | -2.72 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,407 | +33.9 | +11.5 | 50.9% | 5.01 |
| 3-day return -15% to -10% | full | 20,163 | +18.1 | +9.0 | 51.0% | 6.41 |
| 3-day return >= +15% | full | 11,376 | +1.3 | -3.1 | 49.4% | 0.33 |
| 3-day return <= -15% | last_24m | 2,127 | +10.6 | -7.3 | 49.0% | 0.94 |
| 3-day return -15% to -10% | last_24m | 5,110 | +18.8 | -2.9 | 49.5% | 3.13 |
| 3-day return >= +15% | last_24m | 2,664 | +13.0 | +6.9 | 51.3% | 1.71 |
| 3-day return <= -15% | last_12m | 963 | +26.3 | +10.4 | 50.8% | 1.87 |
| 3-day return -15% to -10% | last_12m | 2,721 | -15.8 | -19.5 | 46.7% | -2.26 |
| 3-day return >= +15% | last_12m | 1,574 | +24.9 | +21.5 | 53.2% | 2.46 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 230,796 | +2.1 | +2.7 | 50.4% | 4.38 |
| momentum bottom decile (20d) | full | 231,068 | +2.8 | +1.8 | 50.2% | 5.53 |
| momentum top decile (20d) | last_24m | 45,085 | +2.4 | +2.6 | 50.4% | 1.96 |
| momentum bottom decile (20d) | last_24m | 45,090 | -0.1 | -0.7 | 49.6% | -0.07 |
| momentum top decile (20d) | last_12m | 22,590 | +4.7 | +0.0 | 50.0% | 2.61 |
| momentum bottom decile (20d) | last_12m | 22,590 | -4.3 | -2.7 | 49.1% | -2.38 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,521 | 52.8% | +10.4 |
| 2017 | 197,298 | 51.4% | +2.6 |
| 2018 | 201,091 | 49.4% | -6.4 |
| 2019 | 205,242 | 52.6% | +6.7 |
| 2020 | 210,279 | 49.7% | +0.6 |
| 2021 | 216,286 | 50.2% | +0.7 |
| 2022 | 217,916 | 50.0% | +1.2 |
| 2023 | 219,001 | 51.6% | +6.0 |
| 2024 | 223,811 | 50.3% | -0.8 |
| 2025 | 223,518 | 51.0% | +4.2 |
| 2026 | 208,306 | 49.5% | -0.1 |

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
