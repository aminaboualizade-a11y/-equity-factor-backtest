# Factor Portfolio Backtest (Momentum + Low Volatility)

This project builds and backtests a simple factor-based equity strategy using Python.

## Strategy
- Momentum factor: 63-day return
- Volatility factor: 21-day rolling volatility
- Combine ranks and select Top N stocks monthly
- Equal-weight portfolio held until next rebalance

## Outputs
- data/prices.csv
- data/daily_returns.csv
- data/portfolio_returns.csv
- outputs/cumulative.csv
- outputs/drawdown.csv

## How to run
1) Create venv and install packages
2) Run notebooks/01_factor_portfolio_backtest.ipynb

