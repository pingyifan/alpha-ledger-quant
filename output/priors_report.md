# Playbook priors, backtested on the full panel

903 tickers, 2016-01-04 to 2026-12-24, 2,369,727 stock-days (2,316,790 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.9 bps, t = 1.54, n = 64,267) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.9 bps/session for that side, clears 4 bps costs (t = 5.27, n = 13,097) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.9 bps/session for that side (t = -14.83, n = 60,772) |
| short a stock that gapped down 5%+ (continuation) | supported: +42.4 bps/session for that side, clears 4 bps costs (t = 8.18, n = 12,272) |
| fade a +5% gap (short) | goes the other way: -22.9 bps/session for that side (t = -5.27, n = 13,097) |
| fade a -5% gap (long) | goes the other way: -42.4 bps/session for that side (t = -8.18, n = 12,272) |
| day-two fade after a +10% day (short) | no reliable edge (mean -10.7 bps, t = -1.94, n = 7,810) |
| day-two bounce after a -10% day (long) | supported: +69.5 bps/session for that side, clears 4 bps costs (t = 9.05, n = 6,245) |
| oversold bounce after a -15% three-day drop (long) | supported: +34.1 bps/session for that side, clears 4 bps costs (t = 5.08, n = 8,512) |
| 20-day momentum top decile (long) | positive but inside costs (+2.0 bps vs 4 bps, t = 4.25, n = 232,575) |
| 20-day momentum bottom decile (short) | goes the other way: -2.8 bps/session for that side (t = -5.55, n = 232,817) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,272 | -42.4 | -37.1 | 46.4% | 53.3% | -8.18 |
| -5% < gap <= -2% | full | 60,772 | +19.9 | +18.6 | 52.5% | 47.1% | 14.83 |
| -2% < gap <= -1% | full | 150,562 | +9.6 | +13.2 | 52.7% | 46.8% | 16.0 |
| -1% < gap <= -0.3% | full | 426,604 | +3.0 | +8.0 | 52.2% | 47.3% | 11.19 |
| flat (|gap| < 0.3%) | full | 873,828 | -0.1 | +2.1 | 50.5% | 48.5% | -0.54 |
| +0.3% <= gap < +1% | full | 540,796 | +0.2 | +0.0 | 49.6% | 49.6% | 0.77 |
| +1% <= gap < +2% | full | 174,592 | +5.6 | +3.4 | 50.6% | 50.6% | 10.41 |
| +2% <= gap < +5% | full | 64,267 | +1.9 | -5.3 | 49.0% | 49.0% | 1.54 |
| gap >= +5% | full | 13,097 | +22.9 | -1.8 | 49.7% | 49.7% | 5.27 |
| gap <= -5% | last_24m | 2,920 | -19.2 | -29.3 | 47.6% | 52.3% | -1.91 |
| -5% < gap <= -2% | last_24m | 15,389 | +23.7 | +34.4 | 54.9% | 44.9% | 8.55 |
| -2% < gap <= -1% | last_24m | 35,654 | +21.3 | +21.1 | 54.6% | 45.1% | 16.16 |
| -1% < gap <= -0.3% | last_24m | 86,698 | +7.0 | +8.5 | 52.3% | 47.3% | 11.04 |
| flat (|gap| < 0.3%) | last_24m | 149,392 | +0.2 | +0.0 | 49.9% | 48.3% | 0.37 |
| +0.3% <= gap < +1% | last_24m | 100,439 | -3.0 | -4.8 | 48.4% | 48.4% | -5.23 |
| +1% <= gap < +2% | last_24m | 40,008 | -2.9 | -7.3 | 48.2% | 48.2% | -2.54 |
| +2% <= gap < +5% | last_24m | 16,354 | -25.2 | -26.9 | 45.7% | 45.7% | -10.24 |
| gap >= +5% | last_24m | 3,272 | -46.7 | -52.9 | 43.5% | 43.5% | -5.83 |
| gap <= -5% | last_12m | 1,512 | +20.5 | +7.3 | 50.7% | 49.2% | 1.54 |
| -5% < gap <= -2% | last_12m | 8,386 | +16.6 | +26.9 | 53.8% | 45.9% | 4.58 |
| -2% < gap <= -1% | last_12m | 20,231 | +5.5 | +13.4 | 52.7% | 46.9% | 3.31 |
| -1% < gap <= -0.3% | last_12m | 44,299 | +2.6 | +5.3 | 51.3% | 48.4% | 2.82 |
| flat (|gap| < 0.3%) | last_12m | 66,258 | -3.7 | -3.8 | 48.6% | 48.3% | -5.44 |
| +0.3% <= gap < +1% | last_12m | 49,495 | -7.6 | -9.9 | 47.0% | 47.0% | -9.16 |
| +1% <= gap < +2% | last_12m | 24,311 | -6.0 | -13.6 | 46.9% | 46.9% | -4.06 |
| +2% <= gap < +5% | last_12m | 9,740 | +5.9 | -2.6 | 49.4% | 49.4% | 1.94 |
| gap >= +5% | last_12m | 1,897 | -22.4 | -33.6 | 45.6% | 45.6% | -2.18 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,810 | -10.7 | -15.0 | 48.0% | 48.0% | -1.94 |
| yesterday +5% to +10% | full | 38,958 | +1.8 | +0.0 | 49.7% | 49.7% | 1.09 |
| yesterday -5% to -10% | full | 36,873 | +19.6 | +15.5 | 52.0% | 47.6% | 10.41 |
| yesterday -10% or worse | full | 6,245 | +69.5 | +42.0 | 53.9% | 45.8% | 9.05 |
| yesterday +10% or more | last_24m | 1,850 | -51.9 | -58.1 | 43.1% | 43.1% | -5.41 |
| yesterday +5% to +10% | last_24m | 9,529 | +14.7 | +8.8 | 51.4% | 51.4% | 4.52 |
| yesterday -5% to -10% | last_24m | 8,873 | +35.3 | +26.0 | 54.0% | 45.8% | 9.01 |
| yesterday -10% or worse | last_24m | 1,560 | -5.0 | -3.1 | 49.4% | 50.4% | -0.43 |
| yesterday +10% or more | last_12m | 952 | +7.1 | +0.0 | 49.9% | 49.9% | 0.5 |
| yesterday +5% to +10% | last_12m | 5,798 | +23.2 | +21.5 | 52.9% | 52.9% | 5.47 |
| yesterday -5% to -10% | last_12m | 5,135 | -3.6 | +0.0 | 49.8% | 50.0% | -0.75 |
| yesterday -10% or worse | last_12m | 777 | -44.3 | -36.0 | 46.3% | 53.7% | -2.53 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,512 | +34.1 | +11.2 | 50.9% | 5.08 |
| 3-day return -15% to -10% | full | 20,512 | +19.2 | +9.4 | 51.1% | 6.84 |
| 3-day return >= +15% | full | 11,671 | +0.9 | -3.3 | 49.4% | 0.22 |
| 3-day return <= -15% | last_24m | 2,123 | +9.7 | -7.4 | 49.0% | 0.85 |
| 3-day return -15% to -10% | last_24m | 5,171 | +21.7 | -0.5 | 49.8% | 3.65 |
| 3-day return >= +15% | last_24m | 2,766 | +13.6 | +8.6 | 51.4% | 1.84 |
| 3-day return <= -15% | last_12m | 965 | +27.9 | +10.4 | 50.8% | 1.99 |
| 3-day return -15% to -10% | last_12m | 2,831 | -7.5 | -14.0 | 47.5% | -1.1 |
| 3-day return >= +15% | last_12m | 1,656 | +22.9 | +18.9 | 52.7% | 2.35 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 232,575 | +2.0 | +2.5 | 50.4% | 4.25 |
| momentum bottom decile (20d) | full | 232,817 | +2.8 | +1.9 | 50.2% | 5.55 |
| momentum top decile (20d) | last_24m | 45,201 | +3.3 | +2.6 | 50.4% | 2.75 |
| momentum bottom decile (20d) | last_24m | 45,214 | +1.3 | +0.0 | 49.9% | 1.0 |
| momentum top decile (20d) | last_12m | 22,701 | +4.3 | +0.0 | 49.8% | 2.39 |
| momentum bottom decile (20d) | last_12m | 22,714 | -5.0 | -3.6 | 49.0% | -2.75 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,528 | 52.8% | +10.4 |
| 2017 | 197,506 | 51.4% | +2.6 |
| 2018 | 201,322 | 49.3% | -6.5 |
| 2019 | 205,394 | 52.6% | +6.7 |
| 2020 | 210,380 | 49.7% | +0.6 |
| 2021 | 216,578 | 50.2% | +0.6 |
| 2022 | 218,320 | 50.0% | +1.2 |
| 2023 | 219,746 | 51.6% | +6.1 |
| 2024 | 224,465 | 50.3% | -0.8 |
| 2025 | 224,018 | 51.0% | +4.3 |
| 2026 | 222,533 | 49.4% | -1.1 |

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
