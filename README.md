# 📊 Sales Performance Analysis & Dashboard | Microsoft Excel

## 📌 Project Overview

This project focuses on analyzing sales transaction data and building an interactive Excel dashboard to evaluate business performance throughout 2026.

The objective is to transform raw sales data into meaningful business insights by identifying revenue trends, regional performance, product contributions, and sales channel performance.

![Dashboard Preview](images/Dashboard.png)

## 🎯 Business Questions

- What is the total revenue generated during 2026?
- How many orders and units were sold?
- Which regions generate the highest and lowest revenue?
- Which products and categories contribute the most to sales?
- Which sales channels perform best?
- How does sales performance change month by month?

## 🗂️ Dataset Description

The dataset contains sales transaction records with the following fields:

| Field | Description |
|---|---|
| Order ID | Unique order identifier |
| Date | Transaction date |
| Region | Sales region |
| Sales Channel | Channel through which the order was placed |
| Customer Type | New or returning customer |
| Product Category | Category of the product |
| Product | Product name |
| Salesperson | Responsible salesperson |
| Quantity | Units sold |
| Unit Price | Price per unit |
| Discount | Discount applied |
| Revenue | Revenue generated |

**Dataset period:** January 2026 – December 2026

**Raw records:** 2,005

**Records after cleaning:** 2,000

## 🧹 Data Cleaning & Preparation

Data preparation was performed before analysis to improve data quality and consistency.

Key cleaning activities included:

- Identifying and removing 5 duplicate records.
- Standardizing inconsistent text values (capitalization and extra spaces) in Region, Sales Channel, Customer Type, and Product Category.
- Handling missing values.
- Preparing the dataset for further analysis.

**Tool used:** Microsoft Excel Power Query.

## 📈 Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Total Revenue | $24,52,084 |
| Total Orders | 2,000 |
| Total Quantity Sold | 5,552 units |
| Average Revenue per Order | $1,226 |

## 🔍 Key Business Insights

1. **Product Category:** Computers generated approximately $13.46 lakh, contributing around 55% of total revenue.

2. **Top Product:** Gaming Laptop was the highest revenue-generating product, contributing approximately $4.33 lakh.

3. **Sales Channel:** Online was the leading sales channel, generating approximately $7.92 lakh.

4. **Regional Performance:** North was the highest-performing region, generating approximately $5.62 lakh, while West recorded the lowest revenue at approximately ₹4.21 lakh.

5. **Monthly Performance:** November recorded the highest monthly revenue at approximately $2.74 lakh, while July recorded the lowest at approximately ₹1.51 lakh.

6. **Category Performance:** Office Supplies contributed the lowest category revenue, approximately $16.6 thousand.

## 💡 Recommendations

- Focus marketing and inventory on **Computers**, since they bring about 55% of total revenue.
- Investigate why the **West** region lags behind North and test region-specific offers.
- Plan stronger promotions for low-performing months like **July** and **May**, and prepare stock for the **November** peak.
- Review the role of **Office Supplies**, or bundle them with high-value products to increase their contribution.

## 🛠️ Tools & Skills Demonstrated

- Microsoft Excel
- Data Cleaning and Transformation
- Excel Tables
- PivotTables
- PivotCharts
- Slicers and Interactive Filtering
- KPI Development
- Dashboard Design
- Sales Performance Analysis
- Business Data Interpretation

## 📁 Repository Structure

```text
Sales-Performance-Excel-Dashboard/
│
├── images/
│   └── dashboard.png
├── Raw_Sales_Data.csv
├── Sales_Dashboard.xlsx
└── README.md
```

## ▶️ How to Explore the Project

1. Download `Sales_Dashboard.xlsx` from this repository.
2. Open the workbook in Microsoft Excel.
3. Navigate to the **Dashboard** sheet.
4. Explore the sales performance KPIs and charts.
5. Use the available slicers to interact with the dashboard and filter the analysis.

## 👩‍💻 Author

**Aastha Chhawchharia**

BBA Graduate | Aspiring Data Analyst

🔗 [LinkedIn](https://www.linkedin.com/in/aastha-chhawchharia/)

---

*Created as part of my Data Analyst portfolio.*
