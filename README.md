## Phase 1

### 1. Objective
To quantitatively examine whether key U.S. macroeconomic announcements cause significant intraday volatility spikes in major financial markets — specifically in Gold (XAU/USD), Dollar Index (DXY), S&P 500 (SPX), and Nasdaq 100 (NDX).
Hypothesis
Null Hypothesis (H₀): There is no significant difference in intraday volatility on economic report days versus non-report days.
Alternative Hypothesis (H₁): Intraday volatility is significantly higher on economic report days.

### 2. Methodology

Volatility Metric:
Intraday volatility was computed as the High-Low price range for each asset on every trading day.
Economic Events Considered:
Federal Reserve Interest Rate Decisions (FOMC)
US Gross Domestic Product (GDP) Releases
Non-Farm Payroll (NFP) Reports
Consumer Price Index (CPI) / Core PCE Inflation Data

### 3. Data Preparation
Merged historical economic calendar data with market price data.
Labeled each trading day as a report day or non-report day for each indicator separately.
Statistical Test Used:
Independent t-tests were performed for each asset-indicator pair, comparing the volatility distribution on report days vs. non-report days.

### 4. Results

| Report Type     | S&P 500 (T, P)                   | NASDAQ (T, P)                    | Dollar Index (T, P)              | Gold Index (T, P)                |
|-----------------|----------------------------------|----------------------------------|----------------------------------|----------------------------------|
| Federal Rates   | 4.602, 0.00001                   | 3.823, 0.00010                   | 5.442, 0.00000                   | 4.004, 0.00005                   |
| NFP             | 2.450, 0.00772                   | 1.927, 0.02794                   | 5.774, 0.00000                   | 5.055, 0.00000                   |
| GDP             | 1.852, 0.03304                   | 2.028, 0.02222                   | 2.277, 0.01215                   | 0.366, <span style="color:red;">0.35729</span> |
| CPI (Inflation) | 2.280, 0.01202                   | 1.835, 0.03428                   | 5.736, 0.00000                   | 2.812, 0.00279                   |


## Phase 2

### 1. Objective

To extend the initial statistical analysis on the impact of economic reports on asset price volatility by developing Machine Learning models that predict the magnitude or direction of market movement for S&P 500.

### 2. Background & Phase 1 Summary

In Phase 1, we established through hypothesis testing that the intraday volatility (measured as High-Low range) for the four target assets spikes significantly on key U.S. economic report days, including:

Federal Interest Rate Decisions

US GDP Releases

US Non-Farm Payroll (NFP)

Inflation Reports (CPI/PCE)

The p-values for the difference in volatility on report days versus other days were < 0.05 for all four assets (except for Gold Index because of CPI), confirming a statistically significant relationship.

### 3. Scope of Phase 2

Build and evaluate ML models that:

Classify whether the day will have an abnormal spike in volatility (Classification)

### 4. Key Research Questions

Intraday volatility magnitude prediction

Volatility spike prediction

Most Important features for prediction

### 5. Target Asset

S&P 500

### 6. Dataset Requirements

**Economic Calendar Features:**

- Report Type (Categorical)
- Scheduled Date and Time
- Actual vs Forecast Values (Surprise Factor)
- Previous Report Value
- Time Since Last Report

**Market Features:**

- Previous Day’s High-Low
- Previous Close, Open
- VIX Index (variance - 5 days, 30 days from the trading date)
- Day of Week, Month

**Labels:**

Volatility Spike (1 if HL > 80th percentile, else 0)

### 7. Modeling

Part 1: Predict Volatility Magnitude (Regression)

Models: Random Forest, XGBoost, LightGBM, MLP

Evaluation: RMSE, MAE, R²

Part 2: Classify Volatility Spike (Binary Classification)

Label: 1 if HL > 80th percentile

Models: Logistic Regression, Random Forest, Gradient Boosting (LigthGBM and XGBoost)

Evaluation: Precision, Recall, F1-score, AUC

### 8. Model Interpretability & Feature Importance

Use SHAP values to identify most influential features

Report on impact of specific economic reports and their surprise values

### 9. Deliverables

Cleaned and labeled dataset with economic and market features

Trained models with evaluation results

Visualization of SHAP values and feature importances

Selecting the best model for both regression and classification
