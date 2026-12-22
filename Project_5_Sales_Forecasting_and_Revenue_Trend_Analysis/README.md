# Sales Forecasting & Revenue Analysis

A Power BI dashboard for analysing sales revenue, units sold, regional and product performance, year-over-year growth, and monthly revenue trends with a forecast. The project uses a synthetic dataset for a fictional consumer electronics retailer.

## Project Overview

This project analyses 24 months of sales data across three regions and five products. It brings together revenue and unit-sales KPIs, compares performance by region and product, and visualizes monthly revenue trends to support forecasting and business planning.

The workbook's guidance specifies that revenue should be aggregated by month before forecasting the monthly total.

## Files

| File | Description |
|---|---|
| `Sales_Forecasting_Revenue_Analysis.pbix` | Power BI report containing the sales analysis and monthly revenue forecast visuals. |
| `02_Sales_Forecasting_Revenue_Dataset.xlsx` | Excel workbook containing the sales source data and guidance. |

## Dataset

The Excel workbook contains two worksheets:

- **`Sales_Data`** — 360 monthly region-and-product records.
- **`Read_Me`** — scenario, coverage, KPI, forecasting, and visualization guidance.

### Fields in `Sales_Data`

| Field | Description |
|---|---|
| `Month` | Month represented by the sales record. |
| `Region` | Sales region. |
| `Product` | Product category. |
| `Units_Sold` | Number of units sold. |
| `List_Price_INR` | List price per unit in Indian rupees. |
| `Discount_Rate` | Discount rate applied. |
| `Net_Unit_Price_INR` | Unit price after discount. |
| `Sales_Revenue_INR` | Revenue for the row, in Indian rupees. |

### Dataset Coverage

| Metric | Value |
|---|---:|
| Date range | January 2024 – December 2025 |
| Months | 24 |
| Regions | 3 |
| Products | 5 |
| Source records | 360 |
| Units sold | 14,071 |
| Total sales revenue | ₹28,91,33,840.80 |
| Average monthly revenue | ₹1,20,47,243.37 |

Regions: East, North, and South.

Products: Headphones, Laptop, Smartphone, Smartwatch, and Tablet.

The dataset contains 15 rows per month (3 regions × 5 products), with no blank values in the eight source fields.

> **Data note:** The workbook describes the scenario as a fictional consumer electronics retailer. The data is synthetic and intended for learning and portfolio demonstration, not as verified sales from a real company.

## Data Validation

The supplied Excel workbook was checked:

- The `Sales_Data` worksheet contains 360 data rows, matching 24 months × 3 regions × 5 products.
- All 24 months from January 2024 through December 2025 are present.
- Each month has 15 region-and-product combinations.
- No blank values were found in the eight source columns.
- `Sales_Revenue_INR` matches `Units_Sold × Net_Unit_Price_INR` to the nearest paise for every inspected row.

### Year-over-Year Revenue

Calculated from the supplied Excel data:

| Year | Revenue |
|---|---:|
| 2024 | ₹13,58,18,297.24 |
| 2025 | ₹15,33,15,543.56 |

The resulting year-over-year revenue growth from 2024 to 2025 is **12.88%**.

## Dashboard Features

The Power BI report includes:

- **KPI cards:** Total Revenue, Total Units Sold, YoY Growth, and Average Monthly Revenue.
- **Monthly Revenue Trend & Sales Forecast:** Visualizes historical monthly revenue and the forecast.
- **Revenue Contribution by Region:** Compares revenue across East, North, and South.
- **Product-wise Revenue Analysis:** Compares revenue across the five product categories.
- **Monthly Units Sold Trend:** Tracks unit sales over time.
- **Interactive slicers:** Region and Product.

The report visuals reference the `Sales_Data` table and measures such as `Total Revenue`, `Total Units Display`, `YoY Growth`, and `Average Monthly Revenue`. The time-series visuals also reference a model date table named `Date_Table`.

## Dataset and Power BI Compatibility Check

The supplied Excel workbook and PBIX report were inspected together.

- The Excel source worksheet is named `Sales_Data`, and the report visuals reference the matching `Sales_Data` model table.
- The report references source fields present in Excel, including `Region`, `Product`, and the sales measures built from the source data.
- The monthly trend and forecast visual also references `Date_Table`, a model-side date table used for time-based analysis.
- The report's KPI measures include `Total Revenue`, `Total Units Display`, `YoY Growth`, and `Average Monthly Revenue`, consistent with the workbook's stated KPIs.

**Compatibility result:** The workbook and report are structurally consistent: the report uses the matching sales source table, with a separate date table for time-based analysis. The Excel data has also passed row-count, date-coverage, completeness, and revenue-calculation checks. This does not independently reproduce or verify every forecast value stored or rendered by the PBIX.

## Tools Used

- Microsoft Power BI
- Microsoft Excel

## Repository Structure

```text
Project-05-Sales-Forecasting-Revenue-Analysis/
├── README.md
├── Sales_Forecasting_Revenue_Analysis.pbix
├── 02_Sales_Forecasting_Revenue_Dataset.xlsx
└── Screenshots/
    ├── dashboard-overview.png
    ├── revenue-forecast.png
    └── product-region-analysis.png
```

Add your dashboard screenshots to the `Screenshots` folder. Update the image filenames in the preview section if your screenshot names differ.

## Dashboard Preview

<!-- Add screenshots to the Screenshots folder, then uncomment and update these lines. -->

<!--
![Dashboard Overview](Screenshots/dashboard-overview.png)

![Revenue Forecast](Screenshots/revenue-forecast.png)

![Product and Region Analysis](Screenshots/product-region-analysis.png)
-->

## How to Open

1. Download `Sales_Forecasting_Revenue_Analysis.pbix`.
2. Open it using Microsoft Power BI Desktop.
3. If Power BI requests the source workbook, select `02_Sales_Forecasting_Revenue_Dataset.xlsx`.
4. Refresh the report if required.
5. Review the monthly revenue forecast alongside the historical trend.

## Notes

- All sales records are synthetic.
- Revenue values are in Indian rupees (INR).
- The forecast is a model output and should be treated as an estimate, not a guarantee of future sales.
- The `.pbix` file is the interactive report; screenshots provide a quick preview on GitHub.
