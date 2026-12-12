# 30 · Insurance Claims & Risk

**Problem solved:** Flags claim groups that warrant earlier manual review, without treating a risk flag as proof of fraud.

[Download the Excel workbook](./10_Insurance_Claims_Risk.xlsx)

## Reporting scope

Review flags are rules-based signals for review, not proof of fraud or estimates of fraud losses.

**Data:** 1,800 synthetic records. `Record_ID` is a generated unique row identifier. The records do not contain real identifiers or rely on external data connections.

## Baseline dashboard

All filters set to **All**. Amounts and other units follow the workbook labels.

| KPI | Saved value |
|---|---:|
| CLAIMS | 1,800 |
| REVIEW CASES | 259 |
| REVIEW SHARE | 14.4% |
| CLAIM VALUE | 27,67,43,478.49 |
| PAID VALUE | 18,30,54,111.98 |
| REVIEW EXPOSURE | 3,99,42,260.49 |
| AVG PROCESS DAYS | 46.28 |
| PAYOUT SHARE | 66.1% |

- Review: 259 / 1,800 (14.4%).
- Travel has the highest review share among policy type groups: 15.5% (72/464).
- Health has the lowest share: 13.2%.

## Workbook map and fields

| Sheet | Purpose |
|---|---|
| Dashboard | Four dropdown filters, eight KPIs and six Excel charts. |
| Raw Data | Unmodified synthetic inputs for this workbook. |
| Analysis Data | Input columns A:L plus visible calculated columns M:Q. |
| Pivot Reports | Nine native PivotTables. Monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Policy_Type`, `Channel`, `Risk_Band`, `Status`, `Claim_Amount`, `Paid_Amount`, `Processing_Days`, `Evidence_Score`, `Prior_Claims`.
- **Calculated fields:** `Claims`, `Review_Flag`, `Review_Exposure`, `Settled_Flag`, `Unpaid_Amount`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

I checked the saved workbook structure, unique synthetic IDs, matching row counts in Raw Data and Analysis Data, and six saved control totals. I found no formula errors in the saved results.

I did not verify recalculation, PivotTable refresh or interactive controls in Excel 365 Desktop.

## Data export

[Source table CSV](data/raw_data.csv) contains 1,800 rows exported from the workbook. Calculated fields, where present, are exported as values.
