# 27 · Manufacturing Quality & Production

**Problem solved:** Pinpoints the lines, products and shifts with more defects, production shortfalls or higher estimated scrap costs.

[Download the Excel workbook](./07_Manufacturing_Quality_Production.xlsx)

## Reporting scope

Modeled scrap cost assumes cost is proportional to defective units. Plan attainment is not OEE and excludes downtime decomposition.

**Data:** 3,800 synthetic records. `Record_ID` is a generated unique row identifier. The records do not contain real identifiers or rely on external data connections.

## Baseline dashboard

All filters set to **All**. Amounts and other units follow the workbook labels.

| KPI | Saved value |
|---|---:|
| BATCHES | 3,800 |
| GOOD UNITS | 16,82,992 |
| DEFECT RATE | 3.4% |
| PLAN ATTAINMENT | 0.76 |
| PRODUCTION COST | 59,41,28,656.75 |
| SCRAP COST EST. | 2,00,62,030.93 |
| UNITS / RUN HOUR | 66.93 |
| COST / GOOD UNIT | 353.02 |

- Review: 1,410 / 3,800 (37.1%).
- Valves has the highest review share among product groups: 40.9% (373/911).
- Sensors has the lowest share: 35.1%.

## Workbook map and fields

| Sheet | Purpose |
|---|---|
| Dashboard | Four dropdown filters, eight KPIs and six Excel charts. |
| Raw Data | Unmodified synthetic inputs for this workbook. |
| Analysis Data | Input columns A:L plus visible calculated columns M:Q. |
| Pivot Reports | Nine native PivotTables. Monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Plant`, `Product`, `Line`, `Shift`, `Status`, `Planned_Units`, `Produced_Units`, `Defect_Units`, `Run_Hours`, `Production_Cost`.
- **Calculated fields:** `Batches`, `Review_Flag`, `Good_Units`, `Plan_Shortfall`, `Scrap_Cost`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

I checked the saved workbook structure, unique synthetic IDs, matching row counts in Raw Data and Analysis Data, and six saved control totals. I found no formula errors in the saved results.

I did not verify recalculation, PivotTable refresh or interactive controls in Excel 365 Desktop.

## Data export

[Source table CSV](data/raw_data.csv) contains 3,800 rows exported from the workbook. Calculated fields, where present, are exported as values.
