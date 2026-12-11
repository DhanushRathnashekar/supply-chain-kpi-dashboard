# Supply Chain KPI Dashboard (Power BI)

A two-page Power BI dashboard, aligned to the SCOR model, that tracks five supply chain KPIs across 3 product categories and 5 suppliers, with a supplier scorecard, slicers and drill-down.

*Completed as an assigned analysis task during my volunteer Supply Chain Analyst role at Community Dreams Foundation (Oct 2025 – Oct 2026).*

Part of my supply chain analytics portfolio, alongside the [vendor performance dashboard](https://github.com/DhanushRathnashekar/vendor-performance-dashboard) and [procurement spend ABC dashboard](https://github.com/DhanushRathnashekar/procurement-spend-dashboard).

![Dashboard](dashboard.png)

## Headline KPIs

| KPI | Value |
| --- | --- |
| Total revenue | $577.6K (skincare 41%, haircare 29%, cosmetics 28%) |
| Average defect rate | 2.28% (above a 2% target) |
| Average lead time | 15.96 days (skincare longest at 16.7) |
| Average stock level | 47.8 units per SKU |
| Total shipping cost | $555 (sum of the per-SKU shipping cost field) |

## Key findings and recommendations

| Finding | Recommendation |
| --- | --- |
| Skincare is 41% of revenue and also has the longest lead time (16.7 days) | Hold a larger safety stock buffer on skincare SKUs |
| Supplier 5's defect rate (2.67%) is about 50% higher than Supplier 1's (1.80%) | Quality audit or dual sourcing for Supplier 5 |
| Supplier 1 has the best quality and the most revenue ($157.5K) but the highest total shipping cost | Review the logistics contract: a cost vs quality trade-off |
| Supplier 3 has the lowest total shipping cost with a 14.3-day lead time | Consider moving more volume to Supplier 3 |

## SCOR alignment

| SCOR process | KPI |
| --- | --- |
| Plan | Average stock level |
| Source | Defect rate by supplier |
| Deliver | Lead time, shipping cost, revenue |
| Return | Defect rate (quality failures that drive returns) |

## How it was built

1. **Power Query:** fixed data types, renamed columns, removed blanks and negative values, added a `Profit_Margin` column (revenue − costs).
2. **Page 1:** five KPI cards, four bar charts (revenue by category, defect rate by supplier, lead time by category, shipping cost by supplier), a supplier scorecard matrix, slicers for product and supplier, and drill-down from category to SKU on the revenue chart.
3. **Page 2:** overall supply chain health summary with findings and recommendations.

## Data

Kaggle [Supply Chain Analysis](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis) dataset: 100 SKUs, 24 columns, a beauty products business. It is a public sample dataset, so the findings show the method rather than describe a real company. 

## Tools

Power BI Desktop (Power Query, DAX, matrix, slicers, drill-down)

## Files

- `supply-chain-kpi-dashboard.pbix`: the Power BI report (2 pages)
- `dashboard.png`, `dashboard-page2.png`: screenshots of both pages
- `data/supply_chain_data.csv`: source data
