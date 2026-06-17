# 📈 Stock Market Price Prediction Using LSTM

A Deep Learning project that predicts future stock prices using Long Short-Term Memory (LSTM) networks. The application fetches live stock data from Yahoo Finance and visualizes stock trends with moving averages and predicted prices.

---

## 🚀 Features

- Live Stock Data Fetching using Yahoo Finance
- Stock Price Prediction using Deep Learning (LSTM)
- Interactive Streamlit Web Application
- 50-Day, 100-Day, and 200-Day Moving Averages
- Original vs Predicted Price Visualization
- Supports Any Stock Symbol

---

## 📁 Dataset

Data Source: Yahoo Finance API (`yfinance`)

### Example Stocks
- GOOG (Google)
- AAPL (Apple)
- MSFT (Microsoft)
- HDB (HDFC Bank ADR)
- TSLA (Tesla)

### Time Period
- Start Date: 2016-01-01
- End Date: 2026-06-16

---

## 🤖 Deep Learning Model

### Architecture

| Layer | Units |
|---------|---------|
| LSTM | 50 |
| Dropout | 0.2 |
| LSTM | 60 |
| Dropout | 0.3 |
| LSTM | 80 |
| Dropout | 0.4 |
| LSTM | 120 |
| Dropout | 0.5 |
| Dense | 1 |

### Model Summary

- Total Parameters: 536,285
- Trainable Parameters: 178,761
- Optimizer Parameters: 357,524

---

## 📊 Visualizations

### Price vs MA50
Displays stock closing price against the 50-day Moving Average.

### Price vs MA50 vs MA100
Compares stock price with 50-day and 100-day Moving Averages.

### Price vs MA100 vs MA200
Long-term trend analysis using 100-day and 200-day Moving Averages.

### Original Price vs Predicted Price
Compares actual stock prices with model predictions.

---

## 💻 Streamlit Application

The app allows users to:

- Enter any stock symbol
- View historical stock data
- Analyze moving averages
- Predict future stock prices
- Compare actual vs predicted values

The Streamlit application loads a trained LSTM model and downloads stock data dynamically using Yahoo Finance. :contentReference[oaicite:0]{index=0}

---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- LSTM Neural Networks
- NumPy
- Pandas
- Matplotlib
- Streamlit
- Yahoo Finance API (yfinance)
- Scikit-learn

---

## Author
Ram Vilas