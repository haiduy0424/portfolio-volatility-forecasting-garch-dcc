# Portfolio Volatility Forecasting: From GARCH(1,1) to Copula-DCC-GARCH

This project aims to forecast the volatility of a three-stock S&P 500 portfolio and test whether modeling time-varying correlations gives better risk forecasts than a single-series model. The work involves statistical testing, univariate and multivariate GARCH modeling, Value at Risk (VaR) backtesting, and dynamic portfolio allocation.

## 1. Supervisor

Le Trung Thanh, PhD - Foreign Trade University, HCMC Campus

## 2. Timeline

Project start to end: November 2024

## 3. Scope of work

Construct an equally weighted portfolio of three stocks from different sectors:

- American Express (AXP) – Financial Services
- PepsiCo (PEP) – Consumer Staples
- Marriott International (MAR) – Hospitality

Perform the analysis in two separate periods:

- **Estimation:** 2014-01-01 to 2020-12-31 (1,762 daily returns)
- **Backtest:** 2021-01-01 to 2023-12-31 (753 daily returns)

Compare Copula-DCC-GARCH with the best univariate model, and dynamic portfolio weights with fixed weights.

## 4. Methodology

### 4.1. Data Collection

- Daily adjusted closing prices retrieved from Yahoo Finance and converted to simple returns.
- Price series aligned on common trading dates, with incomplete dates excluded rather than filled to avoid look-ahead bias, giving 2,516 daily observations per stock.

### 4.2. Statistical Analysis

- Descriptive statistics and correlations calculated for each stock and the portfolio.
- Normality tested with Shapiro-Wilk.
- Autocorrelation and volatility clustering tested with the ACF and Ljung-Box test.

### 4.3. Volatility Modeling

- Three univariate models fitted to the portfolio and compared by AIC and BIC:
  - EWMA (λ = 0.94)
  - GARCH(1,1) with Student's t innovations
  - GJR-GARCH(1,1,1) with Student's t innovations, which lets losses affect volatility more than gains
- Copula-DCC-GARCH model built from scratch, which combines:
  - A GJR-GARCH model for each stock
  - Time-varying correlations from DCC(1,1)
  - A Gaussian copula linking the fat-tailed stock returns

### 4.4. Backtesting and Portfolio Application

- Parameters are fixed at their estimation-period values, and each forecast uses only data up to the previous day.
- One-day 95% VaR is evaluated using:
  - Kupiec test (number of VaR breaches)
  - Diebold-Mariano test (direct comparison of the two models)
  - Alternative VaR assumptions (Student's t distribution and estimated mean)
- Three maximum-Sharpe portfolios are compared: fixed weights, daily dynamic weights, and smoothed dynamic weights.

## 5. Key Results & Insights

### 5.1. Return Characteristics (Estimation Period)

- MAR earned the highest average return but was also the most volatile stock.
- PEP paid best per unit of risk, with a Sharpe Ratio of 0.69, against 0.63 for MAR and 0.34 for AXP.
- Extreme days were far more common than a normal distribution implies, and volatile days came in clusters → a constant-volatility model is not suitable.

### 5.2. Volatility Model Selection

- GJR-GARCH fitted best among the three univariate models on both AIC and BIC.
- A loss raised next-day variance almost eight times as much as a gain of the same size → bad news matters far more than good news.
- Half of a volatility shock remained after about 26 trading days → risk stays high for weeks after a shock.
- The AXP-PEP correlation rose from 0.31 in 2019 to 0.60 in March 2020 → diversification weakened when it was most needed.

### 5.3. VaR Backtesting (Backtest Period)

- Copula-DCC-GARCH had 40 VaR breaches and GJR-GARCH had 45, against about 38 expected. Both pass the Kupiec test.
- The difference between the two models is not statistically significant (p = 0.41) → the more complex model is not proven better.
- Both models fail the test once the estimated average return is included → the results depend on the zero-mean VaR assumption.

### 5.4. Portfolio Allocation (Backtest Period)

- Dynamic weights returned 14.3% a year, against 13.0% for fixed weights, before trading costs.
- The dynamic portfolio traded about 22 times its value per year → a cost of only 0.06% per trade would erase its advantage.
- Smoothing the weights cut trading by about 95%, but the return fell back to 13.0%.
- Simple equal weighting returned 16.7% a year, with higher volatility (20.6% against 17.1% for dynamic weights) → better risk forecasts do not automatically mean higher returns.

## 6. Disclaimer

This project is intended for educational purposes only.
