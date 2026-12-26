# Project 01 — E-commerce Sales Data Analytics

## Business scenario
You are a Junior Data Analyst at an e-commerce company operating across nine Indian cities. Management receives monthly order exports and wants a reliable, refreshable reporting dataset. The source files contain data-quality issues.

## Objective
Use Excel Power Query to build a repeatable data-preparation workflow, then use the cleaned output for analysis. Work independently; no pre-cleaned dataset or solution is supplied.

## Supplied files
- `Raw_Data/Monthly_Sales/`: 12 monthly CSV exports for 2025.
- `Raw_Data/Product_Master.csv`: product lookup.
- `Raw_Data/Customer_Master.csv`: customer lookup.
- `Raw_Data/Store_Master.csv`: store lookup.

## Business questions
1. What is the total value of delivered orders by month?
2. Which product categories generate the highest sales value?
3. Which cities and regions contribute most to delivered sales?
4. What are the top 10 products by sales value?
5. How do order statuses vary?
6. Which customer segments contribute most to sales?
7. What is the average order value for delivered orders?
8. Which payment methods are most commonly used?

## Power Query requirements
1. Import all monthly sales files from the folder; do not append manually.
2. Combine the files into one sales query.
3. Inspect data types, blanks, errors, duplicates and inconsistent text.
4. Standardise text and handle invalid/missing values with documented decisions.
5. Decide how duplicate rows should be handled and explain why.
6. Merge sales with relevant master tables using appropriate keys.
7. Create useful calculated columns where appropriate.
8. Load prepared data into Excel or the Data Model.
9. Demonstrate that adding a new monthly CSV and refreshing updates the query.

## Deliverables
- Excel workbook (`.xlsx`) containing Power Query queries and analysis.
- A short explanation in a sheet or separate document covering issues found, cleaning decisions, row handling, merge keys, refresh process and answers to the business questions.

## Constraints
- Do not overwrite raw files.
- Keep raw data unchanged; perform transformations in Power Query.
- Do not delete records just because a field is blank; assess whether they remain usable.
- Distinguish order count from quantity sold.
- State which statuses are included in sales-value analysis.
- Do not assume missing means zero.
- No solutions are included. There is no time limit or daily schedule.