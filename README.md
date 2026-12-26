# E-commerce Sales Data Analytics — Excel

An end-to-end Excel data analytics project analysing 2025 e-commerce order data across nine Indian cities. The project uses **Power Query**, **Power Pivot**, **DAX**, PivotTables and an interactive Excel dashboard.

## 📊 Dashboard Preview

![E-commerce Sales Analytics Dashboard](03_Dashboard/Analysis_Dashboard.png)

## Business objective

Build a reliable, refreshable reporting dataset from 12 monthly order exports, investigate source-data quality issues, and answer practical business questions about sales performance.

## Business questions

1. What is the total value of delivered orders by month?
2. Which product categories generate the highest sales value?
3. Which cities and regions contribute most to delivered sales?
4. What are the top 10 products by sales value?
5. How do order statuses vary?
6. Which customer segments contribute most to sales?
7. What is the average order value for delivered orders?
8. Which payment methods are most commonly used?

## Tools and techniques

- **Excel** — analysis, PivotTables and dashboard
- **Power Query** — folder-based import, combining monthly CSV files, data cleaning and transformations
- **Power Pivot / Data Model** — relational data modelling
- **DAX** — calculated measures and KPI calculations

## Project structure

```text
01_Raw_Data/
  Customer_Master.csv
  Product_Master.csv
  Store_Master.csv
  Monthly_Sales/
    sales_2025_01.csv ... sales_2025_12.csv
02_Reports/
  Version_1.0/
    analysis.xlsx
    DATA_DICTIONARY.md
    PROJECT_BRIEF.md
```

## Key reported results

The current workbook reports the following results for delivered orders:

| KPI | Result |
|---|---:|
| Delivered revenue | ₹20,199,523.35 |
| Total profit | ₹6,705,273.35 |
| Profit margin | 33.20% |
| Delivered orders | 4,413 |
| Average order value | ₹4,577.28 |
| Delivery rate | 88.35% |
| Top category | Electronics |
| Top contributing city | Kolkata |
| Top contributing region | South |

These are the results currently recorded in the workbook and project progress notes.

## Data and status definitions

The source project contains 12 monthly CSV exports for 2025 and three master tables (customers, products and stores). The workbook includes the prepared data and reporting sheets.

Delivered orders are used for completed-sales revenue and profit KPIs. Other order statuses are analysed separately where relevant. Refer to the project brief and data dictionary for the assignment requirements and field definitions.

## Refreshability

The intended Power Query workflow imports monthly files from a folder. Add a new monthly CSV that follows the source structure and refresh the workbook to update the combined query.

## Current project status

The analysis and dashboard have been built. Final technical verification of the workbook—including Power Query steps, data model relationships, DAX measures and slicer behaviour—is still in progress.

---
This repository is maintained as a learning and portfolio project.
