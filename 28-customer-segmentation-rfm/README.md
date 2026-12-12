# 28 · Customer Segmentation & RFM Analysis

**Problem solved:** Groups shoppers by recency, frequency and spending so the team can choose between loyalty, win-back and second-purchase offers.

[Download the Excel workbook](./08_Customer_Segmentation_RFM.xlsx)

## Reporting scope

The analysis covers **2,768 synthetic retail orders** for **480 fictional shoppers** in 2025. The snapshot is 31 December 2025. Amounts are net of refunds, excluding tax, in INR. The workbook uses Excel 365 only and contains no real customer data, external data connections, Python or SQL dependency.

## Dashboard findings

- The **89 champions** account for **₹44.76 lakh**, or **44.8%** of the ₹100.02 lakh net sales. Test early access or a loyalty perk against a holdout rather than discounting every champion.
- **124 at-risk shoppers** generated **₹23.31 lakh** historically. Start with a capped win-back test. Treat historical spend as prior value, not predicted uplift.
- **80 dormant shoppers** generated **₹7.27 lakh**. Use a cheaper reactivation channel first and measure repeat purchases, net of offer costs and refunds.

## Workbook map

| Tab | Use |
|---|---|
| Dashboard | Eight formula-driven KPIs and two charts. The Home region dropdown filters the customer view. |
| Pivot Reports | Formula-backed reconciliation views plus three native PivotTables: Segment, Region and Campaign. |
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

## Open and refresh

1. To test a scenario, change Dashboard!D5 or the snapshot and cutoffs on Rules. The dashboard and formula-based reports recalculate.
2. Edit order amounts, refunds or dates within the saved customer blocks. Keep the existing customer IDs and block boundaries; the order block lookup trades unrestricted row moves for fast recalculation. Do not sort the physical rows into a different grouping. If adding customers or rows, extend each affected customer formula block, source table, report, and check range; update the native pivot source and rebase the snapshot controls if replacing the dataset. Date edits use the current snapshot's cutoff and the available history only.
3. Use Data → Refresh All for the separate PivotTables. Dashboard filtering uses a dropdown, not a slicer.

## Verification

Eight workbook checks passed in the saved model. The all-region dashboard reconciles to ₹1,00,01,886. I switched the region to North and matched the dashboard total of ₹24,51,415 to an independent sum. I then reset the dashboard to All. I found no formula errors in the saved results.

I did not verify recalculation, PivotTable refresh or interactive controls in Excel 365 Desktop.

## Data export

[Source table CSV](data/orders.csv) contains 2,768 rows exported from the workbook. Calculated fields, where present, are exported as values.
