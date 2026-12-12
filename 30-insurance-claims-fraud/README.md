# 10 · Insurance Claims & Risk

[Download the Excel workbook](./10_Insurance_Claims_Risk.xlsx)

## Business question and scope

Compare claims and review exposure by policy type, channel and risk band to plan review capacity. Review flags are rules-based signals for review, not proof of fraud or estimates of fraud losses.

**Data:** 1,800 synthetic records. `Record_ID` is a generated unique row identifier. No original sample workbook, real identifiers or external data connection is included.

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
| Pivot Reports | Ten native PivotTables; monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Policy_Type`, `Channel`, `Risk_Band`, `Status`, `Claim_Amount`, `Paid_Amount`, `Processing_Days`, `Evidence_Score`, `Prior_Claims`.
- **Calculated fields:** `Claims`, `Review_Flag`, `Review_Exposure`, `Settled_Flag`, `Unpaid_Amount`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

Confirmed six worksheets, ten readable PivotTable definitions, six readable native charts, three slicer-cache definitions, unique synthetic IDs, raw-to-analysis row parity, and six matching saved control totals. No cached Excel formula errors were found. Live Excel Desktop recalculation, slicer clicks, refresh and full visual review were not verified.


## Source data and verification

[Source table CSV](data/raw_data.csv) contains 1,800 rows exported from the workbook. Calculated fields, where present, are exported as values. The original workbook remains the working model and preserves native Excel components. Package inspection found 9 PivotTable definitions and 1 slicer container part(s); this does not establish successful Desktop Excel refresh or interactivity.

## Final formatting and verification

Cell fonts use Arial (10 pt for normal data; larger headings and KPI text retained). Freeze panes removed. Original chart, PivotTable and slicer package parts are preserved byte-for-byte. The supplied formula caches contain no Excel error cells. No fresh formula-level audit, live pivot refresh or slicer interaction test was performed.
