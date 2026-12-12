# 14 · Pharma Distribution Analytics

[Download the Excel workbook](./14_Pharma_Distribution_Analytics.xlsx)

## Business question and scope

Compare expiry exposure and returns by therapy, sales channel and supplier. Expiry exposure refers to the shipped batches in the sample, not current stock-on-hand.

**Data:** 1,800 synthetic records. `Record_ID` is a generated unique row identifier. No original sample workbook, real identifiers or external data connection is included.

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
| Pivot Reports | Ten native PivotTables; monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Therapy`, `Channel`, `Supplier`, `Status`, `Units_Shipped`, `Unit_Price`, `Unit_Cost`, `Expiry_Days`, `Units_Returned`.
- **Calculated fields:** `Shipments`, `Expiry_Flag`, `Expiry_Units`, `Net_Revenue`, `Gross_Profit`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

Confirmed six worksheets, ten readable PivotTable definitions, six readable native charts, three slicer-cache definitions, unique synthetic IDs, raw-to-analysis row parity, and six matching saved control totals. No cached Excel formula errors were found. Live Excel Desktop recalculation, slicer clicks, refresh and full visual review were not verified.


## Source data and verification

[Source table CSV](data/raw_data.csv) contains 1,800 rows exported from the workbook. Calculated fields, where present, are exported as values. The original workbook remains the working model and preserves native Excel components. Package inspection found 9 PivotTable definitions and 1 slicer container part(s); this does not establish successful Desktop Excel refresh or interactivity.

## Final formatting and verification

Cell fonts use Arial (10 pt for normal data; larger headings and KPI text retained). Freeze panes removed. Original chart, PivotTable and slicer package parts are preserved byte-for-byte. The supplied formula caches contain no Excel error cells. No fresh formula-level audit, live pivot refresh or slicer interaction test was performed.
