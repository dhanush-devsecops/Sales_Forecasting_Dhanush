# 📊 Enterprise Sales Forecasting & Anomaly Detection Pipeline

[![Python Version](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Framework-Streamlit-FF4B4B.svg)](https://streamlit.io/)
[![Engine](https://img.shields.io/badge/ML--Engine-XGBoost%20%7C%20SARIMA-green.svg)](https://github.com/dhanush-devsecops)

An end-to-end time-series analytics, forecasting, and anomaly detection system engineered to optimize retail logistics and corporate supply chains. This production-ready repository ingests transaction datasets, isolates operational signals, handles input anomalies via unsupervised machine learning, and deploys a live interactive dashboard tracking forward demand horizons.

---

# 🏗️ System Architecture & Workflow

```text
[Raw Sales Data]
        │
        ▼
[Stationarity Engine (ADF Test)]
        │
        ▼
[Isolation Forest Outlier Cleaning]
        │
        ▼
[Model Cross-Evaluation (SARIMA / Prophet / XGBoost)]
        │
        ▼
[3-Month Forward Projections]
        │
        ▼
[Streamlit Interactive Dashboard]
```

---

# ⚡ Key Core Features

## 1. Advanced Time-Series Engineering & Decomposition

- **Signal Isolation:** Separates continuous sales trajectories into Trend ($T_t$), Seasonality ($S_t$), and Residual Irregularities ($I_t$) using a multiplicative decomposition model.
- **Stationarity Verification:** Performs the **Augmented Dickey-Fuller (ADF) Test** to verify stationarity and automatically applies **First-Order Differencing** when required ($p \le 0.05$).

---

## 2. Multi-Model Forecasting Shootout Engine

The project compares three forecasting approaches over historical validation data.

### 📌 SARIMA
- Captures seasonality effectively.
- Optimized for recurring business cycles.
- Uses seasonal parameters $(P,D,Q)_m$.

### 📌 Facebook Prophet
- Detects yearly trends.
- Handles holidays and calendar effects.
- Robust against missing observations.

### 📌 XGBoost Regressor
- Machine learning regression model.
- Uses lag features for forecasting.
- Handles nonlinear relationships.

---

## 3. Automated Segment Multi-Tracking

Business performance is analyzed independently for multiple operational segments:

- Technology
- Furniture
- Office Supplies
- West Region
- East Region

---

## 4. Dual-Layer Anomaly Detection

### Z-Score Detection
Identifies unusually high or low values based on statistical deviation.

### Isolation Forest
Uses an unsupervised ensemble learning algorithm to identify multivariate anomalies without relying solely on distance from the mean.

---

# 📊 Evaluation Matrix

| Model | MAE | RMSE | MAPE | Characteristics |
|------|------|------|------|----------------|
| SARIMA | Calculated | Calculated | Lowest | Strong Seasonal Forecasting |
| Prophet | Calculated | Calculated | Moderate | Smooth Trend Forecasting |
| XGBoost | Calculated | Calculated | Higher | Conservative Predictions |

---

# 🚀 Setup Guide

## Prerequisites

- Python 3.10+
- Git

---

## Clone Repository

```bash
git clone https://github.com/dhanush-devsecops/Sales_Forecasting_Dhanush.git
cd Sales_Forecasting_Dhanush
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

Required libraries include:

- pandas
- numpy
- matplotlib
- seaborn
- pmdarima
- prophet
- xgboost
- scikit-learn
- streamlit

---

## Launch Application

```bash
streamlit run app.py
```

---

# 🛠 Repository Structure

```text
Sales_Forecasting_Dhanush/
│
├── app.py
├── requirements.txt
├── README.md
├── charts/
│   ├── task3_model_comparison_chart.png
│   ├── task4_segmented_growth_chart.png
│   └── task5_anomaly_detection_chart.png
├── .gitignore
└── dataset/
```

---

# 📈 Workflow

1. Load historical sales dataset.
2. Perform preprocessing.
3. Conduct stationarity analysis.
4. Remove anomalies using Isolation Forest.
5. Train SARIMA, Prophet, and XGBoost.
6. Compare forecasting metrics.
7. Generate 3-month sales forecast.
8. Display insights through Streamlit.

---

# 🎯 Production Recommendations

- Deploy **SARIMA** as the primary production forecasting model because it provides stable seasonal forecasting performance.
- Monitor anomalies using **Isolation Forest** to prevent abnormal transactions from impacting future forecasts.
- Retrain forecasting models periodically as new sales data becomes available.

---

# 📌 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- XGBoost
- Facebook Prophet
- SARIMA
- Streamlit
- Matplotlib
- Seaborn

---

# 📄 License

This project is intended for educational, research, and portfolio purposes.

---

# 👨‍💻 Author

**Dhanush Gundu**

AI & ML Engineer | Data Science | Time Series Forecasting | Machine Learning | Streamlit | Python
