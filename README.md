# Retail Transactions & Ad-Hoc Anomaly Analysis

## 📌 Project Overview
This project consists of two analytical tasks simulating real-world marketing and product analytics requests in e-commerce:
1. **Part 1 — Customer Segmentation & Revenue Analysis:** Cleaning raw online retail transaction logs (`541,909` records), identifying high-frequency customers in Germany (above the 80th percentile), analyzing their top products, and finding the highest-grossing orders.
2. **Part 2 — Ad-Hoc Traffic Anomaly Investigation:** Evaluating user transaction behavior (`5,315` records) following an influencer marketing campaign, building minute-level pivot tables, and debugging a timestamp aggregation bug.

## 🛠 Tech Stack
* **Python 3**
* **Pandas** (data deduplication, string filtering, quantile segmentation, pivot tables, datetime feature engineering)
* **Seaborn & Matplotlib** (distribution and time-series visualization)

## 🔍 Key Findings & Insights

### Part 1: Online Retail (`trans_data.zip`)
* **Data Cleaning:** Removed **5,268 exact duplicate rows** and **9,251 cancelled transactions** (invoices starting with `'C'`), leaving **527,390** valid purchase records.
* **Top German Buyers (80th Percentile):** Identified **18 high-frequency customers** in Germany whose order count exceeded the 80th percentile threshold (`N`).
* **Most Popular Product:** Excluding delivery charges (`POST`, 213 records), the most frequently ordered item among top German buyers is product **`22326`** (*Round Snack Boxes Set of 4 Woodland*, ordered **52 times**), followed by **`22328`** (**38 times**) and **`22423`** (**34 times**).
* **Top-5 Orders by Total Revenue:** The highest-grossing orders in the dataset are **`581483`**, **`541431`**, **`574941`**, **`576365`**, and **`556444`**.

### Part 2: Ad-Hoc Campaign & Anomaly Analysis (`transaction_data.csv` & `transaction_data_updated.csv`)
* **Transaction Status & User Activity:** Across **56 unique users** (`0` missing values), **69.5%** of transactions were `successfull` (`3,692`), **30.5%** were `cancelled` (`1,619`), and only **0.08%** (`4`) resulted in `error`. Users averaged **65.93** successful transactions (median: **64**, range: **46–82**).
* **Debugging the False Traffic Drop:** Initial minute-by-minute aggregation showed a sharp ~50% drop in transactions after minute 29. Investigation revealed that the `minute` column extracted only the minute of the hour (`0–59`) across a **90-minute** observation window (`00:00` to `01:29`), causing minutes `0–29` to double-count events from both hours.
* **Fix:** Engineered `true_minute` (`hour * 60 + minute`), confirming uniform user activity across the entire 90-minute period.

## 📂 Repository Structure
* `Retail.ipynb` — Jupyter Notebook containing full analysis, visualizations, and debugging steps.
* `trans_data.zip` — Compressed dataset for Part 1.
* `transaction_data.csv` & `transaction_data_updated.csv` — Datasets for Part 2.
* `README.md` — Project documentation and key analytical takeaways.
