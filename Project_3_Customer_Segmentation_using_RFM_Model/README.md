# Customer RFM Segmentation Analysis

A Power BI dashboard that segments customers using the RFM (Recency, Frequency, Monetary) model. The project uses synthetic transaction data for a fictional online lifestyle retailer and explores customer loyalty, purchase behaviour, and revenue contribution.

## Project Overview

RFM analysis is a customer segmentation technique based on three measures:

- **Recency:** How recently a customer made a purchase.
- **Frequency:** How often a customer purchased.
- **Monetary:** How much a customer spent.

The dashboard aggregates transaction-level records into customer-level RFM metrics, assigns RFM scores, and groups customers into segments to support customer-retention and marketing analysis.

## Files

| File | Description |
|---|---|
| `Customer_RFM_Segmentation_Analysis.pbix` | Power BI report containing the RFM dashboard and customer segmentation visuals. |
| `03_Customer_RFM_Segmentation_Dataset.xlsx` | Excel workbook containing the transaction-level source data and calculation guidance. |

## Dataset

The Excel workbook contains two worksheets:

- **`Transactions`** — 959 transaction records.
- **`Read_Me`** — scenario details and the RFM calculation, scoring, and segmentation rules.

### Fields in `Transactions`

| Field | Description |
|---|---|
| `Customer_ID` | Identifier for the customer. |
| `Invoice_Date` | Date of the transaction. |
| `Invoice_No` | Unique invoice identifier. |
| `Amount_INR` | Transaction amount in Indian rupees. |

### Dataset Summary

| Metric | Value |
|---|---:|
| Transactions | 959 |
| Unique customers | 250 |
| Transaction date range | 1 January 2026 – 28 August 2026 |
| Total transaction value | ₹15,79,522.66 |
| Customers' transaction frequency | 1–10 invoices |

> **Data note:** The workbook describes this as a fictional online lifestyle retailer and states that all transactions are synthetic. The data is intended for learning and portfolio demonstration, not as real business or customer information.

## RFM Methodology

The workbook specifies **1 September 2026** as the consistent reference date for Recency.

| Measure | Calculation |
|---|---|
| Recency | Number of days between 1 September 2026 and the customer's latest invoice date. |
| Frequency | Count of distinct invoices for the customer. |
| Monetary | Sum of `Amount_INR` for the customer. |

### RFM Scoring

Each RFM measure is scored from 1 to 5:

- **Recency:** A lower number of days since the last purchase receives a higher score.
- **Frequency:** Higher invoice counts receive higher scores.
- **Monetary:** Higher total spending receives higher scores.

### Customer Segments

The workbook defines segments using the total RFM score:

| Total RFM Score | Segment |
|---:|---|
| 13 or higher | Loyal |
| 10–12 | Active |
| 7–9 | At Risk |
| Below 7 | Lost |

## Dashboard Features

The Power BI report includes:

- **KPI cards:** Total Customers, Loyal Customers, At Risk Customers, and Average Monetary Value.
- **Customer Segment Distribution:** Donut chart showing the distribution of customers across segments.
- **Revenue Contribution by Customer Segment:** Compares monetary value across customer segments.
- **Customer Behaviour – Recency vs Frequency:** Scatter chart showing customer purchase behaviour, with customer segment and monetary value represented in the visual.
- **Customer-Level RFM Analysis:** Table showing Customer ID, Recency, Frequency, Monetary, RFM Score, and Customer Segment.

## Dataset and Power BI Compatibility Check

The supplied Excel workbook and PBIX report were inspected.

- The Excel source contains **959 transaction rows** and **250 distinct customers**, consistent with the workbook's stated coverage.
- The transaction source has four fields: `Customer_ID`, `Invoice_Date`, `Invoice_No`, and `Amount_INR`.
- The PBIX report's visual definitions reference a customer-level model table named `RFM_Customer` and fields including `Customer_ID`, `Recency`, `Frequency`, `Monetary`, `RFM_Score`, and `Customer Segment`.
- The RFM customer-level fields are derived/aggregated analysis fields; they are not expected to appear as raw columns in the transaction-level Excel sheet.
- The Excel guidance specifies the same RFM reference date, scoring direction, and segment thresholds documented above.

**Compatibility result:** The files are consistent in purpose and data structure: the Excel workbook supplies transaction-level inputs, while the Power BI report uses a derived customer-level RFM table for its visuals. This check confirms the source schema and report field references, but does not independently compare every calculated customer score or segment value stored in the PBIX model against a freshly rebuilt calculation.

## Tools Used

- Microsoft Power BI
- Microsoft Excel
- RFM (Recency, Frequency, Monetary) analysis

## Repository Structure

```text
Project-03-Customer-RFM-Segmentation/
├── README.md
├── Customer_RFM_Segmentation_Analysis.pbix
├── 03_Customer_RFM_Segmentation_Dataset.xlsx
└── Screenshots/
    ├── dashboard-overview.png
    ├── customer-segments.png
    └── rfm-analysis.png
```

Add your dashboard screenshots to the `Screenshots` folder. Update the filenames in the preview section if your image names are different.

## Dashboard Preview

<!-- Add screenshots to the Screenshots folder, then uncomment and update these lines. -->

<!--
![Dashboard Overview](Screenshots/dashboard-overview.png)

![Customer Segments](Screenshots/customer-segments.png)

![RFM Analysis](Screenshots/rfm-analysis.png)
-->

## How to Open

1. Download `Customer_RFM_Segmentation_Analysis.pbix`.
2. Open it using Microsoft Power BI Desktop.
3. If Power BI requests the source workbook, select `03_Customer_RFM_Segmentation_Dataset.xlsx`.
4. Refresh the report if required.
5. Confirm the reference date used for Recency is **1 September 2026**, as specified in the workbook.

## Notes

- All transaction records are synthetic.
- RFM calculations are customer-level aggregations of transaction-level data.
- Monetary values are in Indian rupees (INR).
- The `.pbix` file is the interactive report; screenshots provide a quick preview on GitHub.
