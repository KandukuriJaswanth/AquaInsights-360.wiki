# DAX Measures Documentation

The following are recommended DAX measures for the AquaInsights 360° report.

Replace WaterSales with your actual Power BI table name if different.

## Sales Measures

### Total Revenue

    Total Revenue =
    SUM(WaterSales[Revenue_INR])

### Total Units Sold

    Total Units Sold =
    SUM(WaterSales[Units_Sold])

### Total Records

    Total Records =
    COUNTROWS(WaterSales)

### Total Volume

    Total Volume (Litres) =
    SUM(WaterSales[Total_Volume_L])

### Unique Products

    Unique Products =
    DISTINCTCOUNT(WaterSales[Product_ID])

### Unique Brands

    Unique Brands =
    DISTINCTCOUNT(WaterSales[Brand_Name])

### Unique Companies

    Unique Companies =
    DISTINCTCOUNT(WaterSales[Company_Name])

## Pricing Measures

### Average Selling Price

    Average Selling Price =
    AVERAGE(WaterSales[Selling_Price_INR])

### Average Discount

    Average Discount % =
    AVERAGE(WaterSales[Discount_Percent])

### Revenue per Unit

    Revenue per Unit =
    DIVIDE([Total Revenue], [Total Units Sold], 0)

### Revenue per Litre

    Revenue per Litre =
    DIVIDE([Total Revenue], [Total Volume (Litres)], 0)

## Estimated Profitability

### Estimated Profit

    Estimated Profit =
    SUMX(
        WaterSales,
        WaterSales[Revenue_INR] *
        WaterSales[Estimated_Margin_Percent] / 100
    )

### Estimated Profit Margin

    Estimated Profit Margin % =
    DIVIDE(
        [Estimated Profit],
        [Total Revenue],
        0
    ) * 100

## Product Attributes

### Average Rating

    Average Rating =
    AVERAGE(WaterSales[Rating])

### Average pH

    Average pH =
    AVERAGE(WaterSales[pH_Value])

### Average TDS

    Average TDS =
    AVERAGE(WaterSales[Mineral_Content_TDS_mg_L])

### Average Return Rate

    Average Return Rate % =
    AVERAGE(WaterSales[Return_Rate_Percent])

## Marketplace Measures

### Total Marketplaces

    Total Marketplaces =
    DISTINCTCOUNT(WaterSales[Marketplace])

### Unique Sellers

    Unique Sellers =
    DISTINCTCOUNT(WaterSales[Seller_Name])

### In-Stock Records

    In Stock Records =
    CALCULATE(
        COUNTROWS(WaterSales),
        WaterSales[Availability] = "In Stock"
    )

### In-Stock Record Percentage

    In Stock Record % =
    DIVIDE(
        [In Stock Records],
        [Total Records],
        0
    ) * 100

## Important Notes

- Estimated Profit is calculated from a simulated margin percentage.
- Review_Count should not automatically be summed because it may repeat across generated rows.
- Product ratings are generated attributes, not verified customer feedback.
- Measures must be validated against the actual Power BI model.