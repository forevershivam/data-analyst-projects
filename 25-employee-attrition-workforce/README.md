# 05 · Employee Attrition & Workforce

[Download the Excel workbook](./05_Employee_Attrition_Workforce.xlsx)

## Business question and scope

Compare exit share by department, job level and work model, then examine overtime and engagement alongside it. Exit share is exits divided by cohort records; it is not annualized employee attrition, and the analysis does not establish causation.

**Data:** 3,000 synthetic records. `Record_ID` is a generated unique row identifier. No original sample workbook, real identifiers or external data connection is included.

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
| Pivot Reports | Ten native PivotTables; monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Department`, `Job_Level`, `Work_Model`, `Status`, `Tenure_Months`, `Monthly_Salary`, `Overtime_Hours`, `Engagement_Score`, `Performance_Rating`.
- **Calculated fields:** `Employees`, `Exit_Flag`, `Exited_Salary`, `Active_Salary`, `High_Overtime`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

Confirmed six worksheets, ten readable PivotTable definitions, six readable native charts, three slicer-cache definitions, unique synthetic IDs, raw-to-analysis row parity, and six matching saved control totals. No cached Excel formula errors were found. Live Excel Desktop recalculation, slicer clicks, refresh and full visual review were not verified.


## Source data and verification

[Source table CSV](data/raw_data.csv) contains 3,000 rows exported from the workbook. Calculated fields, where present, are exported as values. The original workbook remains the working model and preserves native Excel components. Package inspection found 9 PivotTable definitions and 1 slicer container part(s); this does not establish successful Desktop Excel refresh or interactivity.

## Final formatting and verification

Cell fonts use Arial (10 pt for normal data; larger headings and KPI text retained). Freeze panes removed. Original chart, PivotTable and slicer package parts are preserved byte-for-byte. The supplied formula caches contain no Excel error cells. No fresh formula-level audit, live pivot refresh or slicer interaction test was performed.
