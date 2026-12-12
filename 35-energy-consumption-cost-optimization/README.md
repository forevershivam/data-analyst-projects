# 35 · Energy Consumption & Cost Optimization

**Problem solved:** Identifies sites, shifts and energy sources that exceed consumption targets and estimates energy costs.

[Download the Excel workbook](./15_Energy_Cost_Optimization.xlsx)

## Reporting scope

Energy cost reflects the workbook rates; emission factors are illustrative, and peak-demand billing is not modeled.

**Data:** 1,800 synthetic records. `Record_ID` is a generated unique row identifier. The records do not contain real identifiers or rely on external data connections.

## Baseline dashboard

All filters set to **All**. Amounts and other units follow the workbook labels.

| KPI | Saved value |
|---|---:|
| READINGS | 1,800 |
| ACTUAL KWH | 23,24,076.78 |
| TARGET UTILIZATION | 102.8% |
| ENERGY COST | 2,07,23,248.24 |
| EXCESS KWH | 2,32,394.97 |
| CO2E KG | 12,33,222.38 |
| COST PER KWH | 8.92 |
| OVER-TARGET SHARE | 55.8% |

- Over target: 1,004 / 1,800 (55.8%).
- Factory has the highest over target share among site type groups: 62.3% (279/448).
- Warehouse has the lowest share: 52.3%.

## Workbook map and fields

| Sheet | Purpose |
|---|---|
| Dashboard | Four dropdown filters, eight KPIs and six Excel charts. |
| Raw Data | Unmodified synthetic inputs for this workbook. |
| Analysis Data | Input columns A:L plus visible calculated columns M:Q. |
| Pivot Reports | Nine native PivotTables. Monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Site_Type`, `Source`, `Shift`, `Status`, `Target_kWh`, `Actual_kWh`, `Tariff`, `Emission_Factor`, `Operating_Hours`.
- **Calculated fields:** `Readings`, `Over_Flag`, `Excess_kWh`, `Energy_Cost`, `Emission_kg`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

I checked the saved workbook structure, unique synthetic IDs, matching row counts in Raw Data and Analysis Data, and six saved control totals. I found no formula errors in the saved results.

I did not verify recalculation, PivotTable refresh or interactive controls in Excel 365 Desktop.

## Data export

[Source table CSV](data/raw_data.csv) contains 1,800 rows exported from the workbook. Calculated fields, where present, are exported as values.
