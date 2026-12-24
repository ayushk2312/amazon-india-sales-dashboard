# Amazon India Sales Dashboard

**Student:** Ayush Kumar  
**Tool used:** Microsoft Excel workbook with formula-linked dropdown filters and native charts

## 1. Project overview

This dashboard helps Manoj present Amazon India sales performance to his manager Ravi. It brings sales, profit, products, order status, payment, fulfillment and state performance into one dashboard, with clear definitions for recorded sales and failed-order exposure.

## 2. Dataset

The supplied workbook contains **10,000 rows and 13 columns**, with one unique order per row. Order dates run from **1 January 2024 to 30 August 2026**. The dataset covers five categories, 25 products, five payment methods, three fulfillment methods, four order statuses and ten states.

The original workbook is preserved without editing in `data/Amazon_Sales_Data_India.xlsx`. The dashboard's `Data` tab contains the same 13 source fields and values. Dates remain the original ISO date strings. `Prepared` holds derived fields separately.

| Field | Meaning |
| --- | --- |
| Order_ID | Unique order identifier |
| Order_Date | Original order date in YYYY-MM-DD format |
| Category | Product category |
| Product | Product name |
| Quantity | Units ordered |
| Unit_Price_INR | Price before discount, in rupees |
| Discount_Pct | Discount as a fraction, displayed as a percentage |
| Total_Sales_INR | Recorded order value after discount |
| Profit_INR | Profit supplied in the dataset |
| Payment_Method | Payment channel |
| Fulfillment | Fulfillment arrangement |
| Order_Status | Delivered, Shipped, Returned or Cancelled |
| Ship_State | Destination state |

The dashboard covers each section of the brief: overall KPIs and monthly trends, category and top-product performance, order status and failed-order exposure, and payment, fulfillment and geographic performance.

## 3. Data preparation

- Checked all 130,000 source cells: no missing values were found.
- Checked Order_ID: 10,000 distinct IDs and no duplicate order rows.
- Validated date strings, numeric columns, positive integer quantities and discount bounds.
- Confirmed that each line's sales matches `Quantity × Unit_Price_INR × (1 − Discount_Pct)` within INR 0.011, allowing normal rounding to paise.
- Created Year and Month from the original date string without overwriting the date column.
- Created `Active_Order`: 1 for Delivered or Shipped, otherwise 0.
- Created `Selected_Order`: 1 when all five dashboard dropdown conditions match, otherwise 0. Each filter also accepts All.
- Did not remove or overwrite returned and cancelled rows. Their recorded values remain in Total Sales, and are separated in the revenue bridge. Their supplied profit is zero. Net Sales and Units Sold exclude these rows.

## 4. KPI definitions and full-dataset results

All formulas below operate on the currently selected orders. The default is All for every filter.

| KPI | Definition | Default result |
| --- | --- | ---: |
| Total Sales | Sum of Total_Sales_INR, across every order status | INR 155,789,893.89 |
| Total Profit | Sum of Profit_INR | INR 33,167,008.49 |
| Total Orders | Count selected rows; Order_ID is unique | 10,000 |
| Total Units Sold | Quantity on Delivered and Shipped rows | 22,436 |
| Average Order Value | Total Sales / Total Orders | INR 15,578.99 |
| Profit Margin | Total Profit / Total Sales | 21.29% |
| Delivered Orders | Count of Delivered rows | 8,147 |
| Shipped Orders | Count of Shipped rows | 868 |
| Returned Orders | Count of Returned rows | 485 |
| Cancelled Orders | Count of Cancelled rows | 500 |
| Return Rate | Returned Orders / Total Orders | 4.85% |
| Cancellation Rate | Cancelled Orders / Total Orders | 5.00% |
| Net Sales | Sales on Delivered and Shipped rows | INR 140,141,151.25 |
| Returned Value | Sales on Returned rows | INR 7,960,583.45 |
| Cancelled Value | Sales on Cancelled rows | INR 7,688,159.19 |

Total Sales means **recorded gross order value**, including returned and cancelled rows. It is not cash collected. Net Sales here means the value remaining after excluding failed orders; it still includes shipped orders provisionally. Shipped values and quantities are not confirmed deliveries. Return and cancellation values are not measured accounting losses because refund, handling-cost and recovery data are unavailable.

AOV and Profit Margin use the same recorded gross-sales base as Total Sales. Net margin would use a different denominator and is not the headline margin. Undefined rates show `n.a.` when no selected orders exist.

For example, `Analysis!C6` uses:

```excel
=SUMIFS(Data!$H$2:$H$10001,Prepared!$E$2:$E$10001,1)
```

`Analysis!C9` additionally requires the active-order flag:

```excel
=SUMIFS(Data!$E$2:$E$10001,Prepared!$E$2:$E$10001,1,Prepared!$D$2:$D$10001,1)
```

