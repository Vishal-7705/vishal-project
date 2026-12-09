# End-to-End Supply Chain Analytics

## 📌 Problem Statement
In modern supply chain and e-commerce operations, delayed deliveries and pending order backlogs directly impact customer retention and profitability. This project analyzes the **DataCo Smart Supply Chain** dataset (180,519 line-item rows across 65,752 unique orders) to evaluate delivery performance, sales trends, and category profitability.

## 🛠️ Tech Stack & Tools
* **Language:** Python
* **Data Manipulation & Analysis:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn

## 🔍 Key Business Insights & Recommendations
1. **Shipping Mode & Delivery Risk:** **First Class (95.32%)** and **Second Class (76.63%)** have the highest late delivery rates, whereas **Standard Class (38.07%)** handles the largest volume (39,324 orders) with significantly better on-time performance.
   * *Recommendation:* Audit express shipping carrier partners and revise delivery SLAs.
2. **Category Profitability:** **Fishing**, **Cleats**, and **Camping & Hiking** generate the highest total profit across all product categories.
   * *Recommendation:* Prioritize inventory availability and targeted promotions for these high-margin categories.
3. **Order Fulfillment Bottlenecks:** While **21,716 orders** are `COMPLETE`, a large volume remains stuck in `PENDING_PAYMENT` (14,382), `PROCESSING` (7,901), and `PENDING` (7,321).
   * *Recommendation:* Automate payment reminders and streamline warehouse processing workflows.

## 🔗 Live Notebook
* [View Full Analysis on Kaggle](https://kaggle.com)
