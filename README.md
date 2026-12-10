 Power BI Internship – Task 02
Build Star Schema and DAX

 1. Project Overview
This project is completed as part of the Power BI Internship at **Swynex Technologies**.

The objective of this task is to transform a sales dataset into a structured Star Schema data model and develop DAX measures to calculate Total Sales, Total Cost and Total Profit using Power BI.

The project uses a fictional practice dataset containing 160 records and 7 fields.

 2. Objectives
- Create Date and Product dimension tables.
- Build a Star Schema data model.
- Establish relationships between dimension and fact tables.
- Develop DAX measures for sales and profit calculations.
- Perform validation using normal input, empty input and constraint violation test cases.
- Document the workflow and validation results.

 3. Tools and Technologies
- Microsoft Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)
- Microsoft Excel
- CSV files

 4. Dataset Description

The original dataset contains 160 records with the following 7 fields:

| Field    | Description            |
|----------|------------------------|
| sale_id  | Unique sale identifier |
| date     | Sale date              |
| region   | Sales region           |
| product  | Product name           |
| units    | Number of units sold   |
| price    | Price per unit         |
| cost     | Cost per unit          |
 5. Data Model – Star Schema

The project consists of three tables:

Fact_Sales
- Contains the original sales transactions.
- Includes sale ID, date, region, product, units, price and cost.

Dim_Date
- Contains unique dates.
- Used for date-based analysis.

Dim_Product
- Contains five unique product values.
- Used for product-based analysis.

Relationships
- Dim_Date (1) → Fact_Sales (*)
- Dim_Product (1) → Fact_Sales (*)

Both relationships use single-direction filtering.

 6. DAX Measures

**Total Sales**
```dax
Total Sales =
SUMX(
    Fact_sales,
    Fact_sales[units] * Fact_sales[price]
)
```

**Total Cost**
```dax
Total Cost =
SUMX(
    Fact_sales,
    Fact_sales[units] * Fact_sales[cost]
)
```

**Total Profit**
```dax
Total Profit =
[Total Sales] - [Total Cost]
```

7. Results

The following results were obtained from the Power BI report:

| Measure | Result |
|---|---:|
| Total Sales | 933,826 |
| Total Cost | 94,116 |
| Total Profit | 839,710 |

The calculations were displayed using three Card visuals in Power BI.

 8. Validation and Testing

Three validation cases were performed.

| Test ID | Test Case | Expected Result | Status |
|---|---|---|---|
| T01 | Normal Input | Correct sales, cost and profit calculations | PASS |
| T02 | Missing or Empty Input | Empty dataset handled with zero records | PASS |
| T03 | Constraint Violation | Negative units identified as invalid | PASS |

**Validation Details:**
- T01: Verified the DAX calculations using the original dataset.
- T02: Tested an empty CSV file containing column headers but no data records.
- T03: Tested a negative units value and identified the invalid record using a Power Query custom validation column.

Screenshots were captured as evidence for the validation cases.

 9. Project Workflow

1. Imported the original sales dataset into Power BI.
2. Used Power Query to create Date and Product dimension tables.
3. Prepared the Fact_Sales table.
4. Created relationships between the fact and dimension tables.
5. Developed DAX measures for Total Sales, Total Cost and Total Profit.
6. Created Card visuals to display the calculated results.
7. Performed three validation test cases.
8. Documented the results and saved the Power BI project.

10. Project Deliverables

- Power BI project file (.pbix)
- Original practice dataset (.csv)
- Validation template (.csv)
- Empty input test file
- Invalid input test file
- Model diagram screenshot
- DAX calculation results screenshots
- Validation evidence

 11. Conclusion

This task provided practical experience in data modelling, Star Schema implementation, Power Query transformations and DAX calculations using Microsoft Power BI.

The project demonstrates how raw sales data can be structured into a relational data model and transformed into meaningful business insights through calculated measures and validation.

**Internship:** Power BI Internship  
**Organization:** Swynex Technologies  
**Task:** Task 02 – Build Star Schema and DAX
