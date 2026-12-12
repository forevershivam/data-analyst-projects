# 02 · Sales & Profitability Analytics


## Business question

Do the channels that generate the most sales also deliver the best contribution margin? Use the dashboard to compare FY 2025 results by sales channel, region and product category.

**Data:** 1,260 independently generated, fictional order lines (one per order). All prices and costs are in INR, excluding tax. The workbook contains no source samples, names, contact details or live data connections.

## Findings from the synthetic baseline

| Measure | Result |
|---|---:|
| Gross sales | ₹16,698,831 |
| Discounts | ₹1,850,859 |
| Refunds | ₹592,944 |
| Net sales | ₹14,255,028 |
| Product cost | ₹11,140,752 |
| Fulfillment cost | ₹164,759 |
| Contribution | ₹2,949,517 |
| Contribution margin | 20.7% |
| Units sold | 3,144 |

Direct produced the highest contribution (₹1,212,929) at a 25.5% margin. Retail generated the most net sales (₹4,924,525), but a lower 23.5% margin. Marketplace recorded ₹4,579,846 in net sales yet only a 12.6% margin. Compare discount, refund and fulfillment costs before increasing Marketplace promotions. These are modeled results, not a causal finding.

## KPI definitions

- **Gross sales:** Units × unit list price, before discounts and refunds.
- **Net sales:** Gross sales minus line-level discounts and refunds.
- **Product cost:** Units × unit cost. The model does not recover inventory value for returns.
- **Contribution:** Net sales minus product cost and line-level fulfillment expense. Fixed overhead, advertising, tax and payment fees are excluded.
- **Contribution margin:** Total contribution ÷ total net sales, not an average of row margins. A zero net-sales denominator yields n.a.
- **Units sold:** Units originally shipped, before any returns. Refunds here are recorded as amounts, not quantities.

## Workbook map

| Sheet | Purpose |
|---|---|
| Dashboard | Channel and region dropdowns, four KPI cards, supplementary gross sales/refund totals, and two editable charts. |
| Trend Build | Filtered monthly and category summaries; formula-driven with SUMIFS. |
| Pivot Reports | Three native PivotTables for channel, region and category; independent from the dashboard dropdowns. |
| Margin Build | Order-level margin bridge with visible line-level formulas. |
| Orders | Synthetic source inputs in the SyntheticOrders Excel table. |
| Checks | Nine baseline controls for row coverage, refunds and the margin bridge. |
| START.HERE | Setup, refresh steps and constraints. |

## Data dictionary

| Field group | Definition |
|---|---|
| Order ID | Unique fictional row key (SYN-xxxxx). |
| Order date | Excel date in 2025; Month is derived for reporting. |
| Channel, region, category | Synthetic sales segment labels used by dropdowns, charts and PivotTables. |
| Units, unit price, unit cost | Shipped quantity and per-unit list price / product cost in INR. |
| Discount, refund, fulfillment | Line-level amounts in INR, not percentages. |

## Excel 365 refresh and verification

1. Set the Dashboard dropdowns or reset both to **All**. The dashboard recalculates without macros, Python, SQL or Power BI.
2. Edit the source values in **Orders**. If adding rows, extend both tables, fill the Margin Build formulas, and extend bounded reporting and Checks ranges. Keep the FY 2025 scope unless you intentionally update the reporting months. For new categories, also update dropdown options or the category summary, as applicable.
3. Select **Data → Refresh All** for the separate PivotTables. Update their source range if rows were added. Review Checks after recalculation; rebase the original control totals when intentionally replacing the dataset.

Independent recomputation from all 1,260 inputs matched dashboard sales, refunds and contribution. All nine baseline controls passed. The Marketplace + South filter was tested in the authoring engine and reconciled to ₹1,287,814 net sales before resetting to All. Three native PivotTable records, two charts and two dropdowns were checked in the exported file. The live Excel Desktop PivotTable refresh was not tested. No slicers are included; use the dashboard dropdowns and PivotTable field filters.


## Source data and verification

[Source table CSV](data/orders.csv) contains 1,260 rows exported from the workbook. Calculated fields, where present, are exported as values. The original workbook remains the working model and preserves native Excel components. Package inspection found 2 PivotTable definitions and 0 slicer container part(s); this does not establish successful Desktop Excel refresh or interactivity.

## Final formatting and verification

Cell fonts use Arial (10 pt for normal data; larger headings and KPI text retained). Freeze panes removed. Original chart, PivotTable and slicer package parts are preserved byte-for-byte. The supplied formula caches contain no Excel error cells. No fresh formula-level audit, live pivot refresh or slicer interaction test was performed.

[Download the Excel workbook](./02_Sales_Profitability_Synthetic.xlsx)
