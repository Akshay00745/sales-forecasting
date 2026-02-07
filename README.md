# 📊 Sales Forecasting using Time Series Analysis

## 📌 Project Overview
This project focuses on forecasting daily sales using historical transactional data. 
The goal is to help businesses anticipate future demand and support inventory and 
sales planning decisions using time series analysis.

---

## 🧾 Dataset Description
The dataset contains transactional-level sales records with the following key columns:
- Date
- Total Amount
- Product Category
- Quantity
- Price per Unit
- Customer Details

Daily sales were aggregated using the `Total Amount` column to form a time series.

---

## 🔍 Exploratory Data Analysis
- Visualized daily sales to identify trends and volatility
- Applied rolling mean and standard deviation to assess stationarity
- Performed seasonal decomposition to analyze trend, seasonality, and residuals

---

## ⚙️ Data Preprocessing
- Converted transaction-level data into daily aggregated sales
- Handled missing values
- Applied differencing to achieve stationarity
- Used time-aware train-test split to prevent data leakage

---

## 🤖 Models Used
- **Naive Forecast Model** (Baseline)
- **SARIMA (Seasonal ARIMA)** for capturing seasonality and temporal patterns

---

## 📐 Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

---

## 📊 Results
- SARIMA significantly outperformed the naive baseline model
- The model successfully captured seasonality and overall sales patterns
- High MAPE values were observed due to very low sales days, a known limitation of percentage-based metrics

---

## 💼 Business Insights
- Forecasting helps anticipate demand fluctuations
- Supports better inventory planning and supply chain optimization
- Enables data-driven decision-making for sales strategy

---

## 🚀 Conclusion
Time series models like SARIMA are effective for sales forecasting when seasonality and 
temporal dependencies are present. This project demonstrates a complete workflow from 
raw transactional data to business-ready forecasts.

---

## 🔮 Future Improvements
- Hyperparameter tuning
- Handling outliers and zero-sales days
- Trying Prophet or LSTM for comparison
