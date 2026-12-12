# 09 · Digital Marketing & Campaign Performance

[Download the Excel workbook](./09_Digital_Marketing_Performance.xlsx)

## Business question and scope

Compare channel spend, weighted acquisition cost, conversion rate and return on ad spend. Net return is attributed revenue less ad spend; it excludes other commercial costs and does not estimate incrementality.

**Data:** 1,800 synthetic records. `Record_ID` is a generated unique row identifier. No original sample workbook, real identifiers or external data connection is included.

## Baseline dashboard

All filters set to **All**. Amounts and other units follow the workbook labels.

| KPI | Saved value |
|---|---:|
| IMPRESSIONS | 4,09,61,045 |
| CLICKS | 15,29,380 |
| CTR | 3.7% |
| SPEND | 1,79,33,587.83 |
| CONVERSIONS | 48,303 |
| CPA | 371.27 |
| ROAS | 3.54× |
| NET RETURN | 4,56,33,862.86 |

- Below target: 729 / 1,800 (40.5%).
- Search has the highest below target share among channel groups: 63.0% (290/460).
- Email has the lowest share: 11.8%.

## Workbook map and fields

| Sheet | Purpose |
|---|---|
| Dashboard | Four dropdown filters, eight KPIs and six Excel charts. |
| Raw Data | Unmodified synthetic inputs for this workbook. |
| Analysis Data | Input columns A:L plus visible calculated columns M:Q. |
| Pivot Reports | Ten native PivotTables; monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Channel`, `Objective`, `Device`, `Status`, `Impressions`, `Clicks`, `Spend`, `Conversions`, `Revenue`.
- **Calculated fields:** `Campaign_Days`, `Below_Flag`, `Below_Spend`, `Net_Return`, `Target_Revenue`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

Confirmed six worksheets, ten readable PivotTable definitions, six readable native charts, three slicer-cache definitions, unique synthetic IDs, raw-to-analysis row parity, and six matching saved control totals. No cached Excel formula errors were found. Live Excel Desktop recalculation, slicer clicks, refresh and full visual review were not verified.


## Source data and verification

[Source table CSV](data/raw_data.csv) contains 1,800 rows exported from the workbook. Calculated fields, where present, are exported as values. The original workbook remains the working model and preserves native Excel components. Package inspection found 9 PivotTable definitions and 1 slicer container part(s); this does not establish successful Desktop Excel refresh or interactivity.

## Final formatting and verification

Cell fonts use Arial (10 pt for normal data; larger headings and KPI text retained). Freeze panes removed. Original chart, PivotTable and slicer package parts are preserved byte-for-byte. The supplied formula caches contain no Excel error cells. No fresh formula-level audit, live pivot refresh or slicer interaction test was performed.
