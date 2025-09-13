# Multi-Asset Volatility Modeling using GARCH, ARCH and EWMA

This project implements and compares four volatility models — **Realized (rolling), EWMA, ARCH(1), and GARCH(1,1)** — across multiple asset classes such as equities, commodities, FX, and bonds using 20+ years of historical data.

---

## 📚 Overview

Volatility is a key measure of financial risk. Traditional risk management and derivatives pricing models often assume constant volatility, but in reality volatility clusters and changes over time. This project demonstrates how different models estimate and forecast volatility across various markets.

---

## 🛠 Features

- **Automated data download** from Yahoo Finance for user-selected tickers (e.g., SPY, QQQ, GLD, USO, TLT, EURUSD=X).
- **Log return computation** with annualized realized volatility over a rolling window.
- **EWMA model** for exponentially weighted volatility estimation.
- **ARCH(1) and GARCH(1,1)** models to capture volatility clustering and persistence.
- **Visualization** of model outputs to compare historical vs forecasted volatility.
- **Export** of results to CSV and PNG for further analysis.

---

## 📊 Models Implemented

| Model | Key Idea |
|-------|----------|
| Realized Volatility | Rolling standard deviation of past log returns. |
| EWMA | Weighted history of squared returns (λ ~0.94). |
| ARCH(1) | Variance today depends on yesterday’s squared return. |
| GARCH(1,1) | Variance today depends on both yesterday’s variance and squared return (industry standard). |

---

## ⚙️ Usage

1. Install requirements:
   ```bash
   pip install yfinance arch matplotlib pandas numpy
