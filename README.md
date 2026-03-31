The raw cafe sales data in dirty_cafe_sales was reviewed and standardized into an analysis-ready dataset in clean_cafe_sales. The goal was to preserve the original source while creating a cleaner table for reporting and downstream analysis.

1. Kept the original raw dataset unchanged in dirty_cafe_sales for traceability.
2. Reviewed the core transaction fields: Transaction ID, Item, Quantity, Price Per Unit, Total Spent, Payment Method, Location, and Transaction Date.
3. Identified obvious data-quality issues such as blank cells and placeholder values like UNKNOWN and ERROR.
4. Preserved a cleaned transaction table in clean_cafe_sales columns A:H for analysis use.
5. Retained helper columns in I:P to support matching, lookup checks, and validation against raw values.
6. Separated source data from cleaned output to make review and auditing easier.
7. <img width="331" height="305" alt="image" src="https://github.com/user-attachments/assets/e2daa92d-76dd-4700-9906-a80ce2ccd04e" />

