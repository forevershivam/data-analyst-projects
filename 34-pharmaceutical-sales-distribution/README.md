# 34 · Pharma Distribution Analytics

**Problem solved:** Shows which suppliers, channels and therapy categories have more returns or expiry exposure in shipped batches.

[Download the Excel workbook](./14_Pharma_Distribution_Analytics.xlsx)

## Reporting scope

Expiry exposure refers to the shipped batches in the sample, not current stock-on-hand.

**Data:** 1,800 synthetic records. `Record_ID` is a generated unique row identifier. The records do not contain real identifiers or rely on external data connections.

## Baseline dashboard

All filters set to **All**. Amounts and other units follow the workbook labels.

| KPI | Saved value |
|---|---:|
| SHIPMENTS | 1,800 |
| UNITS SHIPPED | 8,28,958 |
| RETURN SHARE | 2.6% |
| NET REVENUE | 13,47,60,942.2 |
| GROSS PROFIT | 4,12,91,811.31 |
| GROSS MARGIN | 30.6% |
| NEAR EXPIRY UNITS | 77,129 |
| EXPIRY SHARE | 9.3% |

- Near expiry: 171 / 1,800 (9.5%).
- Cardiac has the highest near expiry share among therapy groups: 11.1% (50/451).
- OTC has the lowest share: 6.8%.

## Workbook map and fields

| Sheet | Purpose |
|---|---|
| Dashboard | Four dropdown filters, eight KPIs and six Excel charts. |
| Raw Data | Unmodified synthetic inputs for this workbook. |
| Analysis Data | Input columns A:L plus visible calculated columns M:Q. |
| Pivot Reports | Nine native PivotTables. Monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Therapy`, `Channel`, `Supplier`, `Status`, `Units_Shipped`, `Unit_Price`, `Unit_Cost`, `Expiry_Days`, `Units_Returned`.
- **Calculated fields:** `Shipments`, `Expiry_Flag`, `Expiry_Units`, `Net_Revenue`, `Gross_Profit`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

I checked the saved workbook structure, unique synthetic IDs, matching row counts in Raw Data and Analysis Data, and six saved control totals. I found no formula errors in the saved results.

I did not verify recalculation, PivotTable refresh or interactive controls in Excel 365 Desktop.

## Data export

[Source table CSV](data/raw_data.csv) contains 1,800 rows exported from the workbook. Calculated fields, where present, are exported as values.
