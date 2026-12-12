# 26 · Supply Chain & Logistics

**Problem solved:** Identifies carrier and service combinations with frequent delays or higher freight costs per kilometre.

[Download the Excel workbook](./06_Supply_Chain_Logistics.xlsx)

## Reporting scope

Late freight is spend on late shipments, not a contractual penalty. This is a shipment-level case, not order-level OTIF.

**Data:** 4,000 synthetic records. `Record_ID` is a generated unique row identifier. The records do not contain real identifiers or rely on external data connections.

## Baseline dashboard

All filters set to **All**. Amounts and other units follow the workbook labels.

| KPI | Saved value |
|---|---:|
| SHIPMENTS | 4,000 |
| LATE | 2,025 |
| ON-TIME RATE | 49.4% |
| FREIGHT COST | 44,75,741.01 |
| AVG COST | 1,118.94 |
| DELAY HOURS | 38,342.3 |
| AVG TRANSIT HRS | 75.93 |
| COST / KM | 1.15 |

- Late: 2,025 / 4,000 (50.6%).
- Express has the highest late share among service groups: 53.6% (713/1329).
- Economy has the lowest share: 46.7%.

## Workbook map and fields

| Sheet | Purpose |
|---|---|
| Dashboard | Four dropdown filters, eight KPIs and six Excel charts. |
| Raw Data | Unmodified synthetic inputs for this workbook. |
| Analysis Data | Input columns A:L plus visible calculated columns M:Q. |
| Pivot Reports | Nine native PivotTables. Monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Service`, `Carrier`, `Transport_Mode`, `Status`, `Distance_KM`, `Weight_KG`, `Promised_Hours`, `Actual_Hours`, `Freight_Cost`.
- **Calculated fields:** `Shipments`, `Late_Flag`, `Delay_Hours`, `Late_Freight`, `On_Time_Flag`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

I checked the saved workbook structure, unique synthetic IDs, matching row counts in Raw Data and Analysis Data, and six saved control totals. I found no formula errors in the saved results.

I did not verify recalculation, PivotTable refresh or interactive controls in Excel 365 Desktop.

## Data export

[Source table CSV](data/raw_data.csv) contains 4,000 rows exported from the workbook. Calculated fields, where present, are exported as values.
