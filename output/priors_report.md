# Playbook priors, backtested on the full panel

901 tickers, 2016-01-04 to 2026-12-22, 2,365,657 stock-days (2,313,188 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.9 bps, t = 1.52, n = 64,136) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.4 bps/session for that side, clears 4 bps costs (t = 5.18, n = 13,061) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.7 bps/session for that side (t = -14.7, n = 60,624) |
| short a stock that gapped down 5%+ (continuation) | supported: +42.6 bps/session for that side, clears 4 bps costs (t = 8.22, n = 12,235) |
| fade a +5% gap (short) | goes the other way: -22.4 bps/session for that side (t = -5.18, n = 13,061) |
| fade a -5% gap (long) | goes the other way: -42.6 bps/session for that side (t = -8.22, n = 12,235) |
| day-two fade after a +10% day (short) | supported: +11.9 bps/session for that side, clears 4 bps costs (t = 2.15, n = 7,752) |
| day-two bounce after a -10% day (long) | supported: +69.3 bps/session for that side, clears 4 bps costs (t = 9.01, n = 6,222) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.5 bps/session for that side, clears 4 bps costs (t = 4.98, n = 8,468) |
| 20-day momentum top decile (long) | positive but inside costs (+1.9 bps vs 4 bps, t = 4.04, n = 232,167) |
| 20-day momentum bottom decile (short) | goes the other way: -2.8 bps/session for that side (t = -5.46, n = 232,459) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,235 | -42.6 | -37.5 | 46.4% | 53.3% | -8.22 |
| -5% < gap <= -2% | full | 60,624 | +19.7 | +18.4 | 52.5% | 47.1% | 14.7 |
| -2% < gap <= -1% | full | 150,287 | +9.5 | +13.1 | 52.7% | 46.8% | 15.79 |
| -1% < gap <= -0.3% | full | 426,201 | +2.9 | +8.0 | 52.1% | 47.3% | 10.98 |
| flat (|gap| < 0.3%) | full | 872,900 | -0.1 | +2.1 | 50.5% | 48.5% | -0.87 |
| +0.3% <= gap < +1% | full | 539,563 | +0.2 | +0.0 | 49.6% | 49.6% | 0.72 |
| +1% <= gap < +2% | full | 174,181 | +5.7 | +3.4 | 50.6% | 50.6% | 10.56 |
| +2% <= gap < +5% | full | 64,136 | +1.9 | -5.2 | 49.0% | 49.0% | 1.52 |
| gap >= +5% | full | 13,061 | +22.4 | -1.7 | 49.7% | 49.7% | 5.18 |
| gap <= -5% | last_24m | 2,893 | -19.3 | -29.5 | 47.7% | 52.2% | -1.9 |
| -5% < gap <= -2% | last_24m | 15,323 | +23.1 | +34.0 | 54.7% | 45.0% | 8.3 |
| -2% < gap <= -1% | last_24m | 35,543 | +21.0 | +20.8 | 54.5% | 45.2% | 15.94 |
| -1% < gap <= -0.3% | last_24m | 86,893 | +7.2 | +8.9 | 52.4% | 47.2% | 11.35 |
| flat (|gap| < 0.3%) | last_24m | 149,194 | +0.2 | +0.0 | 50.0% | 48.3% | 0.52 |
| +0.3% <= gap < +1% | last_24m | 99,438 | -3.0 | -5.0 | 48.3% | 48.3% | -5.25 |
| +1% <= gap < +2% | last_24m | 39,784 | -2.7 | -7.1 | 48.3% | 48.3% | -2.39 |
| +2% <= gap < +5% | last_24m | 16,339 | -25.0 | -26.9 | 45.7% | 45.7% | -10.14 |
| gap >= +5% | last_24m | 3,267 | -46.9 | -53.2 | 43.5% | 43.5% | -5.84 |
| gap <= -5% | last_12m | 1,487 | +20.6 | +7.9 | 50.8% | 49.0% | 1.52 |
| -5% < gap <= -2% | last_12m | 8,330 | +15.6 | +25.8 | 53.6% | 46.1% | 4.29 |
| -2% < gap <= -1% | last_12m | 20,134 | +5.0 | +12.6 | 52.5% | 47.1% | 2.99 |
| -1% < gap <= -0.3% | last_12m | 44,315 | +2.3 | +5.1 | 51.2% | 48.4% | 2.54 |
| flat (|gap| < 0.3%) | last_12m | 66,408 | -4.3 | -4.2 | 48.4% | 48.1% | -6.33 |
| +0.3% <= gap < +1% | last_12m | 48,538 | -8.1 | -11.1 | 46.8% | 46.8% | -9.64 |
| +1% <= gap < +2% | last_12m | 24,106 | -5.9 | -13.5 | 46.9% | 46.9% | -3.96 |
| +2% <= gap < +5% | last_12m | 9,725 | +6.0 | -2.6 | 49.4% | 49.4% | 1.98 |
| gap >= +5% | last_12m | 1,894 | -22.3 | -33.5 | 45.6% | 45.6% | -2.17 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,752 | -11.9 | -16.2 | 47.9% | 47.9% | -2.15 |
| yesterday +5% to +10% | full | 38,738 | +1.6 | +0.0 | 49.7% | 49.7% | 0.96 |
| yesterday -5% to -10% | full | 36,696 | +19.2 | +15.1 | 52.0% | 47.6% | 10.23 |
| yesterday -10% or worse | full | 6,222 | +69.3 | +42.0 | 53.9% | 45.8% | 9.01 |
| yesterday +10% or more | last_24m | 1,846 | -52.5 | -58.7 | 43.0% | 43.0% | -5.48 |
| yesterday +5% to +10% | last_24m | 9,505 | +14.5 | +8.8 | 51.3% | 51.3% | 4.47 |
| yesterday -5% to -10% | last_24m | 8,847 | +34.7 | +25.0 | 53.9% | 45.9% | 8.83 |
| yesterday -10% or worse | last_24m | 1,559 | -6.5 | -4.1 | 49.2% | 50.7% | -0.55 |
| yesterday +10% or more | last_12m | 949 | +7.1 | +0.0 | 50.0% | 50.0% | 0.5 |
| yesterday +5% to +10% | last_12m | 5,776 | +23.3 | +21.8 | 52.9% | 52.9% | 5.48 |
| yesterday -5% to -10% | last_12m | 5,114 | -4.9 | -2.2 | 49.5% | 50.2% | -1.01 |
| yesterday -10% or worse | last_12m | 776 | -48.1 | -44.4 | 45.9% | 54.1% | -2.75 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,468 | +33.5 | +11.2 | 50.9% | 4.98 |
| 3-day return -15% to -10% | full | 20,406 | +18.4 | +8.9 | 51.0% | 6.57 |
| 3-day return >= +15% | full | 11,550 | +0.8 | -3.3 | 49.4% | 0.21 |
| 3-day return <= -15% | last_24m | 2,131 | +9.8 | -7.0 | 49.1% | 0.87 |
| 3-day return -15% to -10% | last_24m | 5,168 | +20.8 | -2.7 | 49.6% | 3.5 |
| 3-day return >= +15% | last_24m | 2,752 | +13.1 | +7.9 | 51.3% | 1.77 |
| 3-day return <= -15% | last_12m | 971 | +26.6 | +8.6 | 50.7% | 1.91 |
| 3-day return -15% to -10% | last_12m | 2,822 | -8.8 | -15.6 | 47.3% | -1.29 |
| 3-day return >= +15% | last_12m | 1,654 | +22.6 | +18.4 | 52.7% | 2.32 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 232,167 | +1.9 | +2.4 | 50.4% | 4.04 |
| momentum bottom decile (20d) | full | 232,459 | +2.8 | +1.8 | 50.2% | 5.46 |
| momentum top decile (20d) | last_24m | 45,000 | +3.4 | +2.9 | 50.5% | 2.77 |
| momentum bottom decile (20d) | last_24m | 45,091 | +1.2 | +0.0 | 49.9% | 0.93 |
| momentum top decile (20d) | last_12m | 22,500 | +3.9 | -0.2 | 49.7% | 2.14 |
| momentum bottom decile (20d) | last_12m | 22,591 | -5.5 | -4.1 | 48.9% | -2.97 |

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
| 2026 | 219,549 | 49.2% | -1.5 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,758 | +1.9 | +5.5 | 54.0% | 1.17 |
| SPY gap >= +0.5% | full | 437 | +8.5 | +22.3 | 60.0% | 1.71 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 441 | +1.4 | +4.5 | 53.1% | 0.57 |
| SPY after a -1% day | full | 305 | +6.5 | +1.0 | 51.5% | 0.84 |
| SPY all sessions | last_24m | 500 | +1.0 | +5.2 | 52.4% | 0.24 |
| SPY gap >= +0.5% | last_24m | 83 | -8.4 | -5.6 | 48.2% | -0.78 |
| SPY gap <= -0.5% | last_24m | 71 | +17.4 | +0.9 | 52.1% | 0.87 |
| SPY after 3 up days | last_24m | 77 | +2.0 | +1.9 | 51.9% | 0.31 |
| SPY after a -1% day | last_24m | 62 | +30.4 | +6.9 | 58.1% | 1.34 |
| SPY all sessions | last_12m | 251 | -2.1 | +4.5 | 52.2% | -0.44 |
| SPY gap >= +0.5% | last_12m | 45 | -0.7 | -5.6 | 46.7% | -0.06 |
| SPY gap <= -0.5% | last_12m | 35 | -0.4 | -2.6 | 48.6% | -0.03 |
| SPY after 3 up days | last_12m | 32 | +3.5 | +7.6 | 56.2% | 0.4 |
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
| 2026 | 244 | 52.0% | -2.3 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
