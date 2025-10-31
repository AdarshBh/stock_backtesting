# Stock Backtesting Strategy

This project implements a **quantitative backtesting strategy** for stocks using Python. The strategy combines **RSI**, **Bollinger Bands**, and **Volume Moving Averages** to generate buy and sell signals. It also supports **position averaging** and calculates **cumulative returns using realistic next-day open prices over last 10 years**.

---

## 🚀 Features

- **Indicators Used:**
  - RSI (Relative Strength Index)
  - Bollinger Bands (Upper, Lower, Mid)
  - 20-day Volume Moving Average

- **Trading Logic:**
  - Buy Signal: RSI < 30 AND Close < Bollinger Lower Band AND Volume > 20-day Avg
  - Sell Signal: RSI > 70 AND Close > Bollinger Upper Band
  - Supports **position averaging** (scaling into positions)
  - Trades executed at **next day’s Open price** for realism

- **Performance Metrics:**
  - Multiplicative cumulative return (handles gains/losses correctly)
  - Equity curve plotting
  - Buy/Sell signal visualization on price chart

- **Visualization:**
  - Close price chart with buy/sell markers
  - Cumulative strategy return chart

---

## 📊 Installation

```bash
# Clone the repository
git clone <repo-url>

# Install dependencies
pip install yfinance pandas numpy matplotlib ta
