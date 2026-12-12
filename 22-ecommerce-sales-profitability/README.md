# 22 · Sales & Profitability Analytics

**Problem solved:** Shows whether the channels with the most sales also earn the strongest contribution after discounts, refunds and costs.

[Download the Excel workbook](./02_Sales_Profitability_Synthetic.xlsx)

## Reporting scope

Use the dashboard to compare FY 2025 results by sales channel, region and product category.

**Data:** 1,260 independently generated, fictional order lines (one per order). All prices and costs are in INR, excluding tax. The records do not contain names or contact details and the workbook uses no live connections.

## Findings from the synthetic baseline

| Measure | Result |
|---|---:|
| Gross sales | ₹1,66,98,831 |
| Discounts | ₹18,50,859 |
| Refunds | ₹5,92,944 |
| Net sales | ₹1,42,55,028 |
| Product cost | ₹1,11,40,752 |
| Fulfillment cost | ₹1,64,759 |
| Contribution | ₹29,49,517 |
| Contribution margin | 20.7% |
| Units sold | 3,144 |

Direct produced the highest contribution (₹12,12,929) at a 25.5% margin. Retail generated the most net sales (₹49,24,525), but a lower 23.5% margin. Marketplace recorded ₹45,79,846 in net sales yet only a 12.6% margin. Compare discount, refund and fulfillment costs before increasing Marketplace promotions. These are modeled results, not a causal finding.

## KPI definitions

- **Gross sales:** Units × unit list price, before discounts and refunds.
- **Net sales:** Gross sales minus line-level discounts and refunds.
- **Product cost:** Units × unit cost. The model does not recover inventory value for returns.
- **Contribution:** Net sales minus product cost and line-level fulfillment expense. Fixed overhead, advertising, tax and payment fees are excluded.
- **Contribution margin:** Total contribution ÷ total net sales, not an average of row margins. A zero net-sales denominator yields n.a.
- **Units sold:** Units originally shipped, before any returns. The model records refunds as amounts, not quantities.

## Workbook map

| Sheet | Purpose |
|---|---|
| Dashboard | Channel and region dropdowns, four KPI cards, supplementary gross sales/refund totals, and two editable charts. |
| Trend Build | Filtered monthly and category summaries; formula-driven with SUMIFS. |
| Pivot Reports | Three native PivotTables for Channel, Region and Category. These are separate from the dashboard dropdowns. |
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

## Open and refresh

1. Set the Dashboard dropdowns or reset both to **All**. The dashboard recalculates without macros, Python, SQL or Power BI.
2. Edit the source values in **Orders**. If adding rows, extend both tables, fill the Margin Build formulas, and extend bounded reporting and Checks ranges. Keep the FY 2025 scope unless you intentionally update the reporting months. For new categories, also update dropdown options or the category summary, as applicable.
3. Select **Data → Refresh All** for the separate PivotTables. Update their source range if rows were added. Review Checks after recalculation; rebase the baseline control totals when intentionally replacing the dataset.

## Verification

My independent recalculation from all 1,260 inputs matched dashboard sales, refunds and contribution. All nine baseline controls passed. I checked the Marketplace + South filter outside Excel Desktop and reconciled net sales to ₹12,87,814 before resetting the dashboard to All. I checked the PivotTable records, two charts and two dropdowns in the saved workbook. No slicers are included; use the dashboard dropdowns and PivotTable field filters.

I did not verify recalculation, PivotTable refresh or interactive controls in Excel 365 Desktop.

## Data export

[Source table CSV](data/orders.csv) contains 1,260 rows exported from the workbook. Calculated fields, where present, are exported as values.
