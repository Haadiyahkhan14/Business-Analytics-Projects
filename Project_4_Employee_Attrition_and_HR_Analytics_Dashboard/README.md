# Employee Attrition HR Analytics

A Power BI dashboard exploring employee attrition and workforce patterns for a fictional mid-sized Indian services company. The project examines attrition across departments and experience levels, employee demographics, compensation, satisfaction, performance, and overtime.

## Project Overview

This project uses HR data to understand workforce composition and explore patterns associated with employee attrition. The dashboard summarizes key HR indicators and provides breakdowns that can help identify areas for further investigation.

The dataset is synthetic. Any patterns shown are for learning and portfolio demonstration and should not be interpreted as evidence about a real employer or as proof that one factor causes attrition.

## Files

| File | Description |
|---|---|
| `Employee_Attrition_HR_Analytics.pbix` | Power BI report containing the HR analytics dashboard. |
| `04_Employee_Attrition_HR_Dataset.xlsx` | Excel workbook containing employee-level source data and guidance. |

## Dataset

The Excel workbook contains two worksheets:

- **`HR_Employees`** — 200 employee records.
- **`Read_Me`** — scenario description, data-cleaning guidance, KPI definitions, suggested visuals, and interpretation caution.

### Fields in `HR_Employees`

| Field | Description |
|---|---|
| `Emp_ID` | Employee identifier. |
| `Age` | Employee age. |
| `Gender` | Employee gender category in the dataset. |
| `Department` | Department or business function. |
| `Salary_INR_Monthly` | Monthly salary in Indian rupees. |
| `Experience_Years` | Years of experience. |
| `Performance_Rating` | Performance rating on a 1–5 scale. |
| `Attrition` | Whether the employee left (`Yes` / `No`). |
| `WorkLife_Balance` | Work-life balance rating on a 1–5 scale. |
| `Satisfaction` | Employee satisfaction rating on a 1–5 scale. |
| `Overtime` | Whether the employee works overtime (`Yes` / `No`). |

### Dataset Summary

| Metric | Value |
|---|---:|
| Employee records | 200 |
| Departments | 6 |
| Employees marked as left | 24 |
| Employees marked as not left | 176 |
| Overall attrition rate | 12.00% |
| Average monthly salary | ₹59,162.50 |
| Average experience | 8.62 years |
| Average satisfaction | 3.49 / 5 |

Departments represented: Finance, HR, IT, Marketing, Operations, and Sales.

## Data Quality Checks

The supplied `HR_Employees` worksheet was checked:

- 200 employee records were present.
- `Emp_ID` values had no duplicates.
- No blank values were found in the 11 source fields.
- The department, gender, attrition, and overtime categories were consistent in the inspected data.
- Rating fields (`Performance_Rating`, `WorkLife_Balance`, and `Satisfaction`) ranged from 1 to 5.

## Dashboard Features

The Power BI report includes:

- **KPI cards:** Total Employees, Employees Left, Attrition Rate, Average Salary, Average Experience, and Average Satisfaction.
- **Employee Attrition Rate by Department:** Compares attrition rates across departments.
- **Employee Gender Distribution:** Shows the gender distribution in the workforce.
- **Attrition Rate Across Experience Levels:** Explores how attrition rate varies by experience.
- **Employee Satisfaction vs Performance Heatmap:** Examines the relationship between satisfaction and performance-rating categories.
- **Interactive slicers:** Department, Gender, and Overtime.

The report uses the `HR_Employees` model table and measures such as `Total Employees`, `Employees Left`, `Attrition Rate`, `Average Salary Display`, `Average Experience`, and `Average Satisfaction`.

## Dataset and Power BI Compatibility Check

The Excel workbook and PBIX report were inspected together.

- The Excel source table is named `HR_Employees`, and the Power BI report visuals reference the same `HR_Employees` model table.
- The report references source columns present in Excel, including `Emp_ID`, `Gender`, `Department`, `Experience_Years`, `Performance_Rating`, `Satisfaction`, and `Overtime`.
- The report's KPI visuals reference measures including `Total Employees`, `Employees Left`, `Attrition Rate`, `Average Salary Display`, `Average Experience`, and `Average Satisfaction`.
- The `Attrition_Flag` mentioned in the workbook's guidance is a derived field to create from `Attrition` (`Yes` = 1, `No` = 0); it is not one of the original Excel columns.

**Compatibility result:** The source table, fields, and report references are consistent. The Excel source contains 200 records and the Power BI report is built around the matching `HR_Employees` table. This is a structural compatibility check, not an independent row-by-row comparison of every value stored in the PBIX model.

## Example Department Breakdown

Attrition counts and rates calculated from the supplied Excel data:

| Department | Employees | Employees Left | Attrition Rate |
|---|---:|---:|---:|
| Finance | 19 | 3 | 15.79% |
| HR | 27 | 3 | 11.11% |
| IT | 43 | 8 | 18.60% |
| Marketing | 30 | 2 | 6.67% |
| Operations | 34 | 3 | 8.82% |
| Sales | 47 | 5 | 10.64% |

These are descriptive results from the synthetic dataset. They do not establish why employees left.

## Tools Used

- Microsoft Power BI
- Microsoft Excel

## Repository Structure

```text
Project-04-Employee-Attrition-HR-Analytics/
├── README.md
├── Employee_Attrition_HR_Analytics.pbix
├── 04_Employee_Attrition_HR_Dataset.xlsx
└── Screenshots/
    ├── dashboard-overview.png
    ├── department-attrition.png
    └── employee-analysis.png
```

Add your dashboard screenshots to the `Screenshots` folder. Update the image filenames in the preview section if your screenshot names differ.

## Dashboard Preview

<!-- Add screenshots to the Screenshots folder, then uncomment and update these lines. -->

<!--
![Dashboard Overview](Screenshots/dashboard-overview.png)

![Department Attrition](Screenshots/department-attrition.png)

![Employee Analysis](Screenshots/employee-analysis.png)
-->

## How to Open

1. Download `Employee_Attrition_HR_Analytics.pbix`.
2. Open it using Microsoft Power BI Desktop.
3. If Power BI requests the source workbook, select `04_Employee_Attrition_HR_Dataset.xlsx`.
4. Refresh the report if required.

## Notes

- All employee records are synthetic.
- The dataset is for exploratory analysis and portfolio demonstration.
- Attrition patterns indicate associations only; do not infer causation from this dataset.
- Salary values are monthly amounts in Indian rupees (INR).
- The `.pbix` file is the interactive report; screenshots provide a quick preview on GitHub.
