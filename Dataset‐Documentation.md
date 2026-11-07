# Dataset Documentation

## Dataset Name

Synthetic Drinking Water Marketplace Dataset

## Dataset Overview

The dataset is programmatically generated using Python, NumPy and Pandas.

It represents a simulated drinking-water product and marketplace environment.

## Dataset Specifications

| Property | Value |
|---|---|
| Total Rows | 10,000,000 |
| Total Columns | 55 |
| Chunk Size | 250,000 |
| CSV Files | 40 |
| Random Seed | 42 |
| Start Date | 2023-01-01 |
| End Date | 2026-10-25 |
| Unique Row Identifier | Row_ID |
| Synthetic Label | SYNTHETIC |

## Dataset Categories

### Product Information
Product_ID, Product_Name, Brand_Name, Company_Name, Category, Sub_Category.

### Packaging Information
Pack_Size_Label, Volume_ml, Bottle_Count, Total_Volume_L, Packaging_Type, Bottle_Material, Cap_Type.

### Water Attributes
Water_Source, Purification_Method, Water_Type, Mineral_Content_TDS_mg_L, pH_Value.

### Pricing Information
MRP_INR, Selling_Price_INR, Discount_Percent, Price_Per_Litre_INR, Price_Category.

### Seller and Marketplace Information
Seller_Name, Marketplace, Marketplace_URL, Availability.

### Geographic Information
State, City, Region, Manufacturing_State.

### Product and Certification Attributes
Is_Recyclable, Is_Premium_Brand, Is_Alkaline, Is_Sparkling, FSSAI_License_Status, Certifications, Certification_Count.

### Date and Sales Information
Order_Date, Order_Month, Order_Quarter, Order_Year, Day_of_Week, Is_Weekend_Order, Units_Sold, Revenue_INR.

### Additional Analytical Attributes
Estimated_Margin_Percent, Return_Rate_Percent, Synthetic_Record_Flag.

## Dataset Generation Strategy

The dataset is generated in batches of 250,000 records.

10,000,000 / 250,000 = 40 batches.

Each batch is saved as a separate CSV file.

## Output Files

- drinking_water_part_0001.csv
- drinking_water_part_0002.csv
- ...
- drinking_water_part_0040.csv
- dataset_manifest.json

## Important

The generated dataset is synthetic. The product names, companies, brands, seller names, URLs and analytical attributes are generated for demonstration purposes.