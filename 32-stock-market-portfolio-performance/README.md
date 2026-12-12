# 32 · Portfolio Trade Performance

**Problem solved:** Compares hypothetical trading strategies by after-fee results and performance against a synthetic benchmark.

[Download the Excel workbook](./12_Portfolio_Trade_Performance.xlsx)

## Reporting scope

This is not historical market data, a time-weighted portfolio return, or investment advice.

**Data:** 1,800 synthetic records. `Record_ID` is a generated unique row identifier. The records do not contain real identifiers or rely on external data connections.

## Baseline dashboard

All filters set to **All**. Amounts and other units follow the workbook labels.

| KPI | Saved value |
|---|---:|
| CLOSED TRADES | 1,800 |
| LOSS TRADES | 660 |
| LOSS SHARE | 36.7% |
| CAPITAL DEPLOYED | 18,96,27,886.42 |
| NET P&L | 44,79,821.86 |
| RETURN ON CAPITAL | 2.4% |
| FEES | 2,84,441.69 |
| EXCESS P&L | 21,20,560.24 |

- Loss: 660 / 1,800 (36.7%).
- Financials has the highest loss share among sector groups: 40.2% (187/465).
- Technology has the lowest share: 33.2%.

## Workbook map and fields

| Sheet | Purpose |
|---|---|
| Dashboard | Four dropdown filters, eight KPIs and six Excel charts. |
| Raw Data | Unmodified synthetic inputs for this workbook. |
| Analysis Data | Input columns A:L plus visible calculated columns M:Q. |
| Pivot Reports | Nine native PivotTables. Monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Sector`, `Strategy`, `Holding_Band`, `Status`, `Capital`, `Proceeds`, `Fees`, `Holding_Days`, `Benchmark_PL`.
- **Calculated fields:** `Trades`, `Loss_Flag`, `Loss_Amount`, `Net_PL`, `Excess_PL`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

I checked the saved workbook structure, unique synthetic IDs, matching row counts in Raw Data and Analysis Data, and six saved control totals. I found no formula errors in the saved results.

I did not verify recalculation, PivotTable refresh or interactive controls in Excel 365 Desktop.

## Data export

[Source table CSV](data/raw_data.csv) contains 1,800 rows exported from the workbook. Calculated fields, where present, are exported as values.
