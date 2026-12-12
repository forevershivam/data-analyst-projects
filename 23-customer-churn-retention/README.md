# 03 · Customer Churn & Retention

[Download the Excel workbook](./03_Customer_Churn_Retention.xlsx)

## Business question and scope

Use contract type and plan to compare churn and recurring revenue at risk. This is a cross-section of synthetic subscriber outcomes, not a monthly customer panel or validated churn forecast.

**Data:** 3,600 synthetic records. `Record_ID` is a generated unique row identifier. No original sample workbook, real identifiers or external data connection is included.

## Baseline dashboard

All filters set to **All**. Amounts and other units follow the workbook labels.

| KPI | Saved value |
|---|---:|
| CUSTOMERS | 3,600 |
| CHURNED | 487 |
| CHURN RATE | 13.5% |
| MONTHLY REVENUE | 26,54,198.34 |
| MRR AT RISK | 3,55,080.48 |
| RETAINED MRR | 22,99,117.86 |
| AVG TENURE | 36.68 |
| AVG COMPLAINTS | 0.89 |

- Churned: 487 / 3,600 (13.5%).
- Basic has the highest churned share among plan groups: 14.5% (172/1187).
- Plus has the lowest share: 12.5%.

## Workbook map and fields

| Sheet | Purpose |
|---|---|
| Dashboard | Four dropdown filters, eight KPIs and six Excel charts. |
| Raw Data | Unmodified synthetic inputs for this workbook. |
| Analysis Data | Input columns A:L plus visible calculated columns M:Q. |
| Pivot Reports | Ten native PivotTables; monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Plan`, `Contract`, `Acquisition`, `Status`, `Tenure_Months`, `Monthly_Charge`, `Complaints`, `Data_GB`, `Satisfaction`.
- **Calculated fields:** `Customers`, `Churn_Flag`, `Lost_MRR`, `Retained_MRR`, `Low_Tenure`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

Confirmed six worksheets, ten readable PivotTable definitions, six readable native charts, three slicer-cache definitions, unique synthetic IDs, raw-to-analysis row parity, and six matching saved control totals. No cached Excel formula errors were found. Live Excel Desktop recalculation, slicer clicks, refresh and full visual review were not verified.


## Source data and verification

[Source table CSV](data/raw_data.csv) contains 3,600 rows exported from the workbook. Calculated fields, where present, are exported as values. The original workbook remains the working model and preserves native Excel components. Package inspection found 9 PivotTable definitions and 1 slicer container part(s); this does not establish successful Desktop Excel refresh or interactivity.

## Final formatting and verification

Cell fonts use Arial (10 pt for normal data; larger headings and KPI text retained). Freeze panes removed. Original chart, PivotTable and slicer package parts are preserved byte-for-byte. The supplied formula caches contain no Excel error cells. No fresh formula-level audit, live pivot refresh or slicer interaction test was performed.
