# 🌧️ Mumbai Rainfall Forecasting

Forecasting monthly rainfall in Mumbai using historical data (1901–2021) and machine learning regression models.

---

## 📌 Project Overview

This project analyzes over 120 years of monthly rainfall data for Mumbai, India, and builds predictive models to forecast future rainfall. It combines thorough exploratory analysis with time-series-aware machine learning techniques.

---

## 🎯 Objective

Using historical monthly rainfall records, predict future rainfall amounts — with a focus on understanding seasonal patterns, long-term trends, and monsoon behavior.

---

## 🗂️ Project Structure

```
├── Rainfall_Forecasting_Project.ipynb   # Main notebook
├── Mumbai_Rain_Forecasting.pptx         # Project presentation
└── mumbai-monthly-rains.csv             # Dataset
```

---

## 🔧 Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, SciPy, Matplotlib, Seaborn

---

## 📊 Workflow

1. **Exploratory Data Analysis**
   - 120+ year rainfall time series visualization
   - Monthly seasonality boxplots
   - Annual rainfall distribution & outlier detection
   - Decade-by-decade trend analysis
   - Monsoon contribution analysis (June–September)

2. **Feature Engineering**
   - Cyclic month encoding (sin/cos) to capture seasonal continuity
   - Lag features to capture temporal dependencies
   - Calendar features (year, month)

3. **Model Comparison** — Trained and evaluated 5 models with time-series cross-validation:
   - Seasonal Naive Baseline
   - Ridge Regression
   - Lasso Regression
   - Random Forest ✅ *(best performer)*
   - Gradient Boosting

4. **Forecasting** — Iterative 12-month ahead forecast for 2022 using the best model retrained on the full dataset

---

## 📈 Results

| Metric | Used |
|--------|------|
| MAE | Mean Absolute Error |
| RMSE | Root Mean Squared Error |
| R² | Coefficient of Determination |
| CV | TimeSeriesSplit (5-fold) |

> Full metrics and forecast plots available in the notebook output.

---

## 💡 Key Insights

- Mumbai's monsoon season (June–September) accounts for ~90% of annual rainfall
- Long-term trend analysis shows gradual changes in annual totals over 121 years
- Lag features and cyclic month encoding significantly improve model performance over a naive baseline

---

## 🚀 How to Run

1. Upload `mumbai-monthly-rains.csv` to your Google Colab environment
2. Open the notebook in Google Colab
3. Run all cells in order

---

## 👩‍💻 Author

**Eva Shukla** — Data Science & Machine Learning  
[LinkedIn](https://www.linkedin.com/in/evashukla)
