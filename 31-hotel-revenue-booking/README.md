# 11 · Hotel Booking & Revenue

[Download the Excel workbook](./11_Hotel_Booking_Revenue.xlsx)

## Business question and scope

Compare cancellation and realized booking revenue across booking channels and room types. There is no available-room inventory. The workbook does not report occupancy or RevPAR.

**Data:** 1,800 synthetic records. `Record_ID` is a generated unique row identifier. No original sample workbook, real identifiers or external data connection is included.

## Baseline dashboard

All filters set to **All**. Amounts and other units follow the workbook labels.

| KPI | Saved value |
|---|---:|
| BOOKINGS | 1,800 |
| CANCELLATIONS | 292 |
| CANCEL RATE | 16.2% |
| REALIZED REVENUE | 3,93,76,836.32 |
| LOST BOOKED VALUE | 77,13,241.87 |
| STAYED NIGHTS | 7,579 |
| REALIZED ADR | 5,195.52 |
| AVG LEAD DAYS | 45.17 |

- Cancelled: 292 / 1,800 (16.2%).
- Suite has the highest cancelled share among room type groups: 17.9% (110/615).
- Standard has the lowest share: 14.2%.

## Workbook map and fields

| Sheet | Purpose |
|---|---|
| Dashboard | Four dropdown filters, eight KPIs and six Excel charts. |
| Raw Data | Unmodified synthetic inputs for this workbook. |
| Analysis Data | Input columns A:L plus visible calculated columns M:Q. |
| Pivot Reports | Ten native PivotTables; monthly PivotTable slicers are separate from dashboard dropdowns. |
| Chart Data | The dashboard’s chart series and their formulas. |
| Project Guide | Assumptions, refresh workflow, control totals and observations. |

- **Source fields:** `Record_ID`, `Month`, `Region`, `Room_Type`, `Channel`, `Guest_Segment`, `Status`, `Booked_Nights`, `Nightly_Rate`, `Lead_Days`, `Guests`, `Booked_Value`.
- **Calculated fields:** `Bookings`, `Cancel_Flag`, `Lost_Booked_Value`, `Realized_Revenue`, `Stayed_Nights`.

## Open and refresh

Open in Excel 365 Desktop. On **Dashboard**, select filter values or reset all four to **All**. The slicers apply to the monthly PivotTable rather than the dashboard. To replace or append records, keep the source archive in **Raw Data**, paste validated inputs into columns A:L of `AnalysisTable`, and fill M:Q on new rows. Extend the dashboard lists and chart summary for new category values. Use **Data → Refresh All** and reconcile the **Project Guide** controls; rebase baseline totals for a different dataset. No Python, SQL, VBA or Power BI is required.

## Verification

Confirmed six worksheets, ten readable PivotTable definitions, six readable native charts, three slicer-cache definitions, unique synthetic IDs, raw-to-analysis row parity, and six matching saved control totals. No cached Excel formula errors were found. Live Excel Desktop recalculation, slicer clicks, refresh and full visual review were not verified.


## Source data and verification

[Source table CSV](data/raw_data.csv) contains 1,800 rows exported from the workbook. Calculated fields, where present, are exported as values. The original workbook remains the working model and preserves native Excel components. Package inspection found 9 PivotTable definitions and 1 slicer container part(s); this does not establish successful Desktop Excel refresh or interactivity.

## Final formatting and verification

Cell fonts use Arial (10 pt for normal data; larger headings and KPI text retained). Freeze panes removed. Original chart, PivotTable and slicer package parts are preserved byte-for-byte. The supplied formula caches contain no Excel error cells. No fresh formula-level audit, live pivot refresh or slicer interaction test was performed.
