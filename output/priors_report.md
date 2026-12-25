# Playbook priors, backtested on the full panel

902 tickers, 2016-01-04 to 2026-12-24, 2,368,417 stock-days (2,315,925 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.9 bps, t = 1.52, n = 64,148) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.4 bps/session for that side, clears 4 bps costs (t = 5.18, n = 13,064) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.8 bps/session for that side (t = -14.77, n = 60,687) |
| short a stock that gapped down 5%+ (continuation) | supported: +42.5 bps/session for that side, clears 4 bps costs (t = 8.21, n = 12,259) |
| fade a +5% gap (short) | goes the other way: -22.4 bps/session for that side (t = -5.18, n = 13,064) |
| fade a -5% gap (long) | goes the other way: -42.5 bps/session for that side (t = -8.21, n = 12,259) |
| day-two fade after a +10% day (short) | supported: +12.0 bps/session for that side, clears 4 bps costs (t = 2.17, n = 7,752) |
| day-two bounce after a -10% day (long) | supported: +69.4 bps/session for that side, clears 4 bps costs (t = 9.03, n = 6,226) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.5 bps/session for that side, clears 4 bps costs (t = 4.97, n = 8,467) |
| 20-day momentum top decile (long) | positive but inside costs (+1.9 bps vs 4 bps, t = 4.09, n = 232,456) |
| 20-day momentum bottom decile (short) | goes the other way: -2.8 bps/session for that side (t = -5.52, n = 232,749) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,259 | -42.5 | -37.8 | 46.4% | 53.3% | -8.21 |
| -5% < gap <= -2% | full | 60,687 | +19.8 | +18.6 | 52.5% | 47.1% | 14.77 |
| -2% < gap <= -1% | full | 150,413 | +9.6 | +13.2 | 52.7% | 46.8% | 15.91 |
| -1% < gap <= -0.3% | full | 426,448 | +3.0 | +8.0 | 52.2% | 47.3% | 11.08 |
| flat (|gap| < 0.3%) | full | 873,837 | -0.1 | +2.1 | 50.5% | 48.5% | -0.57 |
| +0.3% <= gap < +1% | full | 540,679 | +0.2 | +0.0 | 49.6% | 49.6% | 0.8 |
| +1% <= gap < +2% | full | 174,390 | +5.7 | +3.4 | 50.6% | 50.6% | 10.54 |
| +2% <= gap < +5% | full | 64,148 | +1.9 | -5.2 | 49.0% | 49.0% | 1.52 |
| gap >= +5% | full | 13,064 | +22.4 | -1.7 | 49.7% | 49.7% | 5.18 |
| gap <= -5% | last_24m | 2,920 | -18.9 | -29.3 | 47.6% | 52.3% | -1.88 |
| -5% < gap <= -2% | last_24m | 15,384 | +23.3 | +34.2 | 54.8% | 44.9% | 8.4 |
| -2% < gap <= -1% | last_24m | 35,621 | +21.2 | +21.1 | 54.6% | 45.1% | 16.11 |
| -1% < gap <= -0.3% | last_24m | 86,601 | +6.9 | +8.4 | 52.3% | 47.3% | 10.87 |
| flat (|gap| < 0.3%) | last_24m | 149,207 | +0.1 | +0.0 | 49.9% | 48.4% | 0.31 |
| +0.3% <= gap < +1% | last_24m | 100,320 | -3.0 | -4.7 | 48.4% | 48.4% | -5.3 |
| +1% <= gap < +2% | last_24m | 39,965 | -2.9 | -7.3 | 48.2% | 48.2% | -2.52 |
| +2% <= gap < +5% | last_24m | 16,338 | -25.1 | -27.0 | 45.7% | 45.7% | -10.16 |
| gap >= +5% | last_24m | 3,269 | -46.9 | -53.2 | 43.5% | 43.5% | -5.84 |
| gap <= -5% | last_12m | 1,514 | +20.6 | +7.3 | 50.7% | 49.2% | 1.55 |
| -5% < gap <= -2% | last_12m | 8,393 | +16.1 | +26.8 | 53.7% | 46.0% | 4.43 |
| -2% < gap <= -1% | last_12m | 20,213 | +5.3 | +13.3 | 52.7% | 47.0% | 3.22 |
| -1% < gap <= -0.3% | last_12m | 44,259 | +2.5 | +5.2 | 51.3% | 48.4% | 2.75 |
| flat (|gap| < 0.3%) | last_12m | 66,151 | -3.8 | -3.8 | 48.6% | 48.3% | -5.5 |
| +0.3% <= gap < +1% | last_12m | 49,426 | -7.7 | -9.9 | 47.0% | 47.0% | -9.26 |
| +1% <= gap < +2% | last_12m | 24,296 | -6.0 | -13.6 | 46.9% | 46.9% | -4.07 |
| +2% <= gap < +5% | last_12m | 9,731 | +6.1 | -2.5 | 49.4% | 49.4% | 1.99 |
| gap >= +5% | last_12m | 1,895 | -22.3 | -33.6 | 45.5% | 45.5% | -2.17 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,752 | -12.0 | -16.2 | 47.9% | 47.9% | -2.17 |
| yesterday +5% to +10% | full | 38,757 | +1.5 | +0.0 | 49.7% | 49.7% | 0.93 |
| yesterday -5% to -10% | full | 36,727 | +19.4 | +15.3 | 52.0% | 47.6% | 10.34 |
| yesterday -10% or worse | full | 6,226 | +69.4 | +42.1 | 53.9% | 45.8% | 9.03 |
| yesterday +10% or more | last_24m | 1,846 | -52.8 | -58.7 | 43.0% | 43.0% | -5.51 |
| yesterday +5% to +10% | last_24m | 9,511 | +14.2 | +8.7 | 51.3% | 51.3% | 4.38 |
| yesterday -5% to -10% | last_24m | 8,881 | +35.3 | +25.9 | 54.0% | 45.8% | 9.01 |
| yesterday -10% or worse | last_24m | 1,562 | -5.9 | -3.7 | 49.3% | 50.6% | -0.5 |
| yesterday +10% or more | last_12m | 950 | +6.4 | +0.0 | 49.9% | 49.9% | 0.45 |
| yesterday +5% to +10% | last_12m | 5,788 | +22.9 | +21.2 | 52.9% | 52.9% | 5.39 |
| yesterday -5% to -10% | last_12m | 5,147 | -3.7 | -0.7 | 49.8% | 50.0% | -0.76 |
| yesterday -10% or worse | last_12m | 779 | -46.7 | -39.2 | 46.1% | 53.9% | -2.68 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,467 | +33.5 | +11.1 | 50.9% | 4.97 |
| 3-day return -15% to -10% | full | 20,427 | +18.6 | +9.1 | 51.0% | 6.65 |
| 3-day return >= +15% | full | 11,555 | +0.8 | -3.3 | 49.4% | 0.21 |
| 3-day return <= -15% | last_24m | 2,128 | +9.6 | -7.1 | 49.1% | 0.84 |
| 3-day return -15% to -10% | last_24m | 5,175 | +21.6 | -1.4 | 49.7% | 3.63 |
| 3-day return >= +15% | last_24m | 2,757 | +13.2 | +8.2 | 51.3% | 1.78 |
| 3-day return <= -15% | last_12m | 971 | +26.6 | +8.6 | 50.7% | 1.91 |
| 3-day return -15% to -10% | last_12m | 2,836 | -7.7 | -14.3 | 47.5% | -1.14 |
| 3-day return >= +15% | last_12m | 1,651 | +22.4 | +17.9 | 52.6% | 2.29 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 232,456 | +1.9 | +2.5 | 50.4% | 4.09 |
| momentum bottom decile (20d) | full | 232,749 | +2.8 | +1.9 | 50.2% | 5.52 |
| momentum top decile (20d) | last_24m | 45,109 | +3.2 | +2.6 | 50.4% | 2.66 |
| momentum bottom decile (20d) | last_24m | 45,201 | +1.1 | +0.0 | 49.8% | 0.88 |
| momentum top decile (20d) | last_12m | 22,609 | +4.1 | +0.0 | 49.8% | 2.28 |
| momentum bottom decile (20d) | last_12m | 22,701 | -5.2 | -3.8 | 48.9% | -2.87 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,753 | 52.8% | +10.4 |
| 2017 | 197,549 | 51.4% | +2.6 |
| 2018 | 201,342 | 49.3% | -6.5 |
| 2019 | 205,433 | 52.6% | +6.7 |
| 2020 | 210,380 | 49.7% | +0.6 |
| 2021 | 216,538 | 50.2% | +0.7 |
| 2022 | 218,169 | 50.0% | +1.2 |
| 2023 | 219,496 | 51.6% | +6.1 |
| 2024 | 224,211 | 50.3% | -0.8 |
| 2025 | 223,768 | 51.0% | +4.2 |
| 2026 | 222,286 | 49.4% | -1.2 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,761 | +1.9 | +5.5 | 54.0% | 1.2 |
| SPY gap >= +0.5% | full | 437 | +8.5 | +22.3 | 60.0% | 1.71 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 442 | +1.4 | +4.4 | 52.9% | 0.56 |
| SPY after a -1% day | full | 305 | +6.5 | +1.0 | 51.5% | 0.84 |
| SPY all sessions | last_24m | 501 | +1.0 | +5.0 | 52.3% | 0.23 |
| SPY gap >= +0.5% | last_24m | 83 | -8.4 | -5.6 | 48.2% | -0.78 |
| SPY gap <= -0.5% | last_24m | 71 | +17.4 | +0.9 | 52.1% | 0.87 |
| SPY after 3 up days | last_24m | 78 | +1.9 | +1.0 | 51.3% | 0.31 |
| SPY after a -1% day | last_24m | 62 | +30.4 | +6.9 | 58.1% | 1.34 |
| SPY all sessions | last_12m | 251 | -2.0 | +2.6 | 51.8% | -0.42 |
| SPY gap >= +0.5% | last_12m | 45 | -0.7 | -5.6 | 46.7% | -0.06 |
| SPY gap <= -0.5% | last_12m | 35 | -0.4 | -2.6 | 48.6% | -0.03 |
| SPY after 3 up days | last_12m | 31 | +0.5 | +1.9 | 51.6% | 0.05 |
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
| 2026 | 247 | 52.2% | -1.7 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
