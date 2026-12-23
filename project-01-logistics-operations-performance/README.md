# Project 01 — Logistics Operations Performance (Jan–Jun 2026)

> **Data disclaimer:** This project uses **synthetic shipment data** created for portfolio and analytical demonstration purposes. It does not represent real companies, carriers or customers.

![Power BI Overview](screenshots/01_dashboard.png)

## Business Question
Where are delivery reliability and profitability weakest across clients, lanes and carriers, and what should operations review first?

## Executive Summary
Analysis of **240 shipments** (1 Jan – 29 Jun 2026) across **6 clients, 8 transport lanes and 6 carriers**. The analysis is built in **Excel** (data validation, calculated columns, PivotTables, KPI dashboard, ranked recommendations) and extended with a **3-page Power BI dashboard** (Calendar table, DAX measures, interactive slicers).

Realised revenue (cancelled shipments excluded) was **€194,880.72**, with **€38,007.03** in gross margin (**19.50%**). **65.42%** of shipments arrived on time, and the disruption rate (Delayed + Cancelled) was **17.92%**. The main finding is that "Delivered" status hides late deliveries: **40 shipments marked Delivered arrived late**.

## Key Findings
1. **"Delivered" does not mean on time.** 82.08% of shipments were marked Delivered, but only 65.42% arrived on time: 40 delivered shipments were late, and 83 of 240 (34.58%) were not on time overall.
2. **Sarajevo–Belgrade** has the lowest on-time rate: 17 of 35 shipments (48.57%) were not on time.
3. **Zenica–Budapest** has the highest disruption rate: 7 of 30 shipments (23.33%) were delayed or cancelled, and it carries the most gross margin on disrupted shipments (about €1,502 of €7,323.67 in total).
4. **Carrier disruption ranges from 11.63% (EuroLine) to 20.93% (TransitPro).** Balkan Cargo (20.00%) is almost the same as TransitPro; Dinaric Freight has the highest not-on-time rate (45.16%).
5. **Client gaps:** Apex Components has the highest disruption rate (25.00%) and UrbanHome the highest not-on-time rate (42.22%).
6. **Lane-carrier combinations (small samples, indicative only):** Sarajevo–Split / TransitPro and Sarajevo–Zagreb / TransitPro both show 37.50% disruption (3 of 8 each). The Zagreb pair also has a low margin (16.67%), while the Split pair does not (22.24%).

## KPI Summary
| KPI | Value | Definition |
| --- | --- | --- |
| Total Shipments | 240 | Unique `Shipment_ID` records (0 duplicates, 0 nulls) |
| Revenue (realised) | €194,880.72 | Revenue excluding cancelled shipments |
| Carrier Cost (realised) | €156,873.69 | Carrier cost excluding cancelled shipments |
| Gross Margin (realised) | €38,007.03 | Revenue − carrier cost, before overheads |
| Gross Margin % | 19.50% | Gross Margin / Revenue |
| On-Time Delivery Rate | 65.42% | 157 on-time / 240 shipments (cancelled counted as not on time) |
| Disruption Rate | 17.92% | (34 Delayed + 9 Cancelled) / 240 |
| Not On-Time Rate | 34.58% | 83 shipments with `On_Time = No` / 240 (includes delivered-late and cancelled) |

## Recommendations (ranked)
| Priority | Recommendation |
| --- | --- |
| **High** | Track delivery against the promised time, not only shipment status; report On-Time Rate next to Delivered % |
| **High** | Investigate dispatch schedules, transit times and border delays on Sarajevo–Belgrade |
| **High** | Review delayed and cancelled shipments on Zenica–Budapest to find recurring reasons |
| **Medium** | Review delivery requirements and coordination for Apex Components and UrbanHome |
| **Medium** | Run carrier reviews (TransitPro, Balkan Cargo, Dinaric Freight) and use EuroLine as an internal benchmark |
| **Medium** | Review pricing and carrier costs on low-margin routes that also disrupt |
| **Low / Monitor** | Track small-sample lane-carrier combinations over a longer period before reallocating volume |

The full table, with supporting evidence, business impact, KPIs to monitor and evidence strength, is in the `Recommendations` sheet of the workbook.

## Tools & Methods
- **Excel:** structured table (`tbl_shipments`), data validation and integrity checks, calculated columns (realised revenue, margin and cost, cost and margin per km, flags), PivotTables, KPI sheet, dashboard, executive summary, recommendations.
- **Power BI:** Calendar table related to the shipments table, DAX measures (On-Time %, Disruption %, Not On-Time %, Gross Margin %, Cost per km, Margin per km, Margin at Risk), slicers for client, carrier and month.
- **Dashboard pages:** *Overview* (KPIs, monthly trend, status split), *Lanes & Carriers* (disruption and on-time comparison, Lane × Carrier matrix, margin vs disruption), *Problem Areas* (watchlist table, client and lane breakdowns, cost and margin per km).
- **Validation:** Power BI figures were reconciled with the Excel KPIs and the raw data (240 shipments, 65.42% on-time, 17.92% disruption, 19.50% gross margin).

## Limitations
- **Synthetic data**, built for demonstration only.
- **Gross margin** is revenue minus carrier cost; overheads and administrative costs are excluded.
- **No root-cause fields:** the data has no delay or cancellation reasons, dispatch times or border waiting times, so the findings show *where to look*, not *why*.
- **Small samples:** many lane-carrier combinations have fewer than 10 shipments. The Power BI watchlist shows only combinations with at least 8 shipments, and the lane-carrier findings should be treated as indicators, not conclusions.
- **Cancelled shipments** are excluded from revenue, cost and margin, but counted as not on time and as disrupted.

## Repository Structure
```text
project-01-logistics-operations-performance/
├── README.md
├── excel/
│   └── Logistics_Operations_Performance.xlsx
├── powerbi/
│   ├── Logistics_Operations_Performance.pbix
└── screenshots/
    ├── 01_dashboard.png
    ├── 02_lanes_and_carriers.png
    ├── 03_problem_areas.png
    └── 04_excel_dashboard.pdf  
```

## Skills Demonstrated
Data validation and cleaning · KPI design and definitions · PivotTables · DAX measures and data modelling · dashboard design · root-cause hypothesis framing · prioritised business recommendations · stating limitations honestly.

