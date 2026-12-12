# 21 · Hospital Operations & Patient Analytics

**Problem solved:** Shows which departments and months have long waits or high cancellations, and where billed amounts are not being collected.

[Excel workbook](01_Hospital_Analytics_Excel.xlsx) · Excel 365 · Jan–Dec 2025 · INR

## Data and workbook guide

The workbook contains 12,000 synthetic encounters and fictional visit/patient IDs. No real patient records or personal details are included. Each data row represents one visit; patient IDs can repeat. Amounts are in INR and billed/paid amounts on the dashboard may be displayed in lakh (100,000 INR).

| Sheet | Use |
|---|---|
| Dashboard | Review operational and collection KPIs and monthly charts. |
| Pivot Reports | Four native PivotTables: Monthly, Department, Visit Type and Status. |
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

## Verification

My checks found 12,000 distinct visit IDs, 468 cancellations, ₹12,56,38,424 billed, ₹9,04,07,161 paid, no negative waits or amounts and no payment over its bill. Mean wait was 31.59 minutes and collection rate was 71.96%. All eight cached workbook quality checks show PASS; no cached Excel error values were found.

I did not verify recalculation, PivotTable refresh or interactive controls in Excel 365 Desktop.

## Data export

[Source table CSV](data/visit_data.csv) contains 12,000 rows exported from the workbook. Calculated fields, where present, are exported as values.
