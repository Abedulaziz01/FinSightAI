🚀 FinSightAI: Forecasting Financial Markets for Smarter Portfolio Decisions

📌 Project Summary
FinSightAI is the official submission for the GMF Investments Challenge, focused on leveraging time series forecasting and portfolio optimization to enhance investment decision-making. This end-to-end solution includes:

1.       Data Preparation & EDA – Cleaning and exploring historical financial datasets
2.       Forecasting Techniques – Implementing ARIMA, SARIMA, and LSTM models
3.       Trend Projection – Generating 6–12 month forecasts with confidence intervals
4.       Portfolio Strategy – Applying Modern Portfolio Theory (MPT) to optimize risk-return balance
5.       Performance Validation – Backtesting against market benchmarks to assess strategy effectiveness

🎯 Business Goal
Guide Me in Finance (GMF) Investments seeks to empower portfolio managers with data-driven insights for smarter asset allocation. This project analyzes historical trends for:
• TSLA – High-growth, high-volatility equity
• BND – U.S. bond ETF offering portfolio stability
• SPY – Broad exposure to the U.S. equity market
📅 Analysis Period: July 1, 2015 – July 31, 2025
📊 Data Source: Yahoo Finance via

## 📂 Repository Structure

```
FinSightAI/
│
├── scripts/                 # Python scripts for automation
│   └── fetch_data.py        # Download and save historical data
│
├── notebooks/               # Jupyter Notebooks for analysis
│   └── preprocess_eda.ipynb # Data cleaning, EDA, stationarity, risk metrics
│
├── data/                    # Datasets
│   └── financial_data_clean.csv
│
├── figures/                 # Generated plots
│   ├── adj_close_trends.png
│   └── volatility.png
│
├── reports/                 # Reports & submissions
│   └── interim_task1_report.pdf
│
├── requirements.txt         # Python dependencies
└── .gitignore               # Ignored files & folders
```

---

## 📊 Key Features

- **ARIMA / SARIMA** – Classical time series models for forecasting.
- **LSTM** – Deep learning for sequential data prediction.
- **Volatility Analysis** – Rolling statistics & Value at Risk (VaR).
- **Efficient Frontier** – Portfolio optimization with `PyPortfolioOpt`.
- **Backtesting** – Strategy validation against benchmarks.

---
