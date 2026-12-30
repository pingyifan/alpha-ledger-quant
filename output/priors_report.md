# Playbook priors, backtested on the full panel

903 tickers, 2016-01-04 to 2026-12-29, 2,371,533 stock-days (2,318,592 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.9 bps, t = 1.54, n = 64,253) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.9 bps/session for that side, clears 4 bps costs (t = 5.26, n = 13,089) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.9 bps/session for that side (t = -14.83, n = 60,793) |
| short a stock that gapped down 5%+ (continuation) | supported: +42.0 bps/session for that side, clears 4 bps costs (t = 8.1, n = 12,277) |
| fade a +5% gap (short) | goes the other way: -22.9 bps/session for that side (t = -5.26, n = 13,089) |
| fade a -5% gap (long) | goes the other way: -42.0 bps/session for that side (t = -8.1, n = 12,277) |
| day-two fade after a +10% day (short) | no reliable edge (mean -11.0 bps, t = -1.99, n = 7,811) |
| day-two bounce after a -10% day (long) | supported: +69.2 bps/session for that side, clears 4 bps costs (t = 9.02, n = 6,245) |
| oversold bounce after a -15% three-day drop (long) | supported: +34.0 bps/session for that side, clears 4 bps costs (t = 5.07, n = 8,509) |
| 20-day momentum top decile (long) | positive but inside costs (+2.1 bps vs 4 bps, t = 4.33, n = 232,756) |
| 20-day momentum bottom decile (short) | goes the other way: -2.9 bps/session for that side (t = -5.59, n = 232,998) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,277 | -42.0 | -36.5 | 46.5% | 53.3% | -8.1 |
| -5% < gap <= -2% | full | 60,793 | +19.9 | +18.7 | 52.5% | 47.1% | 14.83 |
| -2% < gap <= -1% | full | 150,611 | +9.7 | +13.2 | 52.8% | 46.8% | 16.08 |
| -1% < gap <= -0.3% | full | 427,094 | +3.0 | +8.0 | 52.2% | 47.3% | 11.26 |
| flat (|gap| < 0.3%) | full | 875,023 | -0.1 | +2.1 | 50.5% | 48.5% | -0.56 |
| +0.3% <= gap < +1% | full | 540,929 | +0.2 | +0.0 | 49.6% | 49.6% | 0.84 |
| +1% <= gap < +2% | full | 174,523 | +5.6 | +3.4 | 50.6% | 50.6% | 10.4 |
| +2% <= gap < +5% | full | 64,253 | +1.9 | -5.2 | 49.0% | 49.0% | 1.54 |
| gap >= +5% | full | 13,089 | +22.9 | -1.8 | 49.7% | 49.7% | 5.26 |
| gap <= -5% | last_24m | 2,922 | -19.0 | -28.7 | 47.6% | 52.3% | -1.89 |
| -5% < gap <= -2% | last_24m | 15,416 | +24.0 | +35.0 | 54.9% | 44.8% | 8.66 |
| -2% < gap <= -1% | last_24m | 35,629 | +21.5 | +21.4 | 54.6% | 45.1% | 16.29 |
| -1% < gap <= -0.3% | last_24m | 85,901 | +6.8 | +8.1 | 52.2% | 47.4% | 10.62 |
| flat (|gap| < 0.3%) | last_24m | 150,035 | +0.1 | +0.0 | 49.9% | 48.4% | 0.19 |
| +0.3% <= gap < +1% | last_24m | 100,597 | -2.9 | -4.8 | 48.4% | 48.4% | -5.15 |
| +1% <= gap < +2% | last_24m | 40,013 | -2.9 | -7.4 | 48.2% | 48.2% | -2.57 |
| +2% <= gap < +5% | last_24m | 16,354 | -25.3 | -26.9 | 45.7% | 45.7% | -10.26 |
| gap >= +5% | last_24m | 3,275 | -46.5 | -52.9 | 43.5% | 43.5% | -5.81 |
| gap <= -5% | last_12m | 1,510 | +20.4 | +6.5 | 50.6% | 49.3% | 1.53 |
| -5% < gap <= -2% | last_12m | 8,407 | +17.0 | +27.4 | 53.9% | 45.8% | 4.69 |
| -2% < gap <= -1% | last_12m | 20,302 | +5.8 | +13.7 | 52.8% | 46.9% | 3.53 |
| -1% < gap <= -0.3% | last_12m | 44,487 | +2.7 | +5.4 | 51.3% | 48.3% | 2.92 |
| flat (|gap| < 0.3%) | last_12m | 65,963 | -3.7 | -3.6 | 48.6% | 48.4% | -5.38 |
| +0.3% <= gap < +1% | last_12m | 49,521 | -7.4 | -9.8 | 47.1% | 47.1% | -8.98 |
| +1% <= gap < +2% | last_12m | 24,308 | -6.0 | -13.7 | 46.9% | 46.9% | -4.1 |
| +2% <= gap < +5% | last_12m | 9,738 | +5.8 | -2.6 | 49.4% | 49.4% | 1.92 |
| gap >= +5% | last_12m | 1,899 | -22.3 | -33.6 | 45.6% | 45.6% | -2.17 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,811 | -11.0 | -15.1 | 48.0% | 48.0% | -1.99 |
| yesterday +5% to +10% | full | 38,923 | +1.9 | +0.0 | 49.8% | 49.8% | 1.14 |
| yesterday -5% to -10% | full | 36,850 | +19.7 | +15.5 | 52.1% | 47.6% | 10.47 |
| yesterday -10% or worse | full | 6,245 | +69.2 | +41.5 | 53.8% | 45.8% | 9.02 |
| yesterday +10% or more | last_24m | 1,851 | -51.8 | -58.1 | 43.2% | 43.2% | -5.41 |
| yesterday +5% to +10% | last_24m | 9,518 | +14.8 | +9.1 | 51.4% | 51.4% | 4.55 |
| yesterday -5% to -10% | last_24m | 8,868 | +35.5 | +26.3 | 54.0% | 45.8% | 9.07 |
| yesterday -10% or worse | last_24m | 1,561 | -5.0 | -3.1 | 49.5% | 50.4% | -0.42 |
| yesterday +10% or more | last_12m | 953 | +7.2 | +0.0 | 50.0% | 50.0% | 0.51 |
| yesterday +5% to +10% | last_12m | 5,793 | +23.3 | +21.7 | 53.0% | 53.0% | 5.48 |
| yesterday -5% to -10% | last_12m | 5,132 | -3.4 | +0.0 | 49.8% | 50.0% | -0.7 |
| yesterday -10% or worse | last_12m | 778 | -44.1 | -35.7 | 46.4% | 53.6% | -2.53 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,509 | +34.0 | +11.1 | 50.8% | 5.07 |
| 3-day return -15% to -10% | full | 20,502 | +19.1 | +9.3 | 51.1% | 6.81 |
| 3-day return >= +15% | full | 11,667 | +0.7 | -3.3 | 49.4% | 0.18 |
| 3-day return <= -15% | last_24m | 2,123 | +9.7 | -7.4 | 49.0% | 0.85 |
| 3-day return -15% to -10% | last_24m | 5,174 | +21.8 | +0.0 | 49.8% | 3.67 |
| 3-day return >= +15% | last_24m | 2,768 | +13.6 | +8.6 | 51.4% | 1.84 |
| 3-day return <= -15% | last_12m | 965 | +27.9 | +10.4 | 50.8% | 1.99 |
| 3-day return -15% to -10% | last_12m | 2,832 | -7.4 | -13.9 | 47.6% | -1.08 |
| 3-day return >= +15% | last_12m | 1,658 | +22.7 | +18.9 | 52.7% | 2.34 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 232,756 | +2.1 | +2.5 | 50.4% | 4.33 |
| momentum bottom decile (20d) | full | 232,998 | +2.9 | +1.8 | 50.2% | 5.59 |
| momentum top decile (20d) | last_24m | 45,203 | +3.4 | +2.5 | 50.4% | 2.77 |
| momentum bottom decile (20d) | last_24m | 45,216 | +1.1 | +0.0 | 49.8% | 0.89 |
| momentum top decile (20d) | last_12m | 22,703 | +4.4 | +0.0 | 49.9% | 2.42 |
| momentum bottom decile (20d) | last_12m | 22,716 | -5.1 | -4.1 | 48.9% | -2.79 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,528 | 52.8% | +10.4 |
| 2017 | 197,506 | 51.4% | +2.6 |
| 2018 | 201,322 | 49.3% | -6.4 |
| 2019 | 205,394 | 52.6% | +6.6 |
| 2020 | 210,380 | 49.7% | +0.6 |
| 2021 | 216,578 | 50.2% | +0.6 |
| 2022 | 218,320 | 50.0% | +1.2 |
| 2023 | 219,746 | 51.6% | +6.2 |
| 2024 | 224,463 | 50.3% | -0.8 |
| 2025 | 224,018 | 51.0% | +4.3 |
| 2026 | 224,337 | 49.4% | -1.0 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,763 | +1.9 | +5.5 | 54.0% | 1.2 |
| SPY gap >= +0.5% | full | 437 | +8.5 | +22.3 | 60.0% | 1.71 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 442 | +1.4 | +4.4 | 52.9% | 0.56 |
| SPY after a -1% day | full | 305 | +6.5 | +1.0 | 51.5% | 0.84 |
| SPY all sessions | last_24m | 501 | +1.0 | +5.0 | 52.3% | 0.24 |
| SPY gap >= +0.5% | last_24m | 83 | -8.4 | -5.6 | 48.2% | -0.78 |
| SPY gap <= -0.5% | last_24m | 70 | +18.2 | +3.3 | 52.9% | 0.9 |
| SPY after 3 up days | last_24m | 76 | +2.1 | +1.0 | 51.3% | 0.33 |
| SPY after a -1% day | last_24m | 62 | +30.4 | +6.9 | 58.1% | 1.34 |
| SPY all sessions | last_12m | 251 | -2.0 | +2.6 | 51.8% | -0.42 |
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
| 2026 | 249 | 52.2% | -1.7 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
