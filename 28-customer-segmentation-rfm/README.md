# 08 · Customer Segmentation & RFM Analysis


## Business question

Which shoppers should get a loyalty offer, a win-back test, or a nudge to make a second purchase?

The analysis covers **2,768 synthetic retail orders** for **480 fictional shoppers** in 2025. The snapshot is 31 December 2025. Amounts are net of refunds, excluding tax, in INR. The workbook uses Excel 365 only and contains no real customer data, external data connections, Python or SQL dependency.

## Dashboard findings

- The **89 champions** account for **₹44.76 lakh**, or **44.8%** of the ₹100.02 lakh net sales. Test early access or a loyalty perk against a holdout rather than discounting every champion.
- **124 at-risk shoppers** generated **₹23.31 lakh** historically. Start with a capped win-back test. Treat historical spend as prior value, not predicted uplift.
- **80 dormant shoppers** generated **₹7.27 lakh**. Use a cheaper reactivation channel first and measure repeat purchases, net of offer costs and refunds.

## Workbook map

| Tab | Use |
|---|---|
| Dashboard | Eight formula-driven KPIs and two charts. The Home region dropdown filters the customer view. |
| Pivot Reports | Formula-backed reconciliation views and three native PivotTables: segment, region and campaign. |
| Customer RFM | One row per customer, with last purchase, recency, frequency, net spend, bands, segment and campaign. |
| Rules | The as-of date, scoring thresholds, and one campaign action per segment. |
| Orders | One row per unique order with typed dates, gross amount and refunds. |
| Checks | Reconciles buyer allocation, order coverage, order counts and net sales back to the source. |
| START.HERE | Instructions and data provenance. |

## Data dictionary and scoring

| Field | Meaning |
|---|---|
| Order ID / Customer ID | Fictional order key and link to the unique customer roster. |
| Order date / Channel / Category | Purchase date, ordering channel and primary product group. |
| Gross / Refund / Net INR | Gross ex-tax value, refunded amount, and their difference. |
| Valid purchase | 1 for a positive-net order. A fully refunded order is not a purchase for frequency or recency. |
| Last purchase / Recency | Latest eligible purchase on or before the snapshot; elapsed days from that date to the snapshot. |
| Frequency / Monetary | Count of eligible order IDs, counted once at receipt grain, and cumulative net INR through the snapshot. |
| Home region | Assigned shopper region, not the location of an individual order. |

Precedence is explicit: no purchases → Not eligible; recent, high-frequency and high-value → Champions; active repeat buyers → Loyal; recent low-frequency → New or promising; more than 180 days since last purchase → Dormant; lapsed repeat → At risk; otherwise → Needs attention. Thresholds are editable on Rules. Review how results change at an earlier snapshot date and keep the recency thresholds increasing.

## Refresh and verification

1. To test a scenario, change Dashboard!D5 or the snapshot and cutoffs on Rules. The dashboard and formula-based reports recalculate.
2. Edit order amounts, refunds or dates within the saved customer blocks. Keep the existing customer IDs and block boundaries; the order block lookup trades unrestricted row moves for fast recalculation. Do not sort the physical rows into a different grouping. If adding customers or rows, extend each affected customer formula block, source table, report, and check range; update the native pivot source and rebase the snapshot controls if replacing the dataset. Date edits use the current snapshot's cutoff and the available history only.
3. Use Data → Refresh All for the separate PivotTables. Dashboard filtering uses a dropdown, not a slicer. Live PivotTable refresh was not tested in Excel Desktop.
4. Eight workbook checks pass in the saved sample. The all-region dashboard reconciles to ₹10,001,886. Switching to North recalculated the dashboard to ₹2,451,415, matching an independent sum; the saved view was restored to All. No cached formula errors were detected.


## Source data and verification

[Source table CSV](data/orders.csv) contains 2,768 rows exported from the workbook. Calculated fields, where present, are exported as values. The original workbook remains the working model and preserves native Excel components. Package inspection found 2 PivotTable definitions and 0 slicer container part(s); this does not establish successful Desktop Excel refresh or interactivity.

## Final formatting and verification

Cell fonts use Arial (10 pt for normal data; larger headings and KPI text retained). Freeze panes removed. Original chart, PivotTable and slicer package parts are preserved byte-for-byte. The supplied formula caches contain no Excel error cells. No fresh formula-level audit, live pivot refresh or slicer interaction test was performed.

[Download the Excel workbook](./08_Customer_Segmentation_RFM.xlsx)
