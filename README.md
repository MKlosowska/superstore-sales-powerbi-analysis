# Superstore Sales Dashboard – Power BI Project

## Project Overview

This project presents an interactive sales analysis dashboard created in Microsoft Power BI. The report is based on the Superstore Sales dataset and focuses on analyzing sales performance, product categories, customer segments, regions, and shipping efficiency.

The main goal of the project was to create a clear and interactive data visualization report using a structured data model, DAX measures, and multiple dashboard pages.

## Dataset

The project uses the **Superstore Sales Dataset** downloaded from Kaggle. The dataset contains information about customer orders, sales values, product categories, customer segments, regions, states, cities, order dates, shipping dates, and shipping modes.

## Data Model

The data model was prepared using a star schema approach. The main table is a fact table containing sales transactions, while additional dimension tables were created to organize customers, products, and dates.

The model consists of the following tables:

* **FactSales** – main fact table with sales transactions
* **DimCustomer** – customer dimension table
* **DimProduct** – product and category dimension table
* **DimDate** – date dimension table used for time-based analysis

Relationships were created between the fact table and dimension tables using customer ID, product ID, and order date.

## DAX Measures

Several DAX measures were created to support the analysis, including:

* **Total Sales**
* **Total Orders**
* **Total Customers**
* **Average Order Value**
* **Average Delivery Days**
* **Total Products**
* **Total Cities**
* **Total States**

These measures were used in KPI cards, charts, filters, and interactive dashboard elements.

## Dashboard Pages

The Power BI report consists of three dashboard pages.

### 1. Sales Overview

The first dashboard provides a general overview of sales performance. It includes key indicators such as total sales, number of orders, number of customers, and average order value. It also presents monthly sales trends, sales by category, sales by region, and sales by customer segment.

![Sales Overview](screenshots/dashboard_1_sales_overview.png)

### 2. Product & Category Analysis

The second dashboard focuses on product-related analysis. It shows sales by category and sub-category, top products by sales, and the overall contribution of product groups to total sales. This page helps identify which product groups generate the highest sales.

![Product & Category Analysis](screenshots/dashboard_2_product_analysis.png)

### 3. Customer & Shipping Insights

The third dashboard presents customer and shipping-related insights. It includes an analysis of customer segments, top customers by sales, sales by shipping mode, average delivery time by shipping method, and sales by state. This page helps evaluate customer value and shipping performance.

![Customer & Shipping Insights](screenshots/dashboard_3_customer_shipping_insights.png)

## Key Insights

The analysis shows that the Consumer segment generates the highest share of sales. The West and East regions are among the strongest regions in terms of total sales. Technology is one of the leading product categories, while Standard Class is an important shipping mode in the dataset. The report also highlights differences in delivery time depending on the selected shipping method.

## Tools Used

* Microsoft Power BI
* Power Query
* DAX
* Data modeling
* Kaggle dataset
* GitHub

## Project Files

The repository contains:

* `PowerBI_Superstore_Sales_Analysis.pbix` – Power BI report file
* `superstore_sales_dataset.csv` – source dataset
* `README.md` – project description
* `screenshots/` – dashboard screenshots

## Project Purpose

This project was created as a university assignment for data visualization in Power BI. It demonstrates the ability to prepare a data model, create DAX measures, build interactive dashboards, and interpret business data in a clear and structured way.
