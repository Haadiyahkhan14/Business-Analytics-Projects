# Business Process Optimization Dashboard

A Power BI dashboard for analysing business process performance, task status, lead time, process costs, and efficiency using a simulated e-commerce process dataset.

## Project Overview

This project explores how business process data can be used to monitor operational performance and identify areas that may need attention. The Power BI report focuses on order-fulfilment activities and provides a consolidated view of task volume, completion status, lead time, cost, and efficiency.

## Files

| File | Description |
|---|---|
| `Business_Process_Optimization.pbix` | Power BI report containing the dashboard and its visuals. |
| `ABC_Ecommerce_Process_Optimization_Dataset.xlsx` | Excel workbook used as the source dataset. It contains the `Process Data` and `Data Dictionary` worksheets. |

## Dataset

The Excel workbook contains **50 process-step records** in the `Process Data` worksheet, plus a `Data Dictionary` worksheet describing the fields.

The process data includes:

- Record ID
- Process Name
- Step
- Start Time
- End Time
- Cost (₹)
- Status
- Owner
- Department
- Process Type

The sample records cover the **Order Fulfilment** process and include activities such as order verification, inventory check, payment confirmation, packaging, and dispatch. The data includes completed and pending tasks. For pending tasks, the `End Time` field is blank.

> **Dataset note:** The workbook describes the data as simulated. Treat the records and resulting metrics as sample analysis, not as verified operational data from a real business.

## Dashboard Features

The Power BI report includes:

- **KPI cards:** Total Tasks, Total Process Cost, Average Lead Time, and Completion Rate.
- **Task Status Distribution:** Breakdown of tasks by status.
- **Average Lead Time by Process Step:** Compares process duration across activities.
- **Top 3 Costliest Process Steps:** Highlights the three steps with the highest process cost.
- **Total Process Cost by Owner:** Compares costs associated with each owner.
- **Efficiency Trend Over Time:** Displays process efficiency over the date hierarchy.
- **Interactive slicers:** Department, Process Type, and Owner.

The report also uses calculated measures, including Process Duration (Minutes), Process Efficiency, Average Lead Time, Total Tasks, Total Process Cost, and Completion Rate. These are report/model calculations rather than additional raw columns in the Excel worksheet.

## Dataset and Power BI Compatibility Check

The supplied Excel workbook and PBIX report are **structurally consistent**:

- The Excel `Process Data` worksheet contains 50 records; the Power BI report footer also identifies a 50-record simulated process dataset.
- The report references the `Process Data` table and uses source fields that are present in the workbook, including `Step`, `Start Time`, `End Time`, `Cost (₹)`, `Status`, `Owner`, `Department`, and `Process Type`.
- The report's additional duration, efficiency, and KPI fields are calculated measures/fields in the Power BI model, not missing source columns in Excel.

This confirms that the supplied files match at the table/field and record-count level. If you edit or replace the Excel workbook later, refresh the data in Power BI and check that the visuals update correctly before publishing.

## Tools Used

- Microsoft Power BI
- Microsoft Excel

## Repository Structure

```text
Project-01-Business-Process-Optimization/
├── README.md
├── Business_Process_Optimization.pbix
├── ABC_Ecommerce_Process_Optimization_Dataset.xlsx
└── Screenshots/
    ├── dashboard-overview.png
    ├── process-analysis.png
    └── performance-analysis.png
```

Add your actual dashboard screenshots to the `Screenshots` folder. Update the filenames below if your screenshot names are different.

## Dashboard Preview

<!-- Add screenshots to the Screenshots folder, then uncomment and update these lines. -->

<!--
![Dashboard Overview](Screenshots/dashboard-overview.png)

![Process Analysis](Screenshots/process-analysis.png)

![Performance Analysis](Screenshots/performance-analysis.png)
-->

## How to Open

1. Download `Business_Process_Optimization.pbix`.
2. Open it using Microsoft Power BI Desktop.
3. If Power BI prompts for a data source, point it to the included Excel workbook.
4. Refresh the report if required.

## Notes

- The dataset is simulated and intended for demonstration and learning.
- The `.pbix` file is the interactive report; screenshots are provided for a quick preview on GitHub.
