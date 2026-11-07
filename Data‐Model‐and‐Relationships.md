# Data Model and Relationships

## Model Overview

The Power BI model should connect the main fact table with a date dimension.

## Main Table

drinking_water_combined

This table contains the generated product, sales, pricing, marketplace and geographic attributes.

## Date Dimension

Create a separate DimDate table based on Order_Date.

Recommended columns:

- Date
- Year
- Quarter
- Month Number
- Month Name
- Day
- Day Name
- Year-Month

## Relationship

DimDate[Date] (1) → (*) WaterSales[Order_Date]

Relationship:
- One-to-many.
- Single-direction filtering.
- Active relationship.

## Date Hierarchy

Year
  → Quarter
    → Month
      → Day

## Sorting

Sort Month Name by Month Number.

## Modelling Recommendations

- Use a dedicated date table.
- Mark it as the date table.
- Use appropriate numeric and date data types.
- Avoid unnecessary bidirectional relationships.
- Validate measures after creating relationships.