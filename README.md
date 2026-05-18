# EURUSD M5 Hypothesis Research: What I Tested and Why It Failed

A systematic walk-forward backtesting study of 45 trading hypotheses on EURUSD M5 data
spanning January 2018 to April 2026, conducted as part of proprietary trading research.

---

## Overview

The goal was straightforward: find trading edges on EURUSD M5 that are deployable under
prop firm constraints, specifically a 5% daily loss limit, a 10% maximum drawdown cap,
and a consistency requirement that rules out high-variance strategies even when their
expected value is positive.

I tested 45 hypotheses covering session-based mean reversion, ICT and SMC concepts,
statistical edges, calendar anomalies, pattern recognition, and volatility compression.
Roughly 90% failed out-of-sample validation. This notebook documents all of them in full,
including the signal logic, parameter grid, results tables, equity curves, and a specific
explanation of why each one failed.

Understanding what does not work is as useful as finding what does. Most strategies failed
for a small number of recurring reasons, and those patterns became clear only after testing
enough of them systematically.

---

## Methodology

### Walk-Forward Discipline

Every hypothesis follows the same process. Parameters are selected using in-sample data
only. The out-of-sample period is evaluated exactly once after IS optimization is complete
and never revisited.

| Period | Date Range | Purpose |
|---|---|---|
| In-sample (IS) | January 2018 to December 2021 | Parameter selection via grid search |
| Out-of-sample (OOS) | January 2022 to April 2026 | Single evaluation, reported as-is |

Any result that involves looking at OOS data during development, even indirectly, is
contaminated. The walk-forward split is the only thing that separates a real test from
a sophisticated form of curve fitting.

### Pass Criteria

A hypothesis survived only if all three conditions were met on OOS data:

- Profit factor above 1.20
- Monte Carlo pass rate above 70% across 10,000 simulations, where each simulation
  randomly reorders the trade sequence and checks whether maximum drawdown stayed below 10R
- At least 3 of the 4 OOS calendar years (2022, 2023, 2024, 2025) positive

Any parameter combination also needed at least 25 in-sample trades to be eligible for
selection. None of the hypotheses in this notebook met all three criteria.

### Signal Simulation Rules

Every signal is generated on the close of the signal bar and executed on the open of the
following bar. Within any single bar, the stop loss is checked before the take profit.
If both levels are hit inside the same bar, the trade is recorded as a loss. Higher
timeframe data such as daily high/low is always shifted by one period before being merged
onto the M5 series to prevent lookahead.

### Metrics

| Metric | Definition |
|---|---|
| Profit Factor | Gross profit divided by gross loss |
| Win Rate | Percentage of trades closed at take profit |
| MaxDD | Maximum peak-to-trough drawdown in R-units |
| Sharpe | Annualised ratio of mean daily R to standard deviation |
| MC Pass Rate | Percentage of 10,000 simulations with MaxDD below 10R |
| IS/OOS Decay | (IS PF minus OOS PF) divided by IS PF, expressed as percentage |

---

## Hypotheses Tested

| ID | Strategy | Category |
|---|---|---|
| H01 | PDH/PDL Sweep Fade | Session levels |
| H02 | Silver Bullet FVG | ICT/SMC |
| H03 | Lunch Hour Reversal | Session timing |
| H04 | Pre-NY Trap | Session timing |
| H05 | News Day ORB | Calendar |
| H06 | Dual Thrust | Momentum |
| H07 | Bollinger Band Squeeze Breakout | Volatility |
| H08 | RSI(2) Extreme | Statistical |
| H09 | Previous Day High/Low Breakout | Session levels |
| H10 | 60-Minute Move Reversal | Pattern |
| H11 | VWAP and EMA200 Confluence Touch | Statistical |
| H12 | Asia-Day VWAP Touch | Session timing |
| H13 | Monday London Open Drive | Calendar |
| H14 | London High/Low Reversal at 15:30 | Session timing |
| H15 | Order Block with Market Structure Shift | ICT/SMC |
| H16 | VWAP Directional | Statistical |
| H17 | News Day ORB (variant) | Calendar |
| H18 | Silver Bullet FVG Extended | ICT/SMC |
| H19 | Lunch Hour Reversal (backtest variant) | Session timing |
| H20 | Pre-NY Trap (backtest variant) | Session timing |
| H21 | Frankfurt-London Fade | Session timing |
| H22 | Turnaround Tuesday | Calendar |
| H23 | ADR Reversal | Statistical |
| H24 | Z-Score Mean Reversion | Statistical |
| H25 | London Close RSI Reversal | Session timing |
| H26 | Asian Kill Re-entry | Session levels |
| H27 | Triple Tap (Equal Highs and Lows) | Pattern |
| H28 | Round Number Rejection | Session levels |
| H29 | London-NY Convergence | Session timing |
| H30 | Inside Bar Failure (Hikkake) | Pattern |
| H31 | VDW Breakout | Volatility |
| H32 | Asia Range Extension | Session levels |
| H33 | Monday Follow-Through | Calendar |
| H34 | Exhaustion on M15 | Pattern |
| H35 | M15 Exhaustion Session 07:00-09:00 UTC | Pattern |
| H36 | M15 Exhaustion Session 09:00-13:00 UTC | Pattern |
| H37 | M15 Exhaustion Session 13:00-17:00 UTC | Pattern |
| H38 | M15 Exhaustion Session 17:00-20:00 UTC | Pattern |
| H39 | PDH/PDL Continuation | Session levels |
| H40 | IFVG + Initial Balance | ICT/SMC |
| H41 | Month-End Rebalancing | Calendar |
| H42 | VWAP Deviation with RSI | Statistical |
| H43 | Open Auction Reversal | Session timing |
| H44 | Tuesday/Wednesday Momentum | Calendar |
| H45 | Edgeful Statistical Edges (4 variants) | Statistical |

---

## Key Findings

High IS profit factor on small samples predicts failure, not success. Every hypothesis
with IS PF above 1.5 and fewer than 30 IS trades collapsed OOS.

ICT and SMC concepts produced no systematic edge when implemented with exact algorithmic
rules. The Silver Bullet FVG, Order Block with CHoCH, and IFVG plus Initial Balance all
failed. This does not mean the concepts are wrong, only that they require discretionary
judgment that cannot be systematized on M5 OHLCV data.

Calendar anomalies exist but are statistically hard to isolate. Most calendar-based
strategies produced fewer than 20 trades per year, which is not enough to draw reliable
conclusions.

Monte Carlo stress testing is a necessary filter, not an optional one. Several strategies
passed the OOS PF threshold but failed MC because losses clustered in specific periods
rather than distributing evenly across the equity curve.

The mean-reversion character of EURUSD M5 was the most consistent finding across all
session and pattern families tested.

---

## How to Run

**Data requirement:** EURUSD M5 OHLCV data from 2018 to 2026 in MT5 tab-separated format.

Export from MetaTrader 5:

```python
import MetaTrader5 as mt5
import pandas as pd
from datetime import datetime

mt5.initialize()
rates = mt5.copy_rates_range(
    "EURUSD", mt5.TIMEFRAME_M5,
    datetime(2018, 1, 1), datetime(2026, 4, 27)
)
df = pd.DataFrame(rates)
df['time'] = pd.to_datetime(df['time'], unit='s', utc=True)
df.to_csv("EURUSD_M5.csv", index=False)
```

Alternatively, Dukascopy or TrueFX provide free historical tick data that can be
resampled to M5.

**Install dependencies:**

```bash
pip install pandas numpy matplotlib scipy jupyter
```

**Set the data path** at the top of the notebook:

```python
DATA_PATH = "path/to/your/EURUSD_M5.csv"
```

**Run all cells:** Kernel > Restart and Run All

The notebook is fully self-contained. There are no external module dependencies beyond
the four packages listed above.

---

## Repository Contents

| File | Description |
|---|---|
| `EURUSD_Hypothesis_Research.ipynb` | Main research notebook with all 45 hypotheses |
| `README.md` | This file |

---

## License

MIT License. Use it, fork it, build on it.
