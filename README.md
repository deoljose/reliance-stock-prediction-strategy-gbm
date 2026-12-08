# Reliance Stock Prediction, Trading Strategy & GBM Simulation

Predict next-day closing price of Reliance Industries using Machine Learning, backtest a trading strategy, and simulate future prices.

## What I Built
1. Predicted next-day Reliance closing price using Random Forest & XGBoost
2. Built Price-Based Buy / Sell Strategy and compared with Buy & Hold
3. Simulated 200 future price paths for 60 days using Geometric Brownian Motion (GBM)

## Dataset
- Stock: RELIANCE.NS (Reliance Industries)
- Source: Yahoo Finance (yfinance)
- Period: 2021 - 2026
- Rows: 1259 -> 1238 after cleaning

## Features Used
- Daily Return
- SMA 20, SMA 50
- RSI 14
- Volatility (5-day rolling)
- Volume Change

## Models Compared
| Model | MAE | RMSE |
| --- | --- | --- |
| Random Forest (200 trees) | 20.16 | 26.77 |
| XGBoost | 20.?? | 28.?? |

Winner: Random Forest - lower error, better predictive accuracy

## Trading Strategy
- Signal: Buy if Predicted Price > Current Price, else Sell
- Starting Capital: ₹1,00,000
- Result: Price-Based Strategy beat Buy & Hold in backtest

## Future Simulation - GBM
- Method: Geometric Brownian Motion
- Simulations: 200 paths
- Horizon: 60 days

## Tech Used
Python, yfinance, Pandas, NumPy, Matplotlib, Scikit-Learn, XGBoost

## How to Run
1. Open notebook in Google Colab
2. Run all cells
3. No extra setup needed
