# Project 02 — Sales & Revenue Analytics (Calendar Year 2025)

> **Data disclaimer:** This project uses **synthetic sales data** created for portfolio and analytical demonstration purposes. It does not represent a real company, customers or products.

![Power BI Executive Summary](screenshots/02_pbi_sales_overview.png)

## Business Context
A fictional multi-channel retailer wants to understand revenue, profitability, product performance, customer segments, regional and channel sales, discounting and returns, and turn a raw sales export into a reliable, decision-ready report.

## Business Questions
1. Which products and categories generate the most revenue and gross profit?
2. Which sales channels and regions perform best?
3. How do discounts affect gross profit and margin?
4. Which customer segments contribute most to revenue and profitability?
5. Are there monthly or seasonal patterns?
6. What share of sales is returned?

## Executive Summary
Analysis of **847 order lines (520 orders)** placed between **1 Jan and 31 Dec 2025**, covering 16 products in 4 categories, 4 regions, 4 sales channels and 3 customer segments. The raw export was audited and cleaned with **Power Query**, analysed in **Excel** (KPIs, PivotTables, dashboard) and presented in a **4-page Power BI dashboard**.

The business generated **€146,990.37** in net revenue and **€65,220.37** in gross profit (**44.37%** margin). Online is the largest channel (41.92% of revenue), while Wholesale has the highest discount rate (15.12%) and the lowest margin (39.50%). Two products, Ergonomic Chair and Smart Watch, generate 31.8% of revenue.

## KPI Summary
| KPI | Value | Definition |
| --- | --- | --- |
| Net Revenue | €146,990.37 | Gross sales − discount |
| Gross Profit | €65,220.37 | Net revenue − COGS (before operating expenses) |
| Gross Margin % | 44.37% | Gross profit / net revenue |
| Total Orders | 520 | Unique `Order_ID` (847 order lines) |
| Average Order Value | €282.67 | Net revenue / total orders |
| Units Sold | 2,547 | Sum of `Quantity` |
| Total Discount | €13,580.01 | Sum of `Discount_EUR` |
| Discount Rate | 8.46% | Total discount / gross sales (€160,570.38) |
| Return Rate | 3.31% | Returned order lines (28) / all order lines (847); 2.57% of revenue |

## Key Findings
1. **Channels:** Online is the largest channel (€61.6K, 41.92% of revenue, 45.10% margin). Retail Store has the best margin (46.90%) with the lowest discount rate (4.00%).
2. **Wholesale discounting:** Wholesale has the highest discount rate (15.12%) and the lowest gross margin (39.50%), and brings in 18.47% of revenue (€27.2K).
3. **Concentration:** Ergonomic Chair (€25.2K) and Smart Watch (€21.5K) make up 31.8% of revenue, and neither had any returns. Vacuum Cleaner is the third-largest product (€15.6K) but has a below-average margin (38.20%).
4. **Categories:** Home & Kitchen (€43.9K) and Electronics (€43.4K) lead on revenue. Sports & Outdoors is the smallest category (€18.8K) but has the highest margin (54.12%) and the highest return rate (5.12%).
5. **Regions:** Western is the largest region (€41.8K, 28.5% of revenue). Margins are similar across regions (43.9–45.0%), but Central has a much higher return rate (5.69% vs 2.2–2.8% elsewhere).
6. **Customer segments:** Consumers generate 55.7% of revenue (€81.8K). Corporate customers receive the highest discounts (12.18% vs 7.04% for Consumer) and have a lower margin (42.06% vs 45.27%).
7. **Seasonality:** Revenue was highest in January, March and April (about €14.6K per month) and lowest in October (€9.6K, with only 34 orders).
8. **Returns:** Resistance Bands (9.26%), Air Fryer (6.82%) and Water Bottle (6.56%) have the highest product return rates. Only 28 order lines were returned in total, so product-level rates rest on small counts.

## Recommendations
| Priority | Recommendation | KPI to monitor |
| --- | --- | --- |
| **High** | Review wholesale discount rules (caps or volume tiers); it combines the highest discount and lowest margin | Discount rate and GM% by channel |
| **High** | Review discount levels for Corporate customers, who receive the highest discounts at a lower margin | Discount rate and GM% by segment |
| **Medium** | Reduce dependence on two products: monitor stock availability for Ergonomic Chair and Smart Watch | Revenue share of top 2 products |
| **Medium** | Investigate high returns in Central region and in Sports & Outdoors (Resistance Bands, Water Bottle) | Return rate by region, category and product |
| **Medium** | Test growth for Sports & Outdoors, whose margin is the highest but revenue is the lowest, while addressing returns | Category revenue and margin |
| **Low** | Plan promotions and inventory around the autumn dip (October) | Monthly revenue and orders |

## Data Preparation & Audit
- **Source:** synthetic order-line export (`Raw_Data`, 856 rows).
- **Cleaning (Power Query):** removed 9 non-data rows (3 blank rows and 6 note rows), trimmed whitespace and standardised case in Region (15 values), Sales_Channel (14) and Product_Category (9), converted data types, and kept 10 blank `Ship_Date` values (not required for the KPIs).
- **Validation:** 0 duplicate `Order_Line_ID`; all financial fields reconcile (Gross Sales, Discount, Net Revenue, COGS, Gross Profit: 0 errors); `Order_ID` repeats on multi-line orders by design.
- **Result:** 847 clean order lines, 520 unique orders.

## Tools & Methods
- **Power Query:** cleaning, standardisation and data-type steps.
- **Excel:** structured table (`tbl_sales`), data audit and check columns, PivotTables (product, customer, trend, region, discounts and returns), KPI sheet, dashboard.
- **Power BI:** 4-page dashboard with a date slicer and region and channel slicers: *Executive Summary*, *Product & Customer Analysis*, *Region & Sales Channel Analysis*, *Discounts & Returns Analysis*.
- **Validation:** Power BI figures reconciled with the Excel KPIs and recomputed from the cleaned data.

## Limitations
- **Synthetic data**, built for demonstration only.
- **Gross profit** excludes operating expenses, so it is not net profit.
- **Small counts:** only 28 order lines were returned, so product-level return rates are indicative. Customer-level rankings include customers with only 1–2 orders.
- **Time period:** one calendar year based on `Order_Date`; some ship dates fall in January 2026. Seasonality is observed in a single year only.
- **No cost-to-serve data:** returns, shipping and operating costs are not included.

## Repository Structure
```text
project-02-sales-revenue-analytics/
├── README.md
├── excel/
│   └── Project_02_Sales_Revenue_Analytics.xlsx
├── powerbi/
│   ├── sales_revenue_analytics.pbix
│   └── sales_revenue_analytics.pdf
└── screenshots/
    ├── 01_excel_dashboard.png
    ├── 02_pbi_sales_overview.png
    ├── 03_pbi_product_customer.png
    ├── 04_pni_region_channels.png
    └── 05_pbi_discounts_returns.png
```

## Skills Demonstrated
Data auditing and cleaning (Power Query) · KPI design · PivotTables · DAX measures and dashboard design · profitability, discount and returns analysis · business recommendations · stating limitations honestly.

