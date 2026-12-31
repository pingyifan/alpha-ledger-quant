# Playbook priors, backtested on the full panel

902 tickers, 2016-01-04 to 2026-12-30, 2,369,672 stock-days (2,316,753 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.9 bps, t = 1.54, n = 64,204) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.9 bps/session for that side, clears 4 bps costs (t = 5.27, n = 13,082) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.9 bps/session for that side (t = -14.86, n = 60,734) |
| short a stock that gapped down 5%+ (continuation) | supported: +41.9 bps/session for that side, clears 4 bps costs (t = 8.1, n = 12,270) |
| fade a +5% gap (short) | goes the other way: -22.9 bps/session for that side (t = -5.27, n = 13,082) |
| fade a -5% gap (long) | goes the other way: -41.9 bps/session for that side (t = -8.1, n = 12,270) |
| day-two fade after a +10% day (short) | no reliable edge (mean -11.0 bps, t = -1.99, n = 7,806) |
| day-two bounce after a -10% day (long) | supported: +68.9 bps/session for that side, clears 4 bps costs (t = 8.98, n = 6,240) |
| oversold bounce after a -15% three-day drop (long) | supported: +34.1 bps/session for that side, clears 4 bps costs (t = 5.07, n = 8,505) |
| 20-day momentum top decile (long) | positive but inside costs (+2.1 bps vs 4 bps, t = 4.36, n = 232,538) |
| 20-day momentum bottom decile (short) | goes the other way: -2.8 bps/session for that side (t = -5.49, n = 232,850) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,270 | -41.9 | -36.4 | 46.5% | 53.2% | -8.1 |
| -5% < gap <= -2% | full | 60,734 | +19.9 | +18.7 | 52.5% | 47.1% | 14.86 |
| -2% < gap <= -1% | full | 150,463 | +9.7 | +13.2 | 52.8% | 46.8% | 16.06 |
| -1% < gap <= -0.3% | full | 426,753 | +3.0 | +8.0 | 52.2% | 47.3% | 11.1 |
| flat (|gap| < 0.3%) | full | 874,560 | -0.2 | +2.0 | 50.5% | 48.5% | -1.01 |
| +0.3% <= gap < +1% | full | 540,322 | +0.2 | +0.0 | 49.6% | 49.6% | 0.82 |
| +1% <= gap < +2% | full | 174,365 | +5.6 | +3.4 | 50.6% | 50.6% | 10.37 |
| +2% <= gap < +5% | full | 64,204 | +1.9 | -5.2 | 49.0% | 49.0% | 1.54 |
| gap >= +5% | full | 13,082 | +22.9 | -1.7 | 49.7% | 49.7% | 5.27 |
| gap <= -5% | last_24m | 2,921 | -19.0 | -28.4 | 47.6% | 52.2% | -1.89 |
| -5% < gap <= -2% | last_24m | 15,374 | +24.1 | +35.0 | 54.9% | 44.8% | 8.67 |
| -2% < gap <= -1% | last_24m | 35,301 | +21.5 | +21.6 | 54.5% | 45.1% | 16.21 |
| -1% < gap <= -0.3% | last_24m | 85,538 | +6.7 | +8.1 | 52.2% | 47.4% | 10.46 |
| flat (|gap| < 0.3%) | last_24m | 150,384 | -0.3 | +0.0 | 49.8% | 48.4% | -0.72 |
| +0.3% <= gap < +1% | last_24m | 100,530 | -3.0 | -4.8 | 48.4% | 48.4% | -5.31 |
| +1% <= gap < +2% | last_24m | 39,984 | -2.9 | -7.3 | 48.2% | 48.2% | -2.58 |
| +2% <= gap < +5% | last_24m | 16,344 | -25.3 | -26.9 | 45.7% | 45.7% | -10.26 |
| gap >= +5% | last_24m | 3,273 | -46.5 | -53.0 | 43.6% | 43.6% | -5.81 |
| gap <= -5% | last_12m | 1,510 | +20.4 | +6.5 | 50.6% | 49.3% | 1.53 |
| -5% < gap <= -2% | last_12m | 8,402 | +17.1 | +27.4 | 53.9% | 45.8% | 4.73 |
| -2% < gap <= -1% | last_12m | 20,280 | +5.8 | +13.7 | 52.8% | 46.8% | 3.51 |
| -1% < gap <= -0.3% | last_12m | 44,434 | +2.3 | +5.0 | 51.2% | 48.5% | 2.5 |
| flat (|gap| < 0.3%) | last_12m | 65,903 | -4.4 | -4.4 | 48.4% | 48.5% | -6.43 |
| +0.3% <= gap < +1% | last_12m | 49,431 | -7.5 | -9.8 | 47.1% | 47.1% | -9.04 |
| +1% <= gap < +2% | last_12m | 24,295 | -6.0 | -13.6 | 46.9% | 46.9% | -4.1 |
| +2% <= gap < +5% | last_12m | 9,734 | +5.9 | -2.5 | 49.4% | 49.4% | 1.95 |
| gap >= +5% | last_12m | 1,898 | -22.3 | -33.7 | 45.6% | 45.6% | -2.17 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,806 | -11.0 | -14.8 | 48.0% | 48.0% | -1.99 |
| yesterday +5% to +10% | full | 38,897 | +1.9 | +0.0 | 49.8% | 49.8% | 1.17 |
| yesterday -5% to -10% | full | 36,831 | +19.8 | +15.5 | 52.1% | 47.6% | 10.47 |
| yesterday -10% or worse | full | 6,240 | +68.9 | +41.4 | 53.8% | 45.9% | 8.98 |
| yesterday +10% or more | last_24m | 1,849 | -51.6 | -57.9 | 43.2% | 43.2% | -5.38 |
| yesterday +5% to +10% | last_24m | 9,507 | +14.8 | +9.1 | 51.4% | 51.4% | 4.56 |
| yesterday -5% to -10% | last_24m | 8,860 | +35.6 | +26.5 | 54.1% | 45.7% | 9.08 |
| yesterday -10% or worse | last_24m | 1,560 | -5.5 | -3.1 | 49.4% | 50.4% | -0.47 |
| yesterday +10% or more | last_12m | 953 | +7.2 | +0.0 | 50.0% | 50.0% | 0.51 |
| yesterday +5% to +10% | last_12m | 5,787 | +23.3 | +21.6 | 52.9% | 52.9% | 5.48 |
| yesterday -5% to -10% | last_12m | 5,130 | -3.4 | +0.0 | 49.8% | 49.9% | -0.69 |
| yesterday -10% or worse | last_12m | 777 | -45.3 | -36.0 | 46.3% | 53.7% | -2.6 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,505 | +34.1 | +11.1 | 50.8% | 5.07 |
| 3-day return -15% to -10% | full | 20,491 | +19.1 | +9.5 | 51.1% | 6.83 |
| 3-day return >= +15% | full | 11,663 | +0.7 | -3.3 | 49.4% | 0.18 |
| 3-day return <= -15% | last_24m | 2,122 | +10.1 | -7.2 | 49.1% | 0.89 |
| 3-day return -15% to -10% | last_24m | 5,168 | +21.5 | +0.0 | 49.8% | 3.61 |
| 3-day return >= +15% | last_24m | 2,767 | +13.6 | +8.7 | 51.4% | 1.84 |
| 3-day return <= -15% | last_12m | 965 | +27.9 | +10.4 | 50.8% | 1.99 |
| 3-day return -15% to -10% | last_12m | 2,831 | -7.7 | -13.9 | 47.6% | -1.13 |
| 3-day return >= +15% | last_12m | 1,657 | +22.8 | +19.0 | 52.8% | 2.34 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 232,538 | +2.1 | +2.5 | 50.4% | 4.36 |
| momentum bottom decile (20d) | full | 232,850 | +2.8 | +1.7 | 50.2% | 5.49 |
| momentum top decile (20d) | last_24m | 45,109 | +3.3 | +2.3 | 50.4% | 2.68 |
| momentum bottom decile (20d) | last_24m | 45,204 | +0.8 | +0.0 | 49.7% | 0.62 |
| momentum top decile (20d) | last_12m | 22,609 | +4.4 | +0.0 | 49.9% | 2.4 |
| momentum bottom decile (20d) | last_12m | 22,704 | -5.7 | -5.5 | 48.7% | -3.14 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,296 | 52.8% | +10.4 |
| 2017 | 197,258 | 51.4% | +2.6 |
| 2018 | 201,071 | 49.3% | -6.4 |
| 2019 | 205,142 | 52.6% | +6.6 |
| 2020 | 210,127 | 49.7% | +0.6 |
| 2021 | 216,326 | 50.2% | +0.6 |
| 2022 | 218,069 | 50.0% | +1.2 |
| 2023 | 219,496 | 51.6% | +6.2 |
| 2024 | 224,211 | 50.3% | -0.8 |
| 2025 | 223,768 | 51.0% | +4.3 |
| 2026 | 224,989 | 49.3% | -1.4 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,764 | +1.9 | +5.5 | 54.0% | 1.18 |
| SPY gap >= +0.5% | full | 437 | +8.5 | +22.3 | 60.0% | 1.71 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 442 | +1.4 | +4.4 | 52.9% | 0.56 |
| SPY after a -1% day | full | 305 | +6.5 | +1.0 | 51.5% | 0.84 |
| SPY all sessions | last_24m | 501 | +0.8 | +4.5 | 52.1% | 0.19 |
| SPY gap >= +0.5% | last_24m | 83 | -8.4 | -5.6 | 48.2% | -0.78 |
| SPY gap <= -0.5% | last_24m | 69 | +18.4 | +0.9 | 52.2% | 0.9 |
| SPY after 3 up days | last_24m | 76 | +2.1 | +1.0 | 51.3% | 0.33 |
| SPY after a -1% day | last_24m | 61 | +30.8 | +7.4 | 57.4% | 1.34 |
| SPY all sessions | last_12m | 251 | -2.3 | +2.6 | 51.8% | -0.49 |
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
| 2026 | 250 | 52.0% | -2.0 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
