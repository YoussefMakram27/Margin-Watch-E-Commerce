# Transformation & Enrichment Log — Margin Watch

**Tool:** Power BI (Power Query)
**Input:** the cleaned `Orders`, `Customers`, and `Products` tables (see [cleaning_log.md](cleaning_log.md))
**Principle:** row-level facts are added as columns in Power Query. Anything that sums, averages, or divides across rows (profit, margins, rates, growth) is built later as a DAX measure so it recalculates correctly under every filter.

---

## Summary

| Table | Columns added | Status |
|---|---|---|
| Orders | 6 | Enriched |
| Customers | 0 | No changes needed |
| Products | 0 | No changes needed |

---

## New Columns in `Orders`

Added in this order, because each builds on the previous ones.

| # | Column | Type | Logic | Why it is needed |
|---|---|---|---|---|
| 1 | `Gross Sales` | Currency | `Quantity × Unit Price` | Demand at sticker price, before any discount |
| 2 | `Discount Amount` | Currency | `Gross Sales × Discount` | Measures how much price is given away |
| 3 | `Net Sales` | Currency | `Gross Sales − Discount Amount` | The headline sales figure after discounts |
| 4 | `COGS` | Currency | `Quantity × Cost Price` | Product cost, needed for gross profit and margin |
| 5 | `Days to Ship` | Whole number | `Ship Date − Order Date` in days. Null when `Ship Date` is null | Fulfillment speed |
| 6 | `Discount Band` | Text | No Discount / Low / Medium / High, based on `Discount` (thresholds: [confirm yours, e.g. Low = 1-10%, Medium = 11-20%, High = 21%+]) | Lets discounts be compared in groups to test margin impact |

---

## Design Decisions

- **Columns versus measures.** These six values describe a single order line, so they are columns. Ratios such as margin % and average order value are deferred to DAX, because averaging row-level ratios gives the wrong answer.
- **`Days to Ship` is left null when there is no ship date.** Cancelled and unshipped orders never shipped, so a zero or a guess would distort shipping KPIs. Shipping-time analysis covers shipped orders only.
- **`Discount Band` instead of the raw discount.** The raw percentage has only a few distinct values, but grouping gives clean visuals and makes the break-even discount analysis easy to read.
- **Negative quantities (returns).** [State the convention you chose in the cleaning log, and how it flows into `Gross Sales`, `Net Sales`, and `COGS`.]
- **Naming.** The sales column is called `Net Sales` and means the value of goods after discount, before returns, shipping, fees, and tax.

## Intentionally Not Added Yet

- **Profit** and **margin %** will be DAX measures: `Total Profit = Total Net Sales − Total COGS − Total Shipping Cost`. [If you created Profit as a column, add it to the table above and note the formula.]
- Return rate, cancellation rate, average order value, repeat customer rate, and growth rates are all DAX measures.

---

## Validation

- [ ] `Gross Sales − Discount Amount = Net Sales` on every row
- [ ] One order checked by hand: `Quantity × Unit Price × (1 − Discount)` matches `Net Sales`
- [ ] `COGS` equals `Quantity × Cost Price` on a sample of rows
- [ ] `Days to Ship` has no negative values and is null exactly where `Ship Date` is null
- [ ] `Discount Band` has no nulls, and the count of rows across bands equals the total row count
- [ ] No unexpected nulls in the six new columns

## Limitations

- `COGS` uses the cost price stored on each order line, so it does not reflect supplier price changes over time.
- Net Sales excludes tax, shipping fees charged to customers, and payment fees, because the dataset does not contain them.
- Returned and cancelled orders are still in `Net Sales`. Exclude or separate them in measures according to the revenue recognition rule stated in the cleaning log.