# 01 · Hospital Operations & Patient Analytics

**Delivered:** [Excel workbook](01_Hospital_Analytics_Excel.xlsx) · Excel 365 · Jan–Dec 2025 · INR

## Business question

How do visit volume, average wait, cancellations, billing and collections vary by month and department?

## Data and workbook guide

The workbook contains 12,000 fictional synthetic encounters and fictional visit/patient IDs. No real patient records or personal details are included. Each data row represents one visit; patient IDs can repeat. Amounts are in INR and billed/paid amounts on the dashboard may be displayed in lakh (100,000 INR).

| Sheet | Use |
|---|---|
| Dashboard | Review operational and collection KPIs and monthly charts. |
| Pivot Reports | Explore the four native Excel PivotTable definitions. |
| Visit Data | Source table: date, department, visit type, status, wait, stay and billing fields. |
| Chart Data | Visible formulas linking monthly PivotTable results to KPIs and charts. |
| Quality Checks | View source totals and the workbook's eight reconciliation checks. |
| Read Me | Business objective, data provenance and workbook workflow. |

## How to use and refresh

Open in Excel 365 Desktop. Use the Department and Visit Type slicers where supported. After changing or appending source rows in the Visit Data table, select **Data → Refresh All** and inspect Quality Checks. This workbook doesn't require SQL or Python. The chart model has a fixed January–December 2025 reporting grid; extend that grid and the formulas for a different reporting period. Rebase the fixed expected control totals when intentionally replacing the source dataset.

## Formulas and checks

- **Collection rate:** total paid ÷ total billed, not an average of row-level collection percentages.
- **Average wait:** total wait minutes ÷ visit count.
- **Cancellation rate:** cancelled encounters ÷ all visits.

Independent checks found 12,000 distinct visit IDs, 468 cancellations, ₹125,638,424 billed, ₹90,407,161 paid, no negative waits or amounts and no payment over its bill. Mean wait was 31.59 minutes and collection rate was 71.96%. All eight cached workbook quality checks show PASS; no cached Excel error values were found. Native PivotTable and slicer parts exist in the file, but slicer interactivity and refresh were not tested in Excel Desktop.


## Source data and verification

[Source table CSV](data/visit_data.csv) contains 12,000 rows exported from the workbook. Calculated fields, where present, are exported as values. The original workbook remains the working model and preserves native Excel components. Package inspection found 3 PivotTable definitions and 1 slicer container part(s); this does not establish successful Desktop Excel refresh or interactivity.

## Final formatting and verification

Cell fonts use Arial (10 pt for normal data; larger headings and KPI text retained). Freeze panes removed. Original chart, PivotTable and slicer package parts are preserved byte-for-byte. The supplied formula caches contain no Excel error cells. No fresh formula-level audit, live pivot refresh or slicer interaction test was performed.