The dashboard cards link to Analysis. All category, product, channel, state and monthly summaries apply the same selected-order condition. Top products are ranked dynamically using RANK, COUNTIF, INDEX and MATCH, with deterministic tie handling.

## 5. Dashboard preview

![Full dashboard](screenshots/dashboard.png)

Open `screenshots/dashboard.pdf` for the full dashboard without Excel. The readable four-page section export is `documentation/Dashboard_Sections.pdf`.

## 6. Key findings

1. **Sales increased on a comparable period.** From 1 January to 30 August, recorded sales rose from INR 38,251,700.72 in 2025 to INR 41,350,200.73 in 2026, an **8.10% increase**. Profit rose from INR 8,014,077.28 to INR 8,833,475.92. Comparing all of partial 2026 with full-year 2025 would misstate the trend.
2. **Electronics dominates the value mix.** Electronics & Mobiles contributes INR 123,569,507.07, or **79.32% of Total Sales**, and INR 26,310,257.24 of profit. Laptop Backpack is the largest product by recorded sales at INR 26,529,187.41. This concentration makes product availability and quality in this category particularly important.
3. **Failed orders affect 9.85% of orders.** There are 485 returned and 500 cancelled orders. Together they carry **INR 15,648,742.64** in recorded value, about 10.04% of Total Sales. Electronics has 164 returns and 136 cancellations, while Apparel has the highest cancellation count at 148. Count and value should both guide investigation.
4. **UPI and Amazon FBA account for most business volume.** UPI contributes **50.40% of sales** and INR 16,653,494.14 of profit. Amazon (FBA) contributes **69.02% of sales** and INR 22,882,414.52 of profit. These are contribution measures, not evidence that either channel causes higher sales or lower costs.
5. **Maharashtra is the largest market in this dataset.** It contributes INR 29,554,237.21 in recorded sales (**18.97%**), INR 6,301,731.56 in profit and 1,840 orders. Karnataka follows with INR 24,415,704.16 in sales. Their combined sales share is about **34.64%**.

## 7. Recommendations

1. **Investigate failed orders where exposure is greatest.** Start with Electronics returns and Apparel cancellations. Add reason codes, refund amounts and recovery details before estimating the financial benefit of corrective action. The current INR 1.56 crore exposure is not an assumed recoverable saving.
2. **Protect service quality in the largest segments.** Monitor availability and fulfillment for high-value Electronics products, and track UPI checkout reliability and FBA delivery outcomes. These segments represent most recorded sales, so disruptions can affect a large part of the business.
3. **Plan inventory by state and comparable season.** Review replenishment and delivery performance first in Maharashtra and Karnataka, which account for roughly 34.64% of sales. Set targets using matched months, then assess stockouts, unit demand and costs before increasing capacity.

## 8. How to use the dashboard

1. Open `dashboard/Amazon_India_Dashboard.xlsx` in Excel and choose the Dashboard tab.
2. Use the amber dropdowns in row 7: Year (B7), Category (F7), State (K7), Payment (P7) and Fulfillment (U7).
3. Filters combine with AND. For example, 2024 + Pantry & Groceries + Karnataka shows only those matching orders.
4. All cards, charts and tables are linked to the filtered summaries. Reset every dropdown to All for the default view.
5. Scroll through the four numbered sections. The Analysis tab exposes the formulas, Data holds source fields, Prepared exposes inclusion rules, and Guide explains the definitions.
6. Keep workbook calculation set to Automatic. If an application shows stale values, recalculate the workbook.

These are **formula-driven dropdown filters, not native PivotTable slicers**. New rows are not automatically incorporated: the model is bounded to the supplied 10,000 orders. Extend all source, preparation and summary ranges before using a larger dataset.

## 9. Validation and limitations

- Preserved the original dataset byte for byte. The SHA-256 is recorded in `documentation/Validation.md`.
- Reconciled headline metrics to an independent calculation from all source rows.
- Reopened the exported workbook and tested all five filters separately, a combined filter, and a no-match case.
- Visually reviewed dashboard exports and workbook views. Automated checks used the authoring calculation engine. Microsoft Excel desktop was unavailable for a native-engine UI test.
- The supplied data is a training dataset. No claim is made that it represents actual audited Amazon India results or realistic product prices.
- Only ten supplied states are covered. There are no customer IDs, return reasons, cost breakdowns, settlement dates or delivery completion dates.
- 2026 ends on 30 August. The README's growth comparison uses exactly 1 January through 30 August in each year.
- Dropdown filters provide interactivity. Native slicers, Power Query, macros and Power BI are not included.

AI assistance was used for implementation and documentation. The formulas, methods and assumptions are exposed so the student can review and explain the work.
