# Margin Watch: E-Commerce KPI & Profitability Analysis

*A synthetic multi-country e-commerce dataset analyzed in Power BI to uncover where revenue is strong but profit is leaking.*

---

## Overview
A mid-size online retailer selling across 7 countries and 8 product categories pulled a raw export from its order management system. The data had never been cleaned or analyzed. This project takes it from messy raw export to a cleaned, modeled, and visualized KPI dashboard with business recommendations.

## Business Questions
- Which categories and regions generate the most revenue, and which generate the most profit?
- Is discounting eating into margin more in some categories than others?
- What are the return and cancellation rates, and what drives them?
- How do order value and profitability differ across customer segments?
- Are there seasonal or monthly trends worth flagging?

Full scope: [PROJECT_BRIEF.md](PROJECT_BRIEF.md)

## Data
| Table | Grain | Rows |
|---|---|---|
| Orders | One row per order line | ~9,000 |
| Customers | One row per customer | ~1,800 |
| Products | One row per product | ~190 |

Time range: 2023-2025. The dataset is synthetic and intentionally messy. Column definitions: [data/data_dictionary.md](data/data_dictionary.md)

## Tools
Power BI (Power Query, DAX, data modeling) · Excel (source data) · Markdown (documentation)

## Data Cleaning
The raw `Orders` table contained 13 distinct quality issues, all cleaned in Power Query without modifying the source file. Highlights:

- **Duplicates:** removed on `Order Line ID`, the primary key.
- **Mixed date formats:** four formats standardized to a single Date type.
- **Missing Customer IDs:** 207 orders labelled `Unknown` instead of filled with invented values, so revenue stays in the totals.
- **Quantity typos:** ×100 data-entry errors (e.g. 400 instead of 4) verified individually and corrected.
- **Missing Unit Price:** recovered from the `Products` list price rather than estimated.
- **Inconsistent text:** casing, whitespace, and typos fixed in `Category` and `Order Status`, validated against the `Products` table.

Full step-by-step log with rationale: [report/cleaning_log.md](report/cleaning_log.md)

## Data Transformation
Six calculated columns were added to the Orders table (gross sales, discount amount, net sales, COGS, days to ship, discount band). Row-level values live in Power Query, while totals, margins, and rates are built as DAX measures. Details: [report/transformation_log.md](report/transformation_log.md)

## Data Model
*(Add after you build it)* Star schema: `Orders` fact table connected to `Customers`, `Products`, and `Date` dimensions with one-to-many relationships.

## Key Findings
*(Add after your analysis. 3-5 bullets, each with a number.)*

## Dashboard
*(Add screenshots from `outputs/screenshots/`)*

## Repository Structure
```
margin-watch-ecommerce-kpi-dashboard/
├── data/
│   ├── raw/
│   │   └── ecommerce_portfolio_raw_data.xlsx   # Raw data, untouched
│   └── data_dictionary.md                      # Description of all columns
│
├── powerbi/
│   └── margin_watch.pbix                       # Cleaning (Power Query), model, DAX, report
│
├── outputs/
│   ├── screenshots/                            # PNG of each report page
│   └── margin_watch_dashboard.pdf              # Exported report
│
├── report/
│   ├── cleaning_log.md                         # Every cleaning decision and why
│   ├── transformation_log.md                   # Every transformation & enriching decision and why
│   └── findings_summary.md                     # Insights and recommendations
│
├── PROJECT_BRIEF.md                            # Scope, goals, questions
└── README.md                                   # You are here
```

## Project Status
- [x] Project brief
- [x] Data dictionary
- [x] Data cleaning
- [x] Data Transformation & Enriching
- [ ] Data model and DAX measures
- [ ] Dashboard
- [ ] Findings report