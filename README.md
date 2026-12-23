# Stock Market Analysis and Financial Risk Management Using Python

## Project Overview

This project focuses on analysing the Indian stock market using Python and financial data analysis techniques. It uses historical stock market data to understand stock performance, calculate investment returns, measure financial risk, and analyse portfolio performance.

The project uses three major Indian banking stocks:

- HDFC Bank (HDFCBANK.NS)
- ICICI Bank (ICICIBANK.NS)
- State Bank of India (SBIN.NS)

Historical stock price data is collected using the Yahoo Finance API through the `yfinance` Python library.

## Objectives

The main objectives of this project are:

1. To collect historical stock market data.
2. To calculate daily stock returns.
3. To analyse cumulative returns.
4. To calculate annualized volatility.
5. To compare stock performance using correlation analysis.
6. To calculate Value at Risk (VaR) at 95% and 99% confidence levels.
7. To perform portfolio risk analysis.
8. To conduct stress testing under different market conditions.
9. To visualize financial data using charts and graphs.

## Tools and Technologies Used

- Python
- Jupyter Notebook / Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- yfinance

## Project Methodology

### 1. Data Collection

Historical stock price data is collected from Yahoo Finance for HDFC Bank, ICICI Bank, and SBI.

### 2. Daily Returns Calculation

Daily returns are calculated to understand the percentage change in stock prices from one trading day to the next.

### 3. Cumulative Returns

Cumulative returns help measure the overall performance of a stock over the selected period.

### 4. Annualized Volatility

Volatility measures how much stock returns fluctuate over time. Higher volatility generally indicates higher price fluctuations and uncertainty.

### 5. Correlation Analysis

Correlation analysis identifies the relationship between the daily returns of different banking stocks. A correlation heatmap is used to visualize these relationships.

### 6. Value at Risk (VaR)

Historical Value at Risk is calculated at two confidence levels:

- 95% Confidence Level
- 99% Confidence Level

VaR helps estimate potential portfolio losses over a one-day period based on historical returns.

### 7. Portfolio Analysis

An equally weighted portfolio is created using HDFC Bank, ICICI Bank, and SBI. Portfolio daily returns and portfolio VaR are calculated.

### 8. Stress Testing

Two hypothetical market scenarios are analysed:

- Scenario 1: Equity market prices fall by 15%.
- Scenario 2: Banking stock prices fall by 10%.

The impact of these scenarios on portfolio value and potential losses is calculated and visualized.

## Key Features

- Historical stock market data analysis.
- Individual stock performance evaluation.
- Daily and cumulative return calculations.
- Annualized volatility measurement.
- Correlation heatmap visualization.
- Historical VaR calculation.
- Equally weighted portfolio analysis.
- Financial stress testing.
- Graphical representation of portfolio losses.

## Expected Learning Outcomes

Through this project, I learned how Python can be applied to financial markets, how to analyse stock returns, how to measure investment risk, and how to understand portfolio performance under different market conditions.

## Conclusion

This project demonstrates the practical application of Python in stock market analysis and financial risk management. It provides an understanding of investment returns, market volatility, portfolio diversification, Value at Risk, and stress testing.

The project is useful for students and beginners interested in Financial Technology (FinTech), stock market research, quantitative finance, and risk management.

## Disclaimer

This project is developed for educational and academic purposes only. The analysis is based on historical market data and should not be considered investment advice or a guarantee of future stock market performance.
