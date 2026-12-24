# Validation

## Source integrity

Original filename: Amazon Sales Data India(2).xlsx  
Repository copy: data/Amazon_Sales_Data_India.xlsx  
Size: 858,342 bytes  
SHA-256: `3a96bee1154336d797fbb78df4737a047c1827b1a13fb71798e71df63255a0f9`

The original and repository copy are byte-identical. All 10,000 rows and 13 fields in the dashboard Data tab match the source workbook, including every Order_Date string. No missing source cells, duplicate order IDs or invalid line-sales calculations were found.

## Calculations

Headline checks passed against an independent source calculation. Monetary comparisons allowed INR 0.02 for floating-point calculation differences. Counts matched exactly.

| Analysis cell | Metric | Expected |
| --- | --- | ---: |
| C6 | Total Sales | 155,789,893.89 |
| C7 | Total Profit | 33,167,008.49 |
| C8 | Orders | 10,000 |
| C9 | Units Sold | 22,436 |
| C12 | Net Sales | 140,141,151.25 |
| C14 | Returned Orders | 485 |
| C15 | Cancelled Orders | 500 |

## Interactive tests

The exported XLSX was reopened and recalculated in the authoring engine. Each filter was changed independently and compared with the same subset calculated directly from source rows.

| Filter cell | Test value | Expected recorded sales (INR) |
| --- | --- | ---: |
| B7 | 2024 | 57,012,820.13 |
| F7 | Electronics & Mobiles | 123,569,507.07 |
| K7 | Karnataka | 24,415,704.16 |
| P7 | UPI | 78,515,436.26 |
| U7 | Amazon (FBA) | 107,528,288.07 |

Combined filter: 2024 + Pantry & Groceries + Karnataka matched 49 orders and INR 69,010.13 in sales. A no-match selection produced 0 orders and n.a. for AOV. Tests changed an in-memory reopened copy only. The delivered file retains All in every filter.

Native Excel desktop testing was not available. All five saved dropdown validations and seven source-linked charts were checked in the XLSX package. PDF and PNG are default-view snapshots and do not change when the workbook filters change.
