# Stock Risk Analysis

A Python script that analyses a stock's risk and return against a market benchmark.

## Input
- Ticker (for example `JPM` or `TCS.NS`)
- Number of years

## Output
- Closing price chart
- Annualised return and volatility
- Beta and alpha
- Sharpe, Sortino, Calmar and Treynor ratios
- Maximum drawdown
- Value at Risk (90, 95, 99) and expected shortfall (95), on a position of 1,000,000 in the stock's currency

The benchmark is the Nifty 50 for `.NS` stocks and the S&P 500 otherwise.

## How to run
    pip install yfinance plotly pandas numpy
    python my_stock_analysis.py

## Assumptions and limitations
- Risk-free rate is fixed at 7%, which is high for US stocks
- Sortino uses the standard deviation of negative returns only, which differs from the standard downside deviation
- Index benchmarks exclude dividends
- Data comes from Yahoo Finance and may contain errors
- Past performance does not predict future returns
