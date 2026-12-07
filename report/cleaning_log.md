# Cleaning Log — Margin Watch: E-Commerce KPI & Profitability Analysis

**Tool:** Power BI (Power Query)
**Source:** `data/raw/ecommerce_portfolio_raw_data.xlsx` (never modified; all cleaning is replayed from raw via Applied Steps)
**Principle:** Never invent data. Where a value could not be verified, it was flagged (e.g. `Unknown`) or recovered from a trusted source table rather than guessed.

---

## Summary

| Table | Rows before | Rows after | Issues found | Status |
|---|---|---|---|---|
| Orders | [8963] | [8831] | 13 | Cleaned |
| Customers | [1815] | [1800] | 2 | Cleaned |
| Products | [189] | [189] | 0 | Validated, no changes |

---

## Orders

| # | Issue | Check performed | Action taken | Rationale | Impact |
|---|---|---|---|---|---|
| 1 | Duplicate rows | Checked uniqueness of `Order Line ID` | Removed duplicates on `Order Line ID` | It is the table's primary key, so each value must appear once | [132] rows removed |
| 2 | ID format consistency | Inspected `Order ID` and `Order Line ID` patterns | Confirmed consistent format, no changes needed | Prevents join and grouping errors | None |
| 3 | Mixed date formats | Reviewed `Order Date` and `Ship Date` | Parsed all variants and standardized both to `MM/DD/YYYY` (Date type) | Required for time-based analysis and the Date table relationship | [ ] values converted |
| 4 | Missing Customer ID | Counted nulls and validated IDs against `Customers` | Replaced 207 null values with `Unknown` | Imputing a random ID would fabricate customer behavior; `Unknown` keeps the revenue in totals while staying visibly unattributed | 207 rows |
| 5 | Product ID validity | Checked format and matched against `Products` | Confirmed all IDs match the catalog | Guarantees the join to `Products` has no orphans | [0] orphans found |
| 6 | Quantity outliers | Flagged extreme values and investigated each against surrounding rows | Corrected confirmed typos (e.g. 400 → 4) | Values were a clear ×100 data-entry pattern, not real bulk orders | [6] rows corrected |
| 7 | Numeric precision | Reviewed decimals on `Unit Price`, `Cost Price`, `Discount` | Rounded all three to 2 decimals | Removes floating-point noise for clean aggregation | All rows |
| 8 | Missing Unit Price | Counted nulls | Merged with `Products` and filled with `List Price` | List price is the trusted catalog value for the same product | [113] rows filled |
| 9 | Text inconsistencies | Profiled `Category`, `Sub-Category`, `Order Status` | Trimmed whitespace, standardized casing, fixed typos, validated `Category`/`Sub-Category` against `Products` | Prevents one category from splitting into several groups | [18] values fixed |
| 10 | Missing Discount | Counted nulls in `Discount` | [Describe your decision, e.g. treated as 0% / left null] | [Why] | [~3000 ] rows |
| 11 | Missing Ship Date | Compared nulls against `Order Status` | [Describe your decision, e.g. left null for Cancelled/Pending orders] | A missing ship date is expected when an order has not shipped, so it is not an error | [~1000 ] rows |
| 12 | Missing Shipping Cost | Counted nulls in `Shipping Cost` | [Describe your decision, e.g. filled with 0 / median by Ship Mode / left null] | [Why] | [177] rows |
| 13 | Negative quantities | Compared negative `Quantity` rows against `Order Status` | [kept as returns / converted to absolute value and relied on `Order Status`] | Returns were recorded inconsistently (some negative, some only flagged by status), so one convention was needed before calculating Revenue | [192] rows |

## Customers

| # | Issue | Check performed | Action taken | Rationale | Impact |
|---|---|---|---|---|---|
| 1 | Inconsistent customer names | Compared names across records sharing the same `Customer ID` | Standardized the names so each `Customer ID` has one consistent name [and removed the duplicate records] | A key must identify exactly one customer, otherwise the one-to-many relationship to `Orders` breaks | [ ] records |
| 2 | Missing Email | Counted nulls in `Email` | Left as null, no imputation | Emails cannot be guessed, and the column is not used by any KPI | [75] rows (~4%) |

## Products

Profiled all columns, checked ID uniqueness and format, and found no issues. No transformations applied.

---

## Known Limitations & Assumptions

- Orders with `Customer ID = Unknown` are included in revenue/profit KPIs but excluded from customer-level metrics (e.g. repeat purchase rate).
- Filling missing `Unit Price` with `List Price` assumes no price override was intended; the separate `Discount` column still applies.
- Missing `Ship Date` values are left as null for orders that never shipped, so shipping-time metrics only cover shipped orders.
- Negative quantity convention: [state it again in one sentence, since it affects Revenue and Return Rate].
- Missing `Email` values do not affect any analysis in this project.

---

## Validation After Cleaning

- [ ] `Order Line ID` is unique
- [ ] `Customer ID` is unique in `Customers`
- [ ] No nulls in key columns (`Order ID`, `Product ID`, `Order Date`)
- [ ] All `Product ID` values exist in `Products`
- [ ] Dates fall within the expected range (2023-2025) and `Ship Date` >= `Order Date`
- [ ] `Category` and `Order Status` each have only canonical values
- [ ] Row counts reconcile with the table above