# Data Dictionary

## Monthly sales CSV files
- `Order_ID`: Order-line identifier from the source export.
- `Order_Date`: Order date, supplied as text in day-month-year format.
- `Customer_ID`, `Product_ID`, `Store_ID`: Keys for the master tables.
- `Quantity`: Units on the order line.
- `Unit_Selling_Price_INR`: Selling price per unit after discount.
- `Discount_Pct`: Discount fraction (0.10 means 10%).
- `Payment_Method`: Checkout payment channel.
- `Order_Status`: Current order status.

## Master tables
- `Product_Master`: Product name, category, subcategory, list price and unit cost.
- `Customer_Master`: Customer name, segment, city, state and acquisition channel.
- `Store_Master`: Store city, state and region.

## Notes
Monthly exports intentionally contain missing values, invalid dates, inconsistent text and duplicate rows. Investigate blanks rather than automatically converting them to zero. Clearly document the rule used for sales value and included order statuses.