# 25 · Employee Attrition & Workforce

**Problem solved:** Shows where employee exits are concentrated and which groups warrant a closer look at overtime and engagement.

[Download the Excel workbook](./05_Employee_Attrition_Workforce.xlsx)

## Reporting scope

Exit share is exits divided by cohort records; it is not annualized employee attrition, and the analysis does not establish causation.

**Data:** 3,000 synthetic records. `Record_ID` is a generated unique row identifier. The records do not contain real identifiers or rely on external data connections.

## Baseline dashboard

All filters set to **All**. Amounts and other units follow the workbook labels.

| KPI | Saved value |
|---|---:|
| EMPLOYEES | 3,000 |
| EXITS | 361 |
| EXIT SHARE | 12.0% |
| ACTIVE SALARY | 18,84,49,658 |
| AVG TENURE | 71.72 |
| AVG ENGAGEMENT | 3 |
| HIGH OVERTIME | 818 |
| AVG OVERTIME | 22.24 |

- Exited: 361 / 3,000 (12.0%).
- Finance has the highest exited share among department groups: 15.8% (77/488).
- Support has the lowest share: 9.9%.

## Workbook map and fields

| Sheet | Purpose |
|---|---|
| Dashboard | Four dropdown filters, eight KPIs and six Excel charts. |
| Raw Data | Unmodified synthetic inputs for this workbook. |
| Analysis Data | Input columns A:L plus visible calculated columns M:Q. |
| Pivot Reports | Nine native PivotTables. Monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Department`, `Job_Level`, `Work_Model`, `Status`, `Tenure_Months`, `Monthly_Salary`, `Overtime_Hours`, `Engagement_Score`, `Performance_Rating`.
- **Calculated fields:** `Employees`, `Exit_Flag`, `Exited_Salary`, `Active_Salary`, `High_Overtime`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

I checked the saved workbook structure, unique synthetic IDs, matching row counts in Raw Data and Analysis Data, and six saved control totals. I found no formula errors in the saved results.

I did not verify recalculation, PivotTable refresh or interactive controls in Excel 365 Desktop.

## Data export

[Source table CSV](data/raw_data.csv) contains 3,000 rows exported from the workbook. Calculated fields, where present, are exported as values.
