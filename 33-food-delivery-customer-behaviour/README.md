# 13 · Food Delivery Analytics

[Download the Excel workbook](./13_Food_Delivery_Analytics.xlsx)

## Business question and scope

Compare delivery reliability and order value by cuisine, daypart and channel. Net order value is customer billing, not the platform’s revenue. There is no customer ID for repeat-purchase cohort analysis.

**Data:** 1,800 synthetic records. `Record_ID` is a generated unique row identifier. No original sample workbook, real identifiers or external data connection is included.

## Baseline dashboard

All filters set to **All**. Amounts and other units follow the workbook labels.

| KPI | Saved value |
|---|---:|
| ORDERS | 1,800 |
| LATE ORDERS | 641 |
| ON-TIME RATE | 64.4% |
| NET ORDER VALUE | 17,26,019.55 |
| AVG ORDER VALUE | 958.9 |
| DISCOUNTS | 1,32,932.34 |
| AVG DELIVERY MIN | 38.95 |
| AVG RATING | 4.14 |

- Late: 641 / 1,800 (35.6%).
- Fast Food has the highest late share among cuisine groups: 36.6% (168/459).
- South Indian has the lowest share: 32.9%.

## Workbook map and fields

| Sheet | Purpose |
|---|---|
| Dashboard | Four dropdown filters, eight KPIs and six Excel charts. |
| Raw Data | Unmodified synthetic inputs for this workbook. |
| Analysis Data | Input columns A:L plus visible calculated columns M:Q. |
| Pivot Reports | Ten native PivotTables; monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Cuisine`, `Daypart`, `Channel`, `Status`, `Basket_Value`, `Delivery_Fee`, `Discount`, `Delivery_Minutes`, `Rating`.
- **Calculated fields:** `Orders`, `Late_Flag`, `Late_Order_Value`, `Net_Order_Value`, `On_Time_Flag`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

Confirmed six worksheets, ten readable PivotTable definitions, six readable native charts, three slicer-cache definitions, unique synthetic IDs, raw-to-analysis row parity, and six matching saved control totals. No cached Excel formula errors were found. Live Excel Desktop recalculation, slicer clicks, refresh and full visual review were not verified.


## Source data and verification

[Source table CSV](data/raw_data.csv) contains 1,800 rows exported from the workbook. Calculated fields, where present, are exported as values. The original workbook remains the working model and preserves native Excel components. Package inspection found 9 PivotTable definitions and 1 slicer container part(s); this does not establish successful Desktop Excel refresh or interactivity.

## Final formatting and verification

Cell fonts use Arial (10 pt for normal data; larger headings and KPI text retained). Freeze panes removed. Original chart, PivotTable and slicer package parts are preserved byte-for-byte. The supplied formula caches contain no Excel error cells. No fresh formula-level audit, live pivot refresh or slicer interaction test was performed.
