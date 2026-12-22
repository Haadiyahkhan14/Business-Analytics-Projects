# Customer Journey Funnel Analysis

A Power BI dashboard analysing the customer journey through an e-commerce website, from website visits to signups and purchases. The project uses a synthetic Indian e-commerce session dataset to explore funnel conversion, marketing-channel performance, device behaviour, revenue, and customer drop-off.

## Project Overview

The goal of this project is to understand how visitors move through the customer journey and identify where potential customers drop out. The report compares conversion performance across marketing channels and devices, tracks activity over time, and summarizes revenue.

The dataset represents website sessions rather than unique customers. A customer can therefore appear in more than one row if they have multiple sessions.

## Files

| File | Description |
|---|---|
| `Customer_Journey_Funnel_Analysis.pbix` | Power BI report containing the customer journey and funnel analysis. |
| `01_Customer_Journey_Funnel_Dataset.xlsx` | Excel workbook containing the session-level dataset, a stage summary, and usage notes. |

## Dataset

The Excel workbook contains three worksheets:

- **`Funnel_Data`** — 5,000 session-level records.
- **`Stage_Summary`** — summary counts for Website Visit, Signup, and Purchase.
- **`Read_Me`** — scenario description, row definition, KPI notes, and visual guidance.

### Fields in `Funnel_Data`

| Field | Description |
|---|---|
| `Session_ID` | Unique identifier for a website session. |
| `Customer_ID` | Identifier for the customer associated with the session. |
| `Visit_Date` | Date of the website session. |
| `Marketing_Channel` | Channel associated with the session. |
| `Device` | Device used during the session. |
| `Website_Visit` | Visit-stage indicator (1 = yes). |
| `Signup` | Signup-stage indicator (1 = completed). |
| `Purchase` | Purchase-stage indicator (1 = completed). |
| `Revenue_INR` | Revenue attributed to the session, in Indian rupees. |

The data covers **1 January 2026 to 29 June 2026** and includes Email, Organic Search, Paid Search, Referral, and Social Media channels, across Desktop, Mobile, and Tablet devices.

> **Data note:** The workbook describes the scenario as a fictional Indian e-commerce retailer and all records as synthetic. It is suitable for portfolio demonstration and practice, not as evidence of a real company's performance.

## Dataset Validation

The Excel workbook and Power BI report were checked for consistency.

| Validation | Excel result | Check |
|---|---:|---|
| Session records | 5,000 | Matches report's `Funnel_Data` source table |
| Website visits | 5,000 | Matches `Stage_Summary` |
| Signups | 1,578 | Matches `Stage_Summary` |
| Purchases | 332 | Matches `Stage_Summary` |
| Total revenue | ₹594,770.86 | Calculated from `Revenue_INR` |
| Missing values in source fields | 0 | No blanks found in the 5,000 session records |
| Funnel progression | Valid | No row has signup without a visit or purchase without a signup |

The `Stage_Summary` worksheet exactly matches the counts calculated from `Funnel_Data`. The Power BI report's visual definitions reference the `Funnel_Data` table and its fields, as well as model tables named `Funnel_Stages` and `Date_Table` for funnel stages and monthly trends.

**Compatibility result:** The workbook and PBIX are consistent at the source-table, field-reference, and funnel-count levels. This is a structural and aggregate validation; it is not a byte-for-byte comparison of every value stored in the PBIX model. After changing the Excel source, refresh the PBIX and confirm the visuals update.

## Funnel Snapshot

Based on the supplied Excel data:

| Funnel stage | Sessions |
|---|---:|
| Website visits | 5,000 |
| Signups | 1,578 |
| Purchases | 332 |

Derived from these counts:

- Visit-to-signup conversion: **31.56%**
- Signup-to-purchase conversion: **21.04%**
- Visit-to-purchase conversion: **6.64%**

These rates use session counts as the denominator and should not be interpreted as unique-customer conversion rates.

## Dashboard Features

The Power BI report includes:

- **KPI cards:** Total Visits, Total Signups, Total Purchases, Total Revenue, and Overall Conversion.
- **Customer funnel:** Website visits, signups, and purchases.
- **Purchases by marketing channel:** Compares purchase volume across acquisition channels.
- **Revenue by marketing channel:** Shows how revenue is distributed across channels.
- **Purchases by device:** Compares purchase volume for Desktop, Mobile, and Tablet.
- **Visit-to-signup drop-off by channel:** Highlights sessions that did not progress to signup.
- **Signup-to-purchase drop-off by channel:** Highlights signups that did not progress to purchase.
- **Overall conversion by channel:** Compares end-to-end conversion across channels.
- **Monthly visit and purchase trends:** Tracks activity over time.
- **Interactive slicers:** Marketing Channel, Device, and Visit Date.

The report also references model measures such as `Total Visits Display`, `Total Signups Display`, `Total Purchases`, `Total Revenue Display`, `Overall Conversion`, `Stage Users`, `Visit to Signup Lost`, and `Signup to Purchase Lost`.

## Tools Used

- Microsoft Power BI
- Microsoft Excel

## Repository Structure

```text
Project-02-Customer-Journey-Funnel-Analysis/
├── README.md
├── Customer_Journey_Funnel_Analysis.pbix
├── 01_Customer_Journey_Funnel_Dataset.xlsx
└── Screenshots/
    ├── dashboard-overview.png
    ├── channel-analysis.png
    └── funnel-analysis.png
```

Add your own dashboard screenshots to the `Screenshots` folder. Adjust the names in the preview section if your image filenames differ.

## Dashboard Preview

<!-- Add screenshots to the Screenshots folder, then uncomment and update these lines. -->

<!--
![Dashboard Overview](Screenshots/dashboard-overview.png)

![Channel Analysis](Screenshots/channel-analysis.png)

![Funnel Analysis](Screenshots/funnel-analysis.png)
-->

## How to Open

1. Download `Customer_Journey_Funnel_Analysis.pbix`.
2. Open it in Microsoft Power BI Desktop.
3. If Power BI requests the source workbook, select `01_Customer_Journey_Funnel_Dataset.xlsx`.
4. Refresh the report if needed.

## Notes

- All dataset records are synthetic.
- Each row represents a session, not necessarily a unique customer.
- Revenue values are in Indian rupees (INR).
- The `.pbix` file is the interactive report; screenshots provide a quick preview on GitHub.
