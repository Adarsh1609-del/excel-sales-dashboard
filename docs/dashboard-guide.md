# Dashboard Build Guide

Step-by-step guide to rebuild the Excel Sales Dashboard from
`data/sales_data.csv` (240 sample orders from 2025).

## 1. Import and clean with Power Query

1. **Data → Get Data → From File → From Text/CSV**, select `sales_data.csv`.
2. Click **Transform Data** to open Power Query.
3. Set data types: `order_date` → Date, `units_sold` and `discount_pct` →
   Whole Number, `unit_price_inr` and `revenue_inr` → Decimal Number.
4. **Home → Remove Rows → Remove Duplicates** on `order_id`.
5. Check for blanks: filter each column and confirm no `(null)` values.
6. Add helper columns:
   - **Add Column → Date → Month** on `order_date` → `Month`
   - **Add Column → Date → Quarter** on `order_date` → `Quarter`
   - **Add Column → Custom Column**: `Revenue Check` =
     `[units_sold] * [unit_price_inr] * (1 - [discount_pct] / 100)` and
     confirm it matches `revenue_inr` (rounding aside).
7. **Close & Load** to a table named `Sales`.

When new data arrives, paste it over the CSV and press **Data → Refresh All** —
every cleaning step replays automatically.

## 2. Pivot Table analysis

Create these Pivot Tables from the `Sales` table:

| Pivot | Rows | Values |
| --- | --- | --- |
| Revenue by region | `region` | Sum of `revenue_inr`, % of grand total |
| Revenue by category | `category` | Sum of `revenue_inr`, Sum of `units_sold` |
| Revenue by channel | `channel` | Sum of `revenue_inr` |
| Monthly trend | `Month` | Sum of `revenue_inr` |
| Top products | `product` | Sum of `revenue_inr`, sorted descending |

Expected headline results: total revenue **₹1,00,43,549**; West region
**₹42,44,367** (42.3%); Electronics **₹32,89,653**; best month **July**
(₹12,57,333); top product **Office Chair** (₹13,10,254).

## 3. KPI cards

On a `Dashboard` sheet, add four KPI cards using formulas over the table:

- **Total Revenue** — `=SUM(Sales[revenue_inr])`
- **Total Orders** — `=ROWS(Sales)`
- **Units Sold** — `=SUM(Sales[units_sold])`
- **Avg Order Value** — `=AVERAGE(Sales[revenue_inr])`

Format revenue with Indian digit grouping and no decimals.

## 4. Charts and slicers

1. **Monthly trend** — line/column Pivot Chart from the monthly Pivot Table.
2. **Region** and **category** — sorted bar Pivot Charts.
3. **Insert → Slicer** for `region`, `category` and `channel`; connect each
   slicer to all Pivot Tables via **Report Connections** so one click filters
   the whole dashboard.
4. Keep the layout to one screen: KPI cards on top, trend chart below-left,
   region/category charts below-right, slicers on the side.

## 5. Checks before sharing

- Pivot grand total equals the KPI total revenue.
- Slicers filter every chart (test one region, then clear).
- No `#DIV/0!` or blank categories; dates sorted Jan → Dec.
