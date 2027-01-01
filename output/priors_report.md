# Playbook priors, backtested on the full panel

903 tickers, 2016-01-04 to 2026-12-31, 2,373,339 stock-days (2,320,395 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.9 bps, t = 1.52, n = 64,263) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.9 bps/session for that side, clears 4 bps costs (t = 5.26, n = 13,089) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.9 bps/session for that side (t = -14.83, n = 60,795) |
| short a stock that gapped down 5%+ (continuation) | supported: +41.9 bps/session for that side, clears 4 bps costs (t = 8.1, n = 12,280) |
| fade a +5% gap (short) | goes the other way: -22.9 bps/session for that side (t = -5.26, n = 13,089) |
| fade a -5% gap (long) | goes the other way: -41.9 bps/session for that side (t = -8.1, n = 12,280) |
| day-two fade after a +10% day (short) | supported: +11.1 bps/session for that side, clears 4 bps costs (t = 2.01, n = 7,809) |
| day-two bounce after a -10% day (long) | supported: +69.2 bps/session for that side, clears 4 bps costs (t = 9.01, n = 6,242) |
| oversold bounce after a -15% three-day drop (long) | supported: +34.1 bps/session for that side, clears 4 bps costs (t = 5.07, n = 8,509) |
| 20-day momentum top decile (long) | positive but inside costs (+2.0 bps vs 4 bps, t = 4.23, n = 232,938) |
| 20-day momentum bottom decile (short) | goes the other way: -2.8 bps/session for that side (t = -5.45, n = 233,179) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,280 | -41.9 | -36.4 | 46.5% | 53.3% | -8.1 |
| -5% < gap <= -2% | full | 60,795 | +19.9 | +18.6 | 52.5% | 47.1% | 14.83 |
| -2% < gap <= -1% | full | 150,677 | +9.7 | +13.2 | 52.7% | 46.8% | 16.07 |
| -1% < gap <= -0.3% | full | 427,722 | +2.9 | +7.9 | 52.1% | 47.3% | 10.91 |
| flat (|gap| < 0.3%) | full | 875,955 | -0.2 | +2.0 | 50.4% | 48.5% | -1.12 |
| +0.3% <= gap < +1% | full | 541,033 | +0.2 | +0.0 | 49.6% | 49.6% | 0.76 |
| +1% <= gap < +2% | full | 174,581 | +5.6 | +3.4 | 50.5% | 50.5% | 10.37 |
| +2% <= gap < +5% | full | 64,263 | +1.9 | -5.3 | 49.0% | 49.0% | 1.52 |
| gap >= +5% | full | 13,089 | +22.9 | -1.8 | 49.7% | 49.7% | 5.26 |
| gap <= -5% | last_24m | 2,922 | -19.0 | -28.7 | 47.6% | 52.3% | -1.89 |
| -5% < gap <= -2% | last_24m | 15,392 | +23.9 | +34.5 | 54.9% | 44.9% | 8.62 |
| -2% < gap <= -1% | last_24m | 35,402 | +21.5 | +21.4 | 54.5% | 45.1% | 16.18 |
| -1% < gap <= -0.3% | last_24m | 86,069 | +6.5 | +7.6 | 52.0% | 47.6% | 10.07 |
| flat (|gap| < 0.3%) | last_24m | 150,473 | -0.4 | +0.0 | 49.7% | 48.4% | -0.92 |
| +0.3% <= gap < +1% | last_24m | 100,235 | -2.9 | -4.5 | 48.4% | 48.4% | -5.13 |
| +1% <= gap < +2% | last_24m | 40,029 | -2.9 | -7.3 | 48.2% | 48.2% | -2.54 |
| +2% <= gap < +5% | last_24m | 16,361 | -25.3 | -27.1 | 45.7% | 45.7% | -10.28 |
| gap >= +5% | last_24m | 3,276 | -46.5 | -52.7 | 43.6% | 43.6% | -5.81 |
| gap <= -5% | last_12m | 1,509 | +21.2 | +7.1 | 50.6% | 49.2% | 1.59 |
| -5% < gap <= -2% | last_12m | 8,414 | +16.9 | +27.2 | 53.8% | 45.8% | 4.68 |
| -2% < gap <= -1% | last_12m | 20,355 | +5.8 | +13.6 | 52.7% | 46.9% | 3.49 |
| -1% < gap <= -0.3% | last_12m | 44,789 | +2.0 | +4.6 | 51.0% | 48.6% | 2.15 |
| flat (|gap| < 0.3%) | last_12m | 65,622 | -3.7 | -3.4 | 48.7% | 48.5% | -5.39 |
| +0.3% <= gap < +1% | last_12m | 49,465 | -7.4 | -9.7 | 47.1% | 47.1% | -8.92 |
| +1% <= gap < +2% | last_12m | 24,341 | -6.1 | -13.8 | 46.8% | 46.8% | -4.15 |
| +2% <= gap < +5% | last_12m | 9,746 | +5.8 | -2.6 | 49.4% | 49.4% | 1.92 |
| gap >= +5% | last_12m | 1,900 | -22.2 | -33.5 | 45.6% | 45.6% | -2.17 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,809 | -11.1 | -15.2 | 48.0% | 48.0% | -2.01 |
| yesterday +5% to +10% | full | 38,932 | +1.9 | +0.0 | 49.8% | 49.8% | 1.14 |
| yesterday -5% to -10% | full | 36,853 | +19.7 | +15.5 | 52.1% | 47.6% | 10.46 |
| yesterday -10% or worse | full | 6,242 | +69.2 | +41.7 | 53.9% | 45.8% | 9.01 |
| yesterday +10% or more | last_24m | 1,851 | -51.8 | -58.1 | 43.2% | 43.2% | -5.41 |
| yesterday +5% to +10% | last_24m | 9,520 | +14.7 | +9.1 | 51.4% | 51.4% | 4.53 |
| yesterday -5% to -10% | last_24m | 8,864 | +35.6 | +26.5 | 54.1% | 45.7% | 9.1 |
| yesterday -10% or worse | last_24m | 1,561 | -5.0 | -3.1 | 49.5% | 50.4% | -0.42 |
| yesterday +10% or more | last_12m | 953 | +7.2 | +0.0 | 50.0% | 50.0% | 0.51 |
| yesterday +5% to +10% | last_12m | 5,797 | +23.2 | +21.6 | 52.9% | 52.9% | 5.46 |
| yesterday -5% to -10% | last_12m | 5,132 | -3.4 | +0.0 | 49.8% | 50.0% | -0.7 |
| yesterday -10% or worse | last_12m | 777 | -42.8 | -35.4 | 46.5% | 53.5% | -2.46 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,509 | +34.1 | +11.2 | 50.9% | 5.07 |
| 3-day return -15% to -10% | full | 20,502 | +19.2 | +9.4 | 51.1% | 6.86 |
| 3-day return >= +15% | full | 11,668 | +0.7 | -3.3 | 49.4% | 0.18 |
| 3-day return <= -15% | last_24m | 2,123 | +9.7 | -7.4 | 49.0% | 0.85 |
| 3-day return -15% to -10% | last_24m | 5,173 | +21.9 | +0.0 | 49.8% | 3.69 |
| 3-day return >= +15% | last_24m | 2,768 | +13.6 | +8.6 | 51.4% | 1.84 |
| 3-day return <= -15% | last_12m | 964 | +29.0 | +10.8 | 50.8% | 2.08 |
| 3-day return -15% to -10% | last_12m | 2,833 | -7.4 | -13.9 | 47.6% | -1.08 |
| 3-day return >= +15% | last_12m | 1,658 | +22.7 | +18.9 | 52.7% | 2.34 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 232,938 | +2.0 | +2.4 | 50.4% | 4.23 |
| momentum bottom decile (20d) | full | 233,179 | +2.8 | +1.7 | 50.2% | 5.45 |
| momentum top decile (20d) | last_24m | 45,205 | +3.3 | +2.5 | 50.4% | 2.73 |
| momentum bottom decile (20d) | last_24m | 45,218 | +0.8 | +0.0 | 49.7% | 0.61 |
| momentum top decile (20d) | last_12m | 22,705 | +4.5 | +0.0 | 50.0% | 2.5 |
| momentum bottom decile (20d) | last_12m | 22,718 | -5.4 | -4.6 | 48.8% | -2.97 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,528 | 52.8% | +10.4 |
| 2017 | 197,506 | 51.4% | +2.6 |
| 2018 | 201,322 | 49.3% | -6.4 |
| 2019 | 205,393 | 52.6% | +6.6 |
| 2020 | 210,380 | 49.7% | +0.6 |
| 2021 | 216,578 | 50.2% | +0.6 |
| 2022 | 218,320 | 50.0% | +1.2 |
| 2023 | 219,746 | 51.6% | +6.2 |
| 2024 | 224,463 | 50.3% | -0.8 |
| 2025 | 224,018 | 51.0% | +4.3 |
| 2026 | 226,141 | 49.2% | -1.6 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,765 | +1.9 | +5.4 | 54.0% | 1.16 |
| SPY gap >= +0.5% | full | 437 | +8.5 | +22.3 | 60.0% | 1.71 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 442 | +1.4 | +4.4 | 52.9% | 0.56 |
| SPY after a -1% day | full | 305 | +6.5 | +1.0 | 51.5% | 0.84 |
| SPY all sessions | last_24m | 501 | +0.8 | +4.5 | 52.1% | 0.19 |
| SPY gap >= +0.5% | last_24m | 83 | -8.4 | -5.6 | 48.2% | -0.78 |
| SPY gap <= -0.5% | last_24m | 69 | +18.4 | +0.9 | 52.2% | 0.9 |
| SPY after 3 up days | last_24m | 76 | +2.1 | +1.0 | 51.3% | 0.33 |
| SPY after a -1% day | last_24m | 60 | +32.4 | +10.4 | 58.3% | 1.39 |
| SPY all sessions | last_12m | 251 | -2.3 | +2.6 | 51.8% | -0.48 |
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
| 2026 | 251 | 51.8% | -2.3 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
