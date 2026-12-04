# Retail-transactions-and-anomaly-analysis
# Retail Transactions & Ad-Hoc Anomaly Analysis

## 📌 Project Overview
This project consists of two analytical tasks simulating real-world marketing and product analytics requests in e-commerce:
1. **Part 1 — Customer Segmentation & Revenue Analysis:** Cleaning raw online retail transaction logs (`541,909` records), identifying high-frequency customers in Germany (above the 80th percentile), analyzing their top products, and finding the highest-grossing orders.
2. **Part 2 — Ad-Hoc Traffic Anomaly Investigation:** *(In progress)* Evaluating user activity spikes after an influencer marketing campaign and debugging time-series aggregation errors.

## 🛠 Tech Stack
* **Python 3**
* **Pandas** (data deduplication, string filtering, quantile segmentation, revenue aggregation)
* **Seaborn & Matplotlib** (distribution and time-series visualization)

## 🔍 Key Findings (Part 1: Online Retail)
* **Data Cleaning:** Removed **5,268 exact duplicate rows** and **9,251 cancelled transactions** (invoices starting with `'C'`), leaving **527,390** valid purchase records.
* **Top German Buyers (80th Percentile):** Identified **18 high-frequency customers** in Germany whose order count exceeded the 80th percentile threshold (`N`).
* **Most Popular Product:** Excluding delivery charges (`POST`), the most frequently ordered item among top German buyers is product **`22326`** (*Round Snack Boxes Set of 4 Woodland*, ordered **52 times**), followed by **`22328`** (**38 times**) and **`22423`** (**34 times**).
* **Top-5 Orders by Total Revenue:** The highest-grossing orders in the dataset are **`581483`**, **`541431`**, **`574941`**, **`576365`**, and **`556444`**.

## 📂 Repository Structure
* `retail_transactions_analysis.ipynb` — Jupyter Notebook with data preprocessing, segmentation, and revenue calculations.
* `README.md` — Project documentation and key analytical takeaways.

