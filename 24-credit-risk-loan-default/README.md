# 24 · Credit Risk & Loan Default

**Problem solved:** Shows which loan risk grades have higher default rates and how much original principal those defaults represent.

[Download the Excel workbook](./04_Credit_Risk_Loan_Default.xlsx)

## Reporting scope

Default principal is a proxy for exposure, not current outstanding principal, loss given default or expected credit loss.

**Data:** 3,400 synthetic records. `Record_ID` is a generated unique row identifier. The records do not contain real identifiers or rely on external data connections.

## Baseline dashboard

All filters set to **All**. Amounts and other units follow the workbook labels.

| KPI | Saved value |
|---|---:|
| LOANS | 3,400 |
| DEFAULTED | 328 |
| DEFAULT RATE | 9.6% |
| ORIGINAL PRINCIPAL | 1,59,95,59,600 |
| DEFAULT PRINCIPAL | 15,55,65,900 |
| AT-RISK SHARE | 9.7% |
| AVG CREDIT SCORE | 681.81 |
| AVG EMI | 20,823.02 |

- Default: 328 / 3,400 (9.6%).
- Auto has the highest default share among loan type groups: 10.3% (86/839).
- Business has the lowest share: 8.7%.

## Workbook map and fields

| Sheet | Purpose |
|---|---|
| Dashboard | Four dropdown filters, eight KPIs and six Excel charts. |
| Raw Data | Unmodified synthetic inputs for this workbook. |
| Analysis Data | Input columns A:L plus visible calculated columns M:Q. |
| Pivot Reports | Nine native PivotTables. Monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Loan_Type`, `Risk_Grade`, `Channel`, `Status`, `Principal`, `Monthly_Income`, `Term_Months`, `Annual_Rate`, `Credit_Score`.
- **Calculated fields:** `Loans`, `Default_Flag`, `Default_Principal`, `Current_Principal`, `Monthly_EMI`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

I checked the saved workbook structure, unique synthetic IDs, matching row counts in Raw Data and Analysis Data, and six saved control totals. I found no formula errors in the saved results.

I did not verify recalculation, PivotTable refresh or interactive controls in Excel 365 Desktop.

## Data export

[Source table CSV](data/raw_data.csv) contains 3,400 rows exported from the workbook. Calculated fields, where present, are exported as values.
