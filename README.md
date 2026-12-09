# End-to-End Supply Chain Delivery Risk & Sales Modeling

## 📌 Problem Statement
In modern supply chain and quick-commerce operations, delayed deliveries directly lead to customer churn and revenue loss. This project analyzes large-scale supply chain data (`DataCo Smart Supply Chain`) to predict sales performance and identify key drivers behind late delivery risks.

## 🛠️ Tech Stack & Tools
- **Language:** Python
- **Data Manipulation & Analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn (Regression & Classification Models, PCA)

## 🔍 Key Workflow
1. **Data Cleaning & Preprocessing:** Handled missing values, corrected encoding issues, and split relational schemas (Customer, Order, Product, Department, Shipping).
2. **Feature Engineering:** Extracted temporal features (Day, Month, Year) and applied One-Hot Encoding & Standardization.
3. **Dimensionality Reduction & Modeling:** Applied PCA to manage high dimensionality and built predictive models for regional sales and delivery risk analysis.

## 📊 Key Insights
- Shipping modes and regional logistics bottlenecks play the most critical role in delivery delays.
- Separating regional datasets improves model generalization for demand forecasting.
