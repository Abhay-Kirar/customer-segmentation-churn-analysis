# IKEA Gifting: Customer Segmentation and Churn Analysis

An end-to-end customer analytics project using **SQL, Python, and Power BI** to identify valuable customers, analyze customer behavior, and uncover churn risks.

**Disclaimer:** IKEA Gifting is a fictional company created for this portfolio project. It is not affiliated with IKEA.

## Business Problem

The business needs to identify its most valuable customers and understand which customers are at risk of churning, enabling targeted retention strategies and data-driven decision-making.

## Business Questions

- Which customers generate the highest revenue?
- Which customer segments contribute the most to overall revenue?
- Which customers are at risk of churning?
- How do revenue and customer retention change over time?
- How do customer segments and business performance vary across countries?

## Project Workflow

### 1. Data Cleaning & Preparation (SQL Server)

- Corrected data types and standardized mixed date formats.
- Removed duplicate rows.
- Validated row counts and data consistency.
- Prepared a clean dataset for further analysis.

### 2. Customer Segmentation & Churn Analysis (Python)

- Performed RFM analysis using Recency, Frequency, and Monetary metrics.
- Calculated customer scores ranging from 1 to 5.
- Segmented 5,881 customers into six groups:
  - Champions
  - Loyal
  - At Risk
  - New
  - Needs Attention
  - Lost
- Identified churn-risk customers based on 90 days of inactivity.

### 3. Interactive Dashboard (Power BI)

Developed an interactive dashboard with three pages:

- **Home:** Dashboard navigation and KPI glossary.
- **Business Overview:** Key business metrics, revenue trends, and customer segment performance.
- **RFM Analysis:** Customer segmentation, segment-level insights, and churn trends.

## Key Business Findings

- **Champions:** Represent approximately 22% of customers while contributing nearly 68% of total revenue.
- **Customer Churn:** The churn rate is 50.86%, highlighting a significant customer retention challenge.
- **Revenue Seasonality:** Revenue peaks in Q4, indicating strong seasonal business performance.

## Tools & Technologies

- **SQL Server:** Data cleaning, transformation, and validation.
- **Python:** Customer segmentation and RFM analysis.
- **Pandas:** Data manipulation and analysis.
- **Jupyter Notebook:** Analytical workflow and experimentation.
- **Power BI:** Interactive dashboard development and visualization.
- **DAX:** KPI calculations and business metrics.

## Author

**Abhay Kirar**

[GitHub Profile](https://github.com/Abhay-Kirar)

