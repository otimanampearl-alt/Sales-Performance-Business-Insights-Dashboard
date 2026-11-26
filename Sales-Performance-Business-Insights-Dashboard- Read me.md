# 📊 Sales Performance & Business Insights Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)

An interactive Power BI project that analyzes sales performance, product performance, regional trends, and profitability to support better business decisions.

> **Project Type:** Business Intelligence / Sales Performance Analysis
> **Tools:** Excel, Power BI, DAX
> **Dataset:** AI-generated practice dataset

![Dashboard Preview](images/dashboard-preview.png)

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Business Objectives](#-business-objectives)
- [Dataset](#-dataset)
- [Tools & Technologies](#-tools--technologies)
- [Data Preparation & Modeling](#-data-preparation--modeling)
- [DAX Measures](#-dax-measures)
- [Dashboard Features](#-dashboard-features)
- [Key Business Findings](#-key-business-findings)
- [Business Recommendations](#-business-recommendations)
- [Conclusion](#-conclusion)
- [Author](#-author)

---

## 📌 Project Overview

The dashboard helps decision-makers understand:

- Which products and regions contribute most to sales
- How sales change over time
- Where business performance may require attention

The project demonstrates **data cleaning, data modeling, DAX calculations, and business intelligence reporting**.

## 🎯 Business Objectives

The analysis was designed to answer these business questions:

1. Which products generate the highest sales and profit?
2. Which regions contribute most to overall sales?
3. How does sales performance change from month to month?
4. How do actual sales compare with sales targets?
5. Which products and regions may need additional business attention?
6. What actions can the business take to improve sales performance and profitability?

## 🗂️ Dataset

The project uses an AI-generated dataset made up of five tables:

| # | Table | Description |
|---|-------|-------------|
| 1 | **Sales** | Sales transactions, order dates, order status, product IDs, customer IDs, gross sales, net sales, and profit |
| 2 | **Product** | Product information |
| 3 | **Customer** | Customer information |
| 4 | **Target** | Sales target information |
| 5 | **DateTable** | Date table created in Power BI using DAX for time-based analysis |

## 🛠️ Tools & Technologies

| Tool | Use |
|------|-----|
| **Microsoft Excel** | Data cleaning and preparation |
| **Microsoft Power BI** | Data modeling and dashboard development |
| **DAX** | Calculated measures and date table creation |

## 🧹 Data Preparation & Modeling

The dataset was first prepared in Excel before being imported into Power BI. The process included:

- [x] Checking and removing duplicate records
- [x] Identifying and correcting data errors
- [x] Correcting spelling inconsistencies
- [x] Importing the cleaned tables into Power BI
- [x] Creating a dedicated `DateTable` using DAX
- [x] Establishing relationships among the five tables to support analysis across the data model

## 🧮 DAX Measures

| Measure | Purpose |
|---------|---------|
| Total Sales | Calculates total net sales |
| Total Gross Sales | Calculates total gross sales before deductions |
| Total Profit | Calculates total profit |
| Total Target | Calculates the overall sales target |
| Target Achievement % | Measures sales performance against the target |
| Total Orders | Counts distinct order IDs |
| Profit Margin | Calculates profit as a percentage of sales |
| Average Order Value (AOV) | Calculates average sales value per order |
| Completed Sales | Calculates sales from completed orders only |
| Completed Profit | Calculates profit from completed orders only |

The completed-order measures give a more focused view of revenue and profit from orders marked as **Completed**, separate from other order statuses.

## 🖥️ Dashboard Features

- **Four KPI cards:** Total Sales, Total Profit, Total Orders, and Average Order Value
- **Region slicer** for filtering performance by region
- **Product slicer** for filtering performance by product
- **Monthly sales trend** visualization
- **Sales by product and region** comparison
- **Sales by product** visualization

The slicers interact with the dashboard visuals, allowing users to explore performance across different products and regions.

## 🔍 Key Business Findings

### 1. Product Performance

- **Business Laptop** recorded the highest sales and profit, with sales of **₦185,609.50**.
- **Office Laptop** followed as another strong-performing product.
- The business sells **12 products** in total.
- **Wireless Mouse** recorded the lowest sales, followed by **Surge Protector** and **Ink Cartridge**.

### 2. Regional Performance

**South South** recorded the highest overall sales among the regions analyzed.

| Product | Region | Sales |
|---------|--------|-------|
| Office Laptop | Southwest | ₦52,258 |
| Business Laptop | South South | ₦49,489.50 |
| Business Laptop | Northwest | ₦47,481 |

These findings highlight differences in product performance across regions.

### 3. Monthly Sales Performance

**November** recorded the highest monthly sales at **₦52,626.10**.

| Rank | Month | Sales |
|------|-------|-------|
| 1 | November | ₦52,626.10 |
| 2 | July | ₦49,073.45 |
| 3 | October | ₦48,507.45 |

This suggests November had stronger sales performance than the other months analyzed.

### 4. Completed Orders

To distinguish completed transactions from pending, cancelled, and returned orders, two additional measures were created:

| Measure | Value |
|---------|-------|
| Completed Sales | ₦404.01K |
| Completed Profit | ₦86.77K |

These figures are displayed in thousands in Power BI, with Nigerian Naira formatting applied.

## 💡 Business Recommendations

### 1. Improve Inventory Planning
Maintain sufficient stock of Business Laptop because it recorded the highest sales and profit. This helps meet demand and reduces the risk of lost sales due to stock shortages.

### 2. Strengthen Marketing for Low-Performing Products
Investigate why Wireless Mouse, Surge Protector, and Ink Cartridge recorded lower sales. Consider improving product visibility through marketing campaigns, promotional content, and targeted advertising rather than concentrating marketing efforts mainly on laptops.

### 3. Investigate November's Sales Growth
Examine the marketing activities, promotions, and customer demand factors that may have contributed to November's higher sales. Comparing November with July and October could help identify successful strategies to repeat.

### 4. Understand Regional Product Preferences
Investigate why Office Laptop performed strongly in Southwest and why Business Laptop performed well in South South and Northwest. Understanding regional preferences can help develop more effective product and marketing strategies.

## ✅ Conclusion

This project shows how data cleaning, data modeling, DAX, and interactive Power BI visualizations can turn raw sales data into meaningful business insights.

Beyond reporting sales figures, the analysis identifies strong-performing products, regional differences, monthly sales trends, and areas that may need further investigation. The dashboard provides a foundation for more informed decisions around inventory planning, marketing strategy, and sales performance improvement.

## 👤 Author

**Pearl Hilary Otimanam** – Data Analyst

- 💼 LinkedIn: [pearl-otimanam](https://linkedin.com/in/pearl-otimanam-9168b7269)
- 🐙 GitHub: [otimanampearl-alt](https://github.com/otimanampearl-alt)
- 📧 Email: pearlotimanam@gmail.com

---

⭐ If you found this project useful, consider giving the repo a star!
