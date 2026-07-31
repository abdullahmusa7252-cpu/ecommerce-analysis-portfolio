# 🛒 eCommerce Data Analysis — Portfolio Project
(NB: All files was created by using AI Assisted Tools)

**Source:** [Global E-Commerce Dataset (+1M Records, 2024–2026)](https://www.kaggle.com/datasets/akrambelha/global-e-commerce-dataset-1m-records-20242026) by Akram Belhadi on Kaggle  
**Dataset Size:** 1,000,123 rows · 62 columns · 410 MB  
**Data Type:** 100% synthetic (artificially generated, no real personal or commercial data)  
**Tech Stack:** Python · DuckDB · Matplotlib · Pandas · Lovable  

**Goal:** End-to-end analysis pipeline with dashboard validation

---

## 📊 Key Metrics (Verified)

| Metric | Value |
|--------|-------|
| Total Revenue | $403,285,857 |
| Total Profit | $160,946,813 (39.9% margin) |
| Total Orders | 1,000,123 |
| Unique Customers | 991,945 |

---

## 🔍 Dashboard Verification

All dashboard metrics were independently verified against the raw CSV using DuckDB SQL queries.

| Check | Result | Status |
|-------|--------|--------|
| Total Revenue | $403,285,857 | ✅ Exact match |
| Total Profit | $160,946,813 | ✅ Exact match |
| Profit Margin | 39.9% | ✅ Exact match |
| Monthly Revenue (24 months) | All verified | ✅ |
| Top 5 Categories | Electronics → Clothing | ✅ |
| Top 10 Countries | Netherlands #1 at $40.5M | ✅ |

---

## 📈 Key Findings

1. **Revenue is stable** at ~$16–17M/month across 24 full months
2. **Electronics dominates** at $139.9M (34.7% of total)
3. **Profit margin is consistent** at ~39–40% across all categories
4. **Country distribution is uniform** – all top 10 countries within $416K range (consistent with synthetic generation)
5. **Low repeat purchase rate** – 991K unique customers for 1M orders

---

## 📁 Files in this Repository

| File | Description |
|------|-------------|
| `ecommerce_analysis_portfolio.ipynb` | Full Jupyter notebook (code + charts + verification) |
| `ecommerce_analysis_portfolio.pdf` | Exported PDF for easy viewing |
| `ecommerce_dashboard_data.csv` | Aggregated data for dashboard (monthly + category) |
| `ecommerce_by_country.csv` | Top 10 countries by revenue |

---

## 🛠️ How to Reproduce

1. Clone this repository
2. Install dependencies: `pip install duckdb pandas matplotlib`
3. Run the Jupyter notebook

---

## 📎 Live Dashboard

[https://id-preview--4b5389f8-7181-4284-8063-2079a05b07ab.lovable.app/]

---

## ✅ Verification Status

All dashboard numbers have been cross‑checked against the raw 1M+ row dataset. Every metric matches exactly.

**Note:** This dataset is 100% synthetic, generated for educational and portfolio purposes. It does not contain real business data.
