American-Coffee-shop-dashboard
# ☕ American Coffee Shop Sales Dashboard | Power BI

## 📊 Project Overview

This project involved transforming a messy point-of-sale dataset into an interactive sales dashboard for a fictional multi-location coffee shop chain, American Coffee Shop.

Using Microsoft Power BI, I cleaned and transformed the raw dataset, created calculated columns and DAX measures, established data relationships, and designed a dashboard to help business owners understand sales performance across products, cities, store locations, categories, and dayparts.

The goal was to turn raw sales data into meaningful business insights through data visualization and reporting.

## 🎯 Project Objectives

- Clean and transform raw sales data using Power Query.
- Remove duplicate records and columns.
- Handle missing values and standardize inconsistent text entries.
- Create calculated columns and measures using DAX.
- Build a data model with a one-to-many relationship.
- Develop an interactive dashboard with KPIs, charts, and slicers.
- Identify sales trends and patterns to support business decision-making.

## 🛠️ Tools & Technologies

- **Microsoft Power BI** – Data modeling, visualization, and dashboard development.
- **Power Query** – Data cleaning and transformation.
- **DAX (Data Analysis Expressions)** – Calculated columns and measures.

## 🧹 Data Cleaning & Transformation

The original dataset contained duplicate columns, duplicate transactions, missing values, inconsistent text formatting, and fields requiring data type corrections.

Using Power Query, I performed the following transformations:

- Removed the duplicate `City_Duplicate` column.
- Removed duplicate records using `Transaction_ID`.
- Applied Trim to text columns to eliminate unnecessary whitespace.
- Standardized text formatting using Capitalize Each Word.
- Replaced missing values:
  - City, State, Product, and Payment Method → "Unknown"
  - Member → "No"
  - Quantity → 1
- Assigned appropriate data types to each column, including Text, Date, Decimal Number, and Whole Number.
- Loaded the cleaned dataset into the Power BI data model.

## 🧮 DAX Calculations

I created two calculated columns, three measures, and one calculated table.

**Calculated Columns**

Sales Category:
```dax
Sales Category =
IF(
    'Coffee Sales'[Total_Sales] >= 10,
    "High Value",
    "Standard"
)
```

Price Category:
```dax
Price Category =
IF(
    'Coffee Sales'[Unit_Price] >= 5,
    "Premium",
    "Regular"
)
```

**Measures**

Total Sales:
```dax
Total Sales =
SUM('Coffee Sales'[Total_Sales])
```

Total Quantity:
```dax
Total Quantity =
SUM('Coffee Sales'[Quantity])
```

Average Sales:
```dax
Average Sales =
AVERAGE('Coffee Sales'[Total_Sales])
```

**Calculated Table**

Store List:
```dax
Store List =
DISTINCT('Coffee Sales'[Store_Location])
```

**Data Modeling**

Created a one-to-many (1:*) relationship between the `Store List` and `Coffee Sales` tables using `Store_Location`.

## 📈 Dashboard Features

The dashboard includes five KPI cards, six visualizations, and two interactive slicers.

**Key Performance Indicators (KPIs)**

- Total Sales
- Total Quantity Sold
- Average Sales
- Transaction Count
- Average Unit Price

**Visualizations**

| Visualization | Business Question |
|---|---|
| Bar Chart – Sales by City | Which cities generate the highest sales? |
| Bar Chart – Quantity by Product | Which products have the highest quantity sold? |
| Column Chart – Sales by Daypart | How are sales distributed throughout the day? |
| Donut Chart – Sales by Category | Which category generates more sales? |
| Line Chart – Sales by Month | How do sales change over time? |
| Bar Chart – Sales by Store Location | Which store locations generate the highest sales? |

**Interactive Filters**

- City slicer
- Category slicer

Both slicers allow users to dynamically filter the dashboard and explore sales performance across different locations and product categories.

## 💡 Key Insights

Based on the dashboard results:

- **Top-performing cities:** Seattle and Chicago generated the highest sales among the cities displayed.
- **Best-selling products by quantity:** Blueberry Muffin, Espresso, and Latte ranked highest in quantity sold.
- **Peak sales period:** Morning had the highest sales, followed by afternoon and evening.
- **Category performance:** Beverages accounted for approximately 68.73% of total sales, while food accounted for 31.27%.
- **Store performance:** The Downtown location significantly outperformed Market St and Uptown.
- **Monthly performance:** January generated higher sales than February in the displayed dataset.

These findings demonstrate how sales data can help identify high-performing products, locations, and purchasing patterns.

## 🖥️ Dashboard Preview

![American Coffee Shop Sales Dashboard](dashboard-preview.png)

## 📁 Project Deliverables

- `American_Coffee_Shop_Sales_Dashboard.pbix` – Completed Power BI dashboard and data model.
- `dashboard-preview.png` – Screenshot of the completed dashboard.
- `README.md` – Project documentation.

## 📚 Learning Outcomes

Through this project, I gained hands-on experience with:

- Data cleaning and transformation using Power Query.
- Creating calculated columns and measures with DAX.
- Understanding the difference between calculated columns and measures.
- Building relationships between tables in Power BI.
- Designing KPI cards and interactive visualizations.
- Using slicers to create dynamic reports.
- Translating raw business data into actionable insights.

---

**Project Type:** Data Analytics | Power BI Lab  
**Program:** ImpactTek IT Training – Data Analytics Program  
**Tool:** Microsoft Power BI
