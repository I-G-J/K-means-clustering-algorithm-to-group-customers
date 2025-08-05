# 🧠 Customer Segmentation using K-Means Clustering

This project applies the **K-Means Clustering algorithm** to segment customers based on their features such as age, income, and spending score. It's a simple yet powerful unsupervised machine learning approach to group customers into meaningful clusters for marketing or analytics purposes.

---

## 📊 Overview

Clustering helps uncover hidden patterns in customer behavior by grouping similar customers together. This project uses:
- Data Preprocessing
- Feature Scaling
- Elbow Method to find optimal clusters
- KMeans clustering
- Data Visualization (Pairplots, Heatmaps)
- Exporting clustered dataset

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn (KMeans, SimpleImputer, StandardScaler)

---

## 📂 Dataset

A sample dataset (e.g., `clustered dataset.csv`) is used with columns like:
- `CustomerID`
- `Gender`
- `Age`
- `Annual Income (k$)`
- `Spending Score (1-100)`

---

## 📌 Steps Performed

1. **Data Cleaning** – Handle missing values using `SimpleImputer`
2. **Feature Engineering** – Convert categorical columns like Gender to numeric
3. **Standardization** – Scale numeric values using `StandardScaler`
4. **Clust**
