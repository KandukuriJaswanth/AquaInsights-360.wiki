# Data Processing and Validation

## Objective

Prepare the generated dataset for reliable analytical use in Power BI.

## Validation Checks

### 1. Row Count Validation

Expected total records: 10,000,000.

### 2. Column Count Validation

Expected columns per generated batch: 55.

### 3. Row Identifier Validation

Row_ID must be unique across the complete generated dataset.

### 4. Date Validation

Order_Date should fall between:

2023-01-01 and 2026-10-25.

### 5. Numeric Validation

Check:
- Volume_ml
- Bottle_Count
- Total_Volume_L
- Selling_Price_INR
- MRP_INR
- Discount_Percent
- Revenue_INR
- Units_Sold
- Mineral_Content_TDS_mg_L
- pH_Value

### 6. Boolean Validation

Check:
- Is_Recyclable
- Is_Premium_Brand
- Is_Alkaline
- Is_Sparkling
- Is_Weekend_Order

### 7. Synthetic Data Validation

Synthetic_Record_Flag should contain SYNTHETIC.

## Data Preparation for Power BI

1. Import the CSV part files.
2. Combine the files using Power Query Folder connector.
3. Verify column names and data types.
4. Check for null values.
5. Validate Row_ID uniqueness.
6. Create a date dimension.
7. Establish the appropriate relationships.
8. Create DAX measures.
9. Validate totals against source data.

## Important

Validation should be performed against the complete combined dataset, not just a single CSV part.