
# 🛒 Walmart Sales Forecasting

This project implements a **time-series forecasting pipeline** on the [Walmart Store Sales dataset](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting) using **Python, Pandas, Scikit-learn, and LightGBM**.
The goal is to predict **weekly sales for each store and department**, with special attention to **seasonality, holidays, and lagged sales patterns**.

---

## 📌 Project Overview

* **Dataset**: Walmart sales data (train.csv, features.csv, stores.csv)
* **Objective**: Forecast future weekly sales across stores & departments
* **Key Tasks Completed**:

  * Data cleaning and preprocessing
  * Feature engineering (time features, lags, rolling averages)
  * Regression models (Linear Regression, RandomForest, LightGBM)
  * Model evaluation (MAE, RMSE, actual vs predicted plots)
  * True forward forecast (1–2 weeks beyond the training period)
  * Export predictions as CSV for further analysis

---

## ⚙️ Workflow

1. **Data Preparation**

   * Merged `train.csv`, `features.csv`, and `stores.csv`
   * Handled missing values, holidays, and categorical encoding

2. **Feature Engineering**

   * Time-based features: year, month, week, day-of-week
   * Lag features: previous week, previous month, previous year sales
   * Rolling mean features: 4, 13, and 26-week averages

3. **Modeling**

   * Linear Regression (baseline)
   * RandomForest Regressor (tree-based model)
   * LightGBM Regressor (fast gradient boosting)

4. **Evaluation**

   * Metrics: MAE, RMSE
   * Actual vs Predicted plots (aggregate + per store/department)

5. **Forecasting**

   * Recursive predictions for **1–2 future weeks**
   * Export results to `walmart_future_forecast.csv`

---

## 📊 Results

* **LightGBM** performed best in terms of RMSE and generalisation speed
* Lag features (previous 1, 4, and 52 weeks) were most important predictors
* Forecast captures weekly/seasonal patterns across multiple stores

---

## 🖥️ How to Run

1. Open the Colab Notebook (`Walmart_sales_forecasting.ipynb`)
2. Upload dataset files (`train.csv`, `features.csv`, `stores.csv`)
3. Run the cells in order
4. Model evaluation + plots are generated inline
5. Export forecasts as CSV for further use

---

## 📦 Dependencies

* Python 3.x
* pandas, numpy
* scikit-learn
* lightgbm
* matplotlib

(Automatically installed in Colab notebook setup)

---

## 🚀 Next Steps

* Extend forecasts beyond 2 weeks using external regressors (fuel price, unemployment, etc.)
* Incorporate holiday calendars for improved accuracy
* Experiment with deep learning models (LSTMs, Transformers)

---

## 📜 License

This project is for **educational purposes** .
Dataset courtesy of **Walmart + Kaggle**.

