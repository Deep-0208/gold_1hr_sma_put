# Backtest — Gold (PAXGUSD) 1H SMA Breakdown, SHORT

Data: Delta Exchange India, 2026-02-19 18:30 → 2026-11-11 18:30 IST (all history since PAXGUSD listing). Size: 100 contracts = 0.1 oz → $ figures are per 0.1 oz (×10 for 1 oz).

## Data quality

- h1_bars: 6361
- m1_bars: 381582
- h1_gaps: 0
- m1_missing_minutes: 60
- h1_vs_m1_hilo_mismatch: 33
- signals_skipped: {'ENTRY_ABOVE_SL': 1}

## Results

| Scenario | Trades | Target hit | Win rate (net) | Total R | Gross $ | Fees $ | **Net $** | Profit factor | Max DD $ | Worst losing streak |
|---|---|---|---|---|---|---|---|---|---|---|
| Base: live fee 0.01%, spread $0.10 | 176 | 51.7% | 51.1% | +4.16 | +1.36 | 18.41 | **-17.05** | 0.88 | 21.43 | 5 |
| Fee 0.05% (Delta standard futures taker) | 176 | 51.7% | 41.5% | +4.16 | +1.36 | 91.72 | **-90.36** | 0.49 | 91.10 | 9 |
| Fee 0.05% + spread $0.30 | 176 | 51.1% | 41.5% | -1.00 | -0.48 | 91.72 | **-92.20** | 0.49 | 92.94 | 9 |

Avg net win $1.34 | avg net loss $-1.60 | avg hold 3.6 h (max 58.83 h) | SL & target inside the same minute (counted as SL): 0

## By month (base scenario)

| Month | Trades | Win rate | Total R | Net $ |
|---|---|---|---|---|
| 2026-02 | 3 | 0% | -3.00 | -5.94 |
| 2026-03 | 22 | 55% | +1.94 | -10.11 |
| 2026-04 | 25 | 56% | +4.58 | +7.65 |
| 2026-05 | 19 | 53% | +0.89 | -1.13 |
| 2026-06 | 11 | 55% | +1.04 | +2.00 |
| 2026-07 | 14 | 57% | +1.80 | -5.47 |
| 2026-08 | 18 | 39% | -4.35 | -0.74 |
| 2026-09 | 30 | 60% | +5.64 | +2.39 |
| 2026-10 | 27 | 44% | -3.24 | -5.44 |
| 2026-11 | 7 | 43% | -1.14 | -0.26 |

## By SL distance (base scenario)

| Risk (SL − entry) | Trades | Win rate (net) | Total R | Net $ | Fees $ |
|---|---|---|---|---|---|
| < $1 | 2 | 0% | -0.12 | -0.23 | 0.22 |
| $1-3 | 28 | 43% | -5.03 | -4.17 | 2.84 |
| $3-5 | 9 | 56% | +0.69 | -0.73 | 0.92 |
| $5-10 | 38 | 53% | +1.62 | -2.68 | 3.93 |
| $10-20 | 55 | 62% | +13.00 | +14.49 | 5.77 |
| >= $20 | 44 | 43% | -6.00 | -23.73 | 4.73 |

## Not modelled

- Funding payments on overnight holds (perpetual futures).
- Stop-order slippage beyond half the spread, except when a minute opens beyond the level (then fills at that open).
- Historical spreads (constant half-spread used); entry spread guard ($1.20) not applied.