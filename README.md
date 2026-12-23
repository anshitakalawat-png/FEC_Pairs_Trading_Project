# Pairs trading on NSE equities

**PNB and Canara Bank · Python · 494 trading sessions**

Can a spread between two Indian banks earn enough to cover trading costs? I screened 113 within-sector pairs and simulated one risk-managed strategy. The portfolio gained **₹226.73 on ₹1,00,000** over two years. Another ₹14.17 in costs per completed trade would have absorbed the gain.

[Read the two-page report](report/PNB_Canara_Report.pdf) · [Open the executed notebook](notebooks/Pairs_Trading.ipynb) · [Inspect the trade log](results/trades.csv)

![Daily mark-to-market PnL for the PNB and Canara Bank spread](figures/cumulative-pnl.png)

## Results

| Measure | Backtest |
|---|---:|
| Test period | 2 Dec 2024 – 30 Nov 2026 |
| Final equity | ₹1,00,226.73 |
| Total return | 0.227% |
| Trades | 16 |
| Win rate | 62.50% |
| Maximum drawdown | 5.160% |
| Annualised Sharpe ratio | 0.054 |
| Transaction costs | ₹1,601.13 |

The 10 short-spread trades gained ₹4,024.49 and the 6 long-spread trades lost ₹3,797.76. With only 16 observations, the difference is tentative. See [daily drawdown](figures/drawdown.png), [individual trade PnL](figures/trade-pnl.png) and the [summary tables](results/).

## Method

1. **Screen.** Use 741 sessions from December 2021 through November 2024 to calculate daily return correlations and Engle–Granger tests for 46 stocks grouped into eight sectors. [Twelve pairs](results/individual-test-passes.csv) had raw p-values below 0.05. None passed Holm correction.
2. **Fit.** Use PNB and Canara Bank as an exploratory case study. The pair had return correlation 0.772, raw p-value 0.017935 and adjusted p-value 1.000. Fit OLS once on formation prices and use the fixed spread `PNB + 15.87993 − 1.23068 × CANBK`.
3. **Signal.** Standardise the spread with a trailing 30-session mean and sample standard deviation. Buy PNB and short Canara when −3.5 < Z ≤ −2. Reverse the legs when 2 ≤ Z < 3.5. Exit a long at Z ≥ −0.5 or Z ≤ −3.5 and a short at Z ≤ 0.5 or Z ≥ 3.5.
4. **Execute.** Trade whole shares at the next open with gross exposure capped at 50% of equity. Charge 0.1% on each leg at entry and exit. Trigger an exit after 15 sessions or a net loss of 2% of entry equity. The next open can produce a larger loss. Wait for a fresh entry after an early exit.
5. **Evaluate.** Mark positions to market at each close and liquidate any remaining position at the final close. Calculate drawdown relative to the running peak. Annualise the daily Sharpe ratio with √252 and assume a zero risk-free rate.

## Run locally

The executed notebook includes tables and figures for offline reading. To recompute, use Python 3.14 and an internet connection for Yahoo Finance. From the repository root, create an environment with `python -m venv .venv`. Activate it with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS or Linux.

```bash
python -m pip install -r requirements.txt
python -m notebook notebooks/Pairs_Trading.ipynb
```

Select the environment's Python kernel and run all cells in order. The notebook writes six CSVs and three PNGs to its working directory. The committed tables in `results/` are snapshots extracted from the displayed notebook outputs. Rounded rows may differ slightly from full-precision totals. Rerun for the complete 113-pair screen and daily portfolio history. Adjusted prices may change when downloaded again.

## Limitations

The screen did not confirm cointegration after multiple testing. I selected the risk controls after examining preliminary results on the same dates. The simulation assumes that both stocks can be borrowed overnight and excludes borrowing costs, slippage and margin constraints. A useful next test would freeze the parameters, add borrowing costs and evaluate a fresh period.

## Data and reading

- [Yahoo Finance](https://finance.yahoo.com/) via [yfinance](https://github.com/ranaroussi/yfinance) for daily adjusted prices and volume
- [QuantInsti – Pairs trading basics](https://blog.quantinsti.com/pairs-trading-basics/)
- [Hudson & Thames – An introduction to cointegration](https://hudsonthames.org/an-introduction-to-cointegration/)
- [Hudson & Thames – The definitive guide to pairs trading](https://hudsonthames.org/definitive-guide-to-pairs-trading/)

Anshita Kalawat · Mathematics and Computing · IIT Guwahati

