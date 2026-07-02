# Customer-Segmentation-Behavioral-Analytics

Data Analysis Report

1\. Problem Statement The objective of this analysis is to perform customer segmentation

using the Online Retail Dataset. The study focuses on identifying key customer groups based

on their purchasing behavior and deriving actionable insights to enhance business strategies.

2\. Methodology

• Data Collection: The dataset was sourced from the UCI Machine Learning

Repository.

• Data Cleaning:

o Removed missing CustomerID values.

o Filtered out negative or zero quantity transactions.

o Converted InvoiceDate to a datetime format for time-based analysis.

• Feature Engineering:

o Created Recency, Frequency, and Monetary (RFM) features.

o Segmented customers based on RFM scores.

• Exploratory Data Analysis (EDA):

o Identified purchasing patterns and trends.

o Analyzed customer segments through statistical summaries and visualizations.

• Machine Learning Model Development:

o Applied clustering techniques (e.g., K-Means) for customer segmentation.

o Evaluated different clustering methods for optimal segmentation.

3\. Results \& Findings

• Key insights:

o The dataset contained 541,909 transactions across multiple countries.

o After cleaning, 397,924 valid transactions were used for segmentation.

o Customers were segmented into different groups based on RFM scores:

▪ VIP Customers (High Recency, High Frequency, High Monetary)

▪ Regular Customers

▪ Churned Customers (Low Recency, Low Frequency, Low Monetary)

• Model performance:

o The optimal number of clusters was determined using the Elbow Method.

o K-Means clustering provided meaningful segmentation of customers.

o Visualizations confirmed distinct customer groups with varying purchasing

behaviors.

4\. Business Recommendations Based on the findings, the following actions are

recommended:

• Targeted Marketing Campaigns:

o Offer exclusive discounts to VIP customers to enhance retention.

o Re-engage churned customers with personalized incentives.

• Inventory Optimization:

o Stock more products preferred by high-value customers.

o Reduce inventory for items with low engagement.

• Customer Loyalty Programs:

o Introduce tier-based rewards for frequent shoppers.

o Provide personalized product recommendations.

• Model Scalability \& Monitoring:

o Implement an automated pipeline for continuous customer segmentation.

o Use real-time data updates to adjust marketing strategies dynamically.

This analysis provides valuable insights into customer behavior, helping the business improve

retention and profitability through data-driven decisions.

