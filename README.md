# 🛍️ Customer Segmentation using Online Retail Dataset

> A Data Analysis & Machine Learning project that segments customers based on purchasing behavior using **RFM Analysis** and **K-Means Clustering**.

---

# 📌 Project Overview

Customer segmentation is one of the most effective techniques for understanding customer behavior and improving business decisions.

This project analyzes the **Online Retail Dataset** from the **UCI Machine Learning Repository** to identify meaningful customer groups using purchasing patterns. The insights generated can help businesses improve customer retention, optimize inventory, and create personalized marketing campaigns.

---

# 🎯 Problem Statement

The primary objective of this project is to perform **Customer Segmentation** by analyzing customer purchasing behavior.

The project aims to:

- Identify valuable customer groups
- Understand purchasing trends
- Build customer profiles using RFM Analysis
- Apply Machine Learning clustering techniques
- Generate actionable business recommendations

---

# 📂 Dataset

- **Dataset:** Online Retail Dataset
- **Source:** UCI Machine Learning Repository

### Dataset Summary

| Feature | Value |
|----------|------:|
| Total Transactions | **541,909** |
| Valid Transactions (After Cleaning) | **397,924** |
| Countries | Multiple |
| Analysis Type | Customer Segmentation |

---

# ⚙️ Methodology

The project follows the complete Data Analytics workflow.

## 1️⃣ Data Collection

- Imported the Online Retail Dataset
- Loaded customer transaction records

---

## 2️⃣ Data Cleaning

Performed preprocessing to improve data quality.

✔ Removed missing **CustomerID** values

✔ Removed transactions with:
- Zero Quantity
- Negative Quantity

✔ Converted **InvoiceDate** into DateTime format for time-based analysis.

---

## 3️⃣ Feature Engineering

Created **RFM (Recency, Frequency, Monetary)** features.

### RFM Metrics

| Metric | Description |
|---------|-------------|
| **Recency** | Days since customer's last purchase |
| **Frequency** | Number of purchases made |
| **Monetary** | Total amount spent |

Customers were then scored and grouped using these metrics.

---

## 4️⃣ Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand customer behavior.

### Analysis Included

- Customer purchase distribution
- Revenue analysis
- Purchase frequency
- Spending patterns
- Country-wise transactions
- Statistical summaries
- Data visualizations

---

## 5️⃣ Machine Learning

Applied unsupervised learning techniques for customer segmentation.

### Algorithm Used

- ✅ K-Means Clustering

### Model Evaluation

- Elbow Method
- Cluster Visualization
- Cluster Comparison

The optimal number of clusters was selected using the **Elbow Method**.

---

# 📊 Results & Findings

## Dataset Insights

- 📦 Total transactions: **541,909**
- ✅ Valid transactions after preprocessing: **397,924**
- 🌍 Customers from multiple countries
- 📈 Successfully engineered RFM features

---

## Customer Segments

The analysis identified the following customer groups:

### 👑 VIP Customers

- High Recency
- High Frequency
- High Monetary Value

**Characteristics**

- Frequent buyers
- High spending customers
- Most valuable customers

---

### 🛒 Regular Customers

- Moderate Recency
- Moderate Frequency
- Moderate Spending

**Characteristics**

- Consistent purchasing behavior
- Stable customer base

---

### ⚠️ Churned Customers

- Low Recency
- Low Frequency
- Low Monetary Value

**Characteristics**

- Inactive customers
- Low engagement
- High risk of customer loss

---

# 📈 Model Performance

The clustering model produced meaningful customer segments.

### Highlights

- ✅ Optimal clusters determined using the **Elbow Method**
- ✅ K-Means produced well-separated customer groups
- ✅ Visualizations confirmed distinct purchasing behaviors
- ✅ Segmentation supports business decision-making

---

# 💼 Business Recommendations

## 🎯 Targeted Marketing

- Offer exclusive discounts to VIP customers
- Launch personalized campaigns for regular customers
- Re-engage churned customers using special offers

---

## 📦 Inventory Optimization

- Increase stock for products preferred by high-value customers
- Reduce inventory for low-demand products
- Improve inventory planning using purchasing trends

---

## 🎁 Customer Loyalty Programs

- Introduce tier-based reward systems
- Provide personalized product recommendations
- Offer loyalty points for repeat purchases

---

## 🤖 Model Scalability

To make the solution production-ready:

- Automate the customer segmentation pipeline
- Update customer clusters in real-time
- Continuously monitor customer behavior
- Retrain the clustering model periodically

---

# 📌 Conclusion

This project demonstrates how **RFM Analysis** combined with **K-Means Clustering** can effectively segment customers based on purchasing behavior.

The insights obtained enable businesses to:

- Improve customer retention
- Increase revenue
- Personalize marketing strategies
- Optimize inventory management
- Make data-driven business decisions

Overall, this project showcases how machine learning and data analytics can transform raw transactional data into actionable business intelligence.

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# 📈 Workflow

```text
Dataset
    │
    ▼
Data Cleaning
    │
    ▼
Feature Engineering (RFM)
    │
    ▼
Exploratory Data Analysis
    │
    ▼
K-Means Clustering
    │
    ▼
Customer Segmentation
    │
    ▼
Business Insights & Recommendations
```

---

# ⭐ Project Outcome

✔ Customer Segmentation using RFM Analysis

✔ Customer Clustering using K-Means

✔ Business Insights

✔ Marketing Recommendations

✔ Inventory Optimization Strategies

✔ Scalable Machine Learning Pipeline

---

**Made with ❤️ using Data Analytics & Machine Learning**
