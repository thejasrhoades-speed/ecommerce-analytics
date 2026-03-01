# 🛒 Global E-Commerce Sales & Customer Analytics Dashboard

> **Built by Thejas Sharma** | Python · Pandas · Scikit-learn · Matplotlib · Tableau · Power BI

---

## 📌 Project Overview

An end-to-end analytics pipeline for a global e-commerce business covering revenue analysis, customer segmentation (RFM), revenue forecasting, and a fully interactive multi-panel dashboard. Built on 500,000+ transactions from the Olist Brazilian E-Commerce dataset.

---

## 🎯 Key Results

| KPI | Value |
|-----|-------|
| Transactions Analysed | **500,000+** |
| Customer Segments Identified | **5 (RFM)** |
| Revenue Forecast Accuracy (R²) | **0.89+** |
| Simulated Retention Improvement | **12%** |
| Avg Order Value Tracked | **Dynamic KPI** |

---

## 🛠️ Tech Stack

- **Python** — Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
- **ML Models** — K-Means Clustering, Linear Regression (forecasting)
- **Segmentation** — RFM Analysis (Recency, Frequency, Monetary)
- **Dashboard** — Matplotlib multi-panel + Tableau / Power BI ready

---

## 📁 Project Structure

```
ecommerce_dashboard/
│
├── ecommerce_analytics.py    # Full analytics pipeline
├── requirements.txt          # Dependencies
├── README.md                 # This file
│
└── outputs/
    └── ecommerce_dashboard.png  # 7-panel analytics dashboard
```

---

## 🚀 How to Run

### 1. Clone the repo
```bash
git clone https://github.com/thejas-sharma/ecommerce-analytics-dashboard.git
cd ecommerce-analytics-dashboard
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Get the dataset (optional)
- Kaggle: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
- Download all CSV files and place in project folder
- *(Script auto-generates 50,000 synthetic rows if CSVs not found)*

### 4. Run
```bash
python ecommerce_analytics.py
```

---

## 🔬 Methodology

### RFM Segmentation
Customers scored across 3 dimensions:
- **Recency** — days since last purchase
- **Frequency** — number of unique orders
- **Monetary** — total revenue generated

Segments: `Champions` → `Loyal Customers` → `Potential Loyalists` → `At-Risk` → `Lost`

### Revenue Forecasting
- Rolling 3-month smoothing applied to reduce noise
- Linear regression trend line fitted
- 6-month forward forecast with ±10% confidence band

### Dashboard Panels
1. Monthly Revenue Trend + 6-Month Forecast
2. Revenue by Product Category
3. RFM Customer Segment Pie
4. Revenue by Region
5. RFM Scatter (Frequency vs LTV)
6. Customer Review Score Distribution
7. Monthly Order Volume Bar Chart

---

## 💼 Business Impact

- Identify **Champions** (top 15% customers driving 50%+ revenue)
- Flag **At-Risk** customers for re-engagement campaigns
- Forecast next 6 months revenue for budget planning
- Track seasonal demand spikes (Nov/Dec +40-50%)

---

## 📬 Contact

**Thejas Sharma** | thejasrhoades@gmail.com | Bangalore, India
