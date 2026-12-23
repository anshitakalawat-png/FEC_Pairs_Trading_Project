# Statistical Arbitrage Using Cointegration-Based Pairs Trading

## 1. Project Overview

Pairs trading is a statistical arbitrage strategy that seeks to
exploit temporary deviations in the historical relationship
between two financial assets.

This project investigates the effectiveness of a mean-reversion
trading strategy using statistical pair selection, OLS regression,
rolling Z-scores and risk management techniques.

## 2. Objectives

- Identify statistically related stock pairs.
- Analyse correlation and cointegration between stocks.
- Estimate the hedge ratio using Ordinary Least Squares regression.
- Construct a mean-reversion trading strategy.
- Incorporate transaction costs and risk management.
- Evaluate strategy performance through historical backtesting.

## 3. Dataset

| Parameter | Specification |
|---|---|
| Data Source | Yahoo Finance |
| Exchange | NSE |
| Stock Universe | 46 stocks |
| Sectors | 8 |
| Candidate Pairs | 113 |
| Formation Period | December 2021 – November 2024 |
| Testing Period | December 2024 – November 2026 |
| Data Frequency | Daily |
| Total Trading Sessions | 1,235 |

## 4. Methodology

### Pair Selection

All possible intra-sector stock pairs were generated and
evaluated using:

- Pearson Correlation
- Engle-Granger Cointegration Test
- Holm Multiple Testing Correction
- Liquidity Analysis of the Selected Pair

Twelve pairs passed the individual cointegration test at the
5% significance level. However, none remained statistically
significant after Holm correction.

PNB and Canara Bank were selected for exploratory backtesting
based on their economic similarity, strong return correlation
and low unadjusted cointegration p-value.

### Selected Pair

| Parameter | Value |
|---|---|
| Stock A | Punjab National Bank (PNB) |
| Stock B | Canara Bank (CANBK) |
| Sector | Banking |
| Correlation | 0.771914 |
| Cointegration P-value | 0.017935 |
| Holm-adjusted P-value | 1.000000 |
| Hedge Ratio | 1.23068 |
| Intercept | -15.87993 |
| R-squared | 0.98354 |

### Spread Construction

The hedge ratio was estimated using Ordinary Least Squares
(OLS) regression.

The resulting spread is defined as:

$$
S_t = P_{PNB,t} + 15.87993 - 1.23068 P_{CANBK,t}
$$

### Rolling Z-Score

A 30-trading-day rolling window was used to standardise
the spread.

$$
Z_t = \frac{S_t - \mu_t}{\sigma_t}
$$

Where:

- S represents the current spread.
- μ represents the rolling mean.
- σ represents the rolling standard deviation.

## 5. Trading Strategy

| Trading Action | Condition |
|---|---|
| Long Spread | -3.5 < Z ≤ -2 |
| Short Spread | 2 ≤ Z < 3.5 |
| Long Exit | Z ≥ -0.5 |
| Short Exit | Z ≤ 0.5 |
| Long Stop-Loss | Z ≤ -3.5 |
| Short Stop-Loss | Z ≥ 3.5 |

A long spread position involves buying PNB and short-selling
Canara Bank. A short spread position involves the opposite
transactions.

## 6. Risk Management

- Initial capital of ₹1,00,000.
- Maximum gross capital allocation of 50%.
- Capital stop-loss trigger of 2% of entry equity.
- Time-based exit after 15 trading sessions.
- Transaction costs of 0.1% per leg at entry and exit.
- Next-day opening price execution to minimise look-ahead bias.
- Daily mark-to-market portfolio valuation.
- Only one active pair position at a time.
- Re-entry permitted only after a fresh trading signal.

## 7. Backtesting Results

| Performance Metric | Result |
|---|---:|
| Initial Capital | ₹1,00,000 |
| Final Capital | ₹1,00,226.73 |
| Net PnL | ₹226.73 |
| Total Return | 0.227% |
| Total Trades | 16 |
| Winning Trades | 10 |
| Losing Trades | 6 |
| Win Rate | 62.50% |
| Maximum Drawdown | 5.160% |
| Annualised Sharpe Ratio | 0.054 |
| Profit Factor | 1.032 |
| Transaction Costs | ₹1,601.13 |
| Expectancy per Trade | ₹14.17 |

### Cumulative Net PnL

![Cumulative PnL](Cumulative_PnL.png)

### Portfolio Drawdown

![Portfolio Drawdown](Drawdown.png)

### Individual Trade Analysis

![Trade Analysis](Trade_Analysis.png)

## 8. Position Analysis

| Metric | Long Spread | Short Spread |
|---|---:|---:|
| Total Trades | 6 | 10 |
| Net PnL | -₹3,797.76 | ₹4,024.49 |
| Win Rate | 33.33% | 80.00% |
| Average Holding Days | 11.33 | 11.60 |

## 9. Key Findings

- High correlation alone does not establish cointegration.
- Transaction costs significantly reduced overall profitability.
- Short spread positions outperformed long spread positions
  during the testing period.
- The average losing trade exceeded the average winning trade.
- The strategy achieved marginal profitability after
  transaction costs.
- The low Sharpe ratio and limited number of trades provide
  insufficient evidence of a consistent trading advantage.

## 10. Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Statsmodels
- YFinance
- Jupyter Notebook

## 11. Repository Contents

| File | Description |
|---|---|
| Pairs_Trading.ipynb | Complete implementation and backtesting |
| Report.pdf | Detailed project report |
| Pair_Screen.csv | Statistical pair selection results |
| Trade_Log.csv | Individual trade records |
| Portfolio_History.csv | Daily portfolio performance |
| Performance_Metrics.csv | Strategy performance metrics |
| Additional_Metrics.csv | Additional trade-level statistics |
| Position_Analysis.csv | Long and short position analysis |
| Cumulative_PnL.png | Cumulative profit and loss graph |
| Drawdown.png | Portfolio drawdown graph |
| Trade_Analysis.png | Individual trade performance graph |
| requirements.txt | Required Python libraries |

## 12. How to Run

1. Clone or download this repository.
2. Install the required Python libraries using:

   `pip install -r requirements.txt`

3. Open Pairs_Trading.ipynb in Jupyter Notebook or VS Code.
4. Execute all cells sequentially.

An active internet connection is required to download
historical stock data.

## 13. Limitations and Future Scope

### Limitations

- Limited number of completed trades.
- Absence of statistically significant cointegration
  after Holm correction.
- Fixed hedge ratio throughout the testing period.
- Exclusion of borrowing fees, slippage and margin constraints.
- Assumption of overnight short-selling availability.
- Risk management parameters selected after examining
  preliminary results on the same testing period.

### Future Improvements

- Dynamic hedge ratio estimation.
- Walk-forward validation.
- Multi-pair portfolio construction.
- Market regime analysis.
- More realistic transaction cost modelling.
- Independent out-of-sample validation.



**Anshita Kalawat**
B.Tech in Mathematics and Computing  

This project is intended for educational and research purposes.
Historical backtesting results do not guarantee future performance.
