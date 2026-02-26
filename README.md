
# 📊 VaR Backtesting Framework (Python)

## 🔎 Overview
This project implements a **99% Historical Value at Risk (VaR) backtesting model** in Python to evaluate the accuracy of a risk model using real market data.

The model is validated using:
- Kupiec Proportion of Failures (POF) Test
- Christoffersen Independence Test
- Christoffersen Conditional Coverage Test
- Basel Traffic Light Classification

---

## 📌 Data
- Instrument: YESBANK.NS
- Source: Yahoo Finance (yfinance API)
- Period: 2020–2026
- Rolling Window: 250 days
- Confidence Level: 99%

---

## ⚙️ Methodology
1. Calculate daily returns
2. Compute 99% Historical VaR (250-day rolling window)
3. Identify violations (Return < VaR)
4. Perform statistical backtesting tests

---

## 🛠️ Tech Stack
Python | Pandas | NumPy | SciPy | Matplotlib | yfinance

---

## 🎯 Key Outcome
Demonstrates practical implementation of regulatory VaR backtesting and connects FRM theory with real-world risk model validation.

---

## 👤 Author
**Mridul Jain, FRM**  
Market Risk | Derivatives | Python for Finance  
Jaipur, India
