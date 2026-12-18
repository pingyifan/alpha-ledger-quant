# Playbook priors, backtested on the full panel

902 tickers, 2016-01-04 to 2026-12-17, 2,365,708 stock-days (2,313,220 pass the ledger's price and liquidity filter). Every row measures the **open-to-close return of the session after the condition is known**, before costs; the ledger pays about 4 bps per round trip. Continuation = share of sessions where the open-to-close move had the same sign as the gap or the prior move.

## Verdicts on the playbook's priors

| Prior | Verdict |
|---|---|
| long a stock that gapped up 2-5% (continuation) | no reliable edge (mean +1.7 bps, t = 1.39, n = 64,094) |
| long a stock that gapped up 5%+ (continuation) | supported: +22.6 bps/session for that side, clears 4 bps costs (t = 5.22, n = 13,043) |
| short a stock that gapped down 2-5% (continuation) | goes the other way: -19.5 bps/session for that side (t = -14.54, n = 60,652) |
| short a stock that gapped down 5%+ (continuation) | supported: +43.1 bps/session for that side, clears 4 bps costs (t = 8.32, n = 12,249) |
| fade a +5% gap (short) | goes the other way: -22.6 bps/session for that side (t = -5.22, n = 13,043) |
| fade a -5% gap (long) | goes the other way: -43.1 bps/session for that side (t = -8.32, n = 12,249) |
| day-two fade after a +10% day (short) | supported: +12.1 bps/session for that side, clears 4 bps costs (t = 2.18, n = 7,736) |
| day-two bounce after a -10% day (long) | supported: +69.2 bps/session for that side, clears 4 bps costs (t = 9.0, n = 6,229) |
| oversold bounce after a -15% three-day drop (long) | supported: +33.4 bps/session for that side, clears 4 bps costs (t = 4.96, n = 8,482) |
| 20-day momentum top decile (long) | positive but inside costs (+1.8 bps vs 4 bps, t = 3.77, n = 232,189) |
| 20-day momentum bottom decile (short) | goes the other way: -2.6 bps/session for that side (t = -5.15, n = 232,413) |

## 1. Overnight gap -> open-to-close

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| gap <= -5% | full | 12,249 | -43.1 | -37.9 | 46.4% | 53.3% | -8.32 |
| -5% < gap <= -2% | full | 60,652 | +19.5 | +18.2 | 52.4% | 47.2% | 14.54 |
| -2% < gap <= -1% | full | 150,300 | +9.2 | +12.8 | 52.7% | 46.9% | 15.37 |
| -1% < gap <= -0.3% | full | 426,259 | +2.8 | +7.9 | 52.1% | 47.3% | 10.55 |
| flat (|gap| < 0.3%) | full | 873,133 | -0.2 | +2.0 | 50.4% | 48.5% | -1.25 |
| +0.3% <= gap < +1% | full | 539,335 | +0.1 | +0.0 | 49.5% | 49.5% | 0.37 |
| +1% <= gap < +2% | full | 174,155 | +5.6 | +3.4 | 50.6% | 50.6% | 10.47 |
| +2% <= gap < +5% | full | 64,094 | +1.7 | -5.5 | 49.0% | 49.0% | 1.39 |
| gap >= +5% | full | 13,043 | +22.6 | -1.7 | 49.7% | 49.7% | 5.22 |
| gap <= -5% | last_24m | 2,898 | -20.1 | -29.8 | 47.6% | 52.3% | -1.98 |
| -5% < gap <= -2% | last_24m | 15,335 | +23.1 | +34.1 | 54.7% | 45.0% | 8.3 |
| -2% < gap <= -1% | last_24m | 35,569 | +21.0 | +20.7 | 54.5% | 45.2% | 15.86 |
| -1% < gap <= -0.3% | last_24m | 87,169 | +6.9 | +8.7 | 52.3% | 47.3% | 10.87 |
| flat (|gap| < 0.3%) | last_24m | 149,346 | -1.0 | +0.0 | 49.8% | 48.3% | -2.21 |
| +0.3% <= gap < +1% | last_24m | 99,377 | -4.6 | -6.0 | 48.0% | 48.0% | -7.93 |
| +1% <= gap < +2% | last_24m | 39,874 | -4.5 | -8.4 | 48.0% | 48.0% | -3.91 |
| +2% <= gap < +5% | last_24m | 16,335 | -27.4 | -29.5 | 45.3% | 45.3% | -11.1 |
| gap >= +5% | last_24m | 3,248 | -48.2 | -55.6 | 43.2% | 43.2% | -6.0 |
| gap <= -5% | last_12m | 1,485 | +20.1 | +7.5 | 50.7% | 49.2% | 1.48 |
| -5% < gap <= -2% | last_12m | 8,314 | +15.0 | +25.3 | 53.5% | 46.2% | 4.11 |
| -2% < gap <= -1% | last_12m | 20,011 | +3.9 | +11.5 | 52.3% | 47.3% | 2.36 |
| -1% < gap <= -0.3% | last_12m | 44,351 | +1.6 | +4.3 | 51.0% | 48.6% | 1.72 |
| flat (|gap| < 0.3%) | last_12m | 66,699 | -4.7 | -4.5 | 48.4% | 48.2% | -6.87 |
| +0.3% <= gap < +1% | last_12m | 48,477 | -8.7 | -11.8 | 46.6% | 46.6% | -10.32 |
| +1% <= gap < +2% | last_12m | 24,202 | -6.7 | -14.4 | 46.7% | 46.7% | -4.5 |
| +2% <= gap < +5% | last_12m | 9,754 | +3.2 | -7.2 | 48.8% | 48.8% | 1.05 |
| gap >= +5% | last_12m | 1,887 | -25.0 | -35.4 | 45.1% | 45.1% | -2.43 |

## 2. Day two after a big close-to-close move

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | Continuation | t |
|---|---|---|---|---|---|---|---|
| yesterday +10% or more | full | 7,736 | -12.1 | -16.4 | 47.9% | 47.9% | -2.18 |
| yesterday +5% to +10% | full | 38,670 | +0.9 | -0.6 | 49.6% | 49.6% | 0.56 |
| yesterday -5% to -10% | full | 36,776 | +19.2 | +15.3 | 52.0% | 47.6% | 10.25 |
| yesterday -10% or worse | full | 6,229 | +69.2 | +41.4 | 53.8% | 45.9% | 9.0 |
| yesterday +10% or more | last_24m | 1,824 | -55.6 | -60.0 | 42.6% | 42.6% | -5.76 |
| yesterday +5% to +10% | last_24m | 9,390 | +12.1 | +6.0 | 50.9% | 50.9% | 3.69 |
| yesterday -5% to -10% | last_24m | 9,009 | +31.4 | +21.7 | 53.4% | 46.4% | 8.11 |
| yesterday -10% or worse | last_24m | 1,570 | -7.8 | -4.1 | 49.2% | 50.7% | -0.66 |
| yesterday +10% or more | last_12m | 931 | +2.3 | -4.9 | 49.3% | 49.3% | 0.16 |
| yesterday +5% to +10% | last_12m | 5,688 | +20.3 | +16.6 | 52.3% | 52.3% | 4.71 |
| yesterday -5% to -10% | last_12m | 5,151 | -5.1 | -2.4 | 49.5% | 50.2% | -1.06 |
| yesterday -10% or worse | last_12m | 782 | -48.4 | -45.7 | 45.8% | 54.2% | -2.78 |

## 3. Three-day moves

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| 3-day return <= -15% | full | 8,482 | +33.4 | +11.0 | 50.8% | 4.96 |
| 3-day return -15% to -10% | full | 20,437 | +18.4 | +8.9 | 51.0% | 6.57 |
| 3-day return >= +15% | full | 11,496 | +0.8 | -3.3 | 49.4% | 0.21 |
| 3-day return <= -15% | last_24m | 2,142 | +10.2 | -6.8 | 49.2% | 0.9 |
| 3-day return -15% to -10% | last_24m | 5,218 | +21.2 | -1.5 | 49.7% | 3.59 |
| 3-day return >= +15% | last_24m | 2,686 | +12.1 | +6.8 | 51.2% | 1.59 |
| 3-day return <= -15% | last_12m | 974 | +27.1 | +9.5 | 50.7% | 1.95 |
| 3-day return -15% to -10% | last_12m | 2,828 | -8.6 | -15.7 | 47.3% | -1.26 |
| 3-day return >= +15% | last_12m | 1,589 | +21.6 | +19.0 | 52.7% | 2.14 |

## 4. 20-day momentum deciles

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| momentum top decile (20d) | full | 232,189 | +1.8 | +2.4 | 50.4% | 3.77 |
| momentum bottom decile (20d) | full | 232,413 | +2.6 | +1.6 | 50.2% | 5.15 |
| momentum top decile (20d) | last_24m | 45,091 | +1.9 | +2.0 | 50.3% | 1.56 |
| momentum bottom decile (20d) | last_24m | 45,118 | -0.1 | +0.0 | 49.7% | -0.11 |
| momentum top decile (20d) | last_12m | 22,591 | +2.8 | -1.0 | 49.6% | 1.56 |
| momentum bottom decile (20d) | last_12m | 22,618 | -6.2 | -5.4 | 48.7% | -3.39 |

## 5. Base rate: share of tradable stock-days that closed above the open

| Year | n | Share up | Mean OC (bps) |
|---|---|---|---|
| 2016 | 176,985 | 52.8% | +10.4 |
| 2017 | 197,800 | 51.4% | +2.6 |
| 2018 | 201,593 | 49.3% | -6.5 |
| 2019 | 205,683 | 52.6% | +6.6 |
| 2020 | 210,633 | 49.7% | +0.6 |
| 2021 | 216,790 | 50.2% | +0.7 |
| 2022 | 218,420 | 50.0% | +1.2 |
| 2023 | 219,746 | 51.6% | +6.1 |
| 2024 | 224,463 | 50.3% | -0.8 |
| 2025 | 224,018 | 51.0% | +4.2 |
| 2026 | 217,089 | 49.0% | -2.5 |

## 6. SPY conditionals

| Condition | Period | n | Mean OC (bps) | Median (bps) | Share up | t |
|---|---|---|---|---|---|---|
| SPY all sessions | full | 2,755 | +1.8 | +5.4 | 53.9% | 1.09 |
| SPY gap >= +0.5% | full | 435 | +8.1 | +22.3 | 59.8% | 1.62 |
| SPY gap <= -0.5% | full | 354 | +5.7 | +7.4 | 53.7% | 0.85 |
| SPY after 3 up days | full | 440 | +1.4 | +4.7 | 52.9% | 0.56 |
| SPY after a -1% day | full | 305 | +6.5 | +1.0 | 51.5% | 0.84 |
| SPY all sessions | last_24m | 501 | -0.1 | +4.5 | 52.1% | -0.03 |
| SPY gap >= +0.5% | last_24m | 82 | -12.1 | -6.4 | 46.3% | -1.14 |
| SPY gap <= -0.5% | last_24m | 71 | +17.4 | +0.9 | 52.1% | 0.87 |
| SPY after 3 up days | last_24m | 76 | +2.0 | +1.7 | 51.3% | 0.31 |
| SPY after a -1% day | last_24m | 63 | +28.5 | +6.4 | 57.1% | 1.27 |
| SPY all sessions | last_12m | 251 | -3.8 | +2.6 | 51.4% | -0.81 |
| SPY gap >= +0.5% | last_12m | 44 | -5.8 | -8.5 | 43.2% | -0.47 |
| SPY gap <= -0.5% | last_12m | 35 | -0.4 | -2.6 | 48.6% | -0.03 |
| SPY after 3 up days | last_12m | 31 | +3.5 | +7.7 | 54.8% | 0.39 |
| SPY after a -1% day | last_12m | 31 | -14.5 | -13.6 | 45.2% | -0.8 |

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
| 2026 | 241 | 51.4% | -3.7 |

_Current index membership (survivorship bias favours longs slightly). Research output, not investment advice._
