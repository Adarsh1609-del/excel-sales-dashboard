# Excel Sales Dashboard

A sales analysis and dashboard project built in Excel from a sample dataset —
cleaning with Power Query, analysis with Pivot Tables, and a KPI dashboard
that answers: *where is revenue coming from, and how is it trending?*

> **Sample data:** `data/sales_data.csv` contains 240 fictional practice
> orders from 2025, created for this project. All figures below are computed
> from that file.

## Dataset

`data/sales_data.csv` — 240 orders with these columns:

| Column | Description |
| --- | --- |
| `order_id` | Unique order ID (ORD-1001 … ORD-1240) |
| `order_date` | Order date in 2025 |
| `region` | North, South, East, West, Central |
| `category` | Electronics, Home & Kitchen, Clothing, Office Supplies |
| `product` | Product name (16 products) |
| `channel` | Online, Retail Store, Distributor |
| `units_sold` | Units in the order |
| `unit_price_inr` | Price per unit (₹) |
| `discount_pct` | Discount applied (0–15%) |
| `revenue_inr` | Order revenue after discount (₹) |

## How the dashboard was built

1. **Power Query cleaning** — imported the CSV, set correct data types
   (dates as dates, revenue as currency), removed duplicates, checked for
   blanks, and added `Month` and `Quarter` columns from `order_date`.
   Full steps: [docs/dashboard-guide.md](docs/dashboard-guide.md).
2. **Pivot Table analysis** — revenue by region, category, channel and month;
   units and average order value alongside.
3. **KPI dashboard** — headline KPI cards, a monthly revenue trend chart,
   region and category bar charts, and slicers for region/category/channel so
   the whole view filters together.

## Key insights (from the sample data)

- **Total revenue: ₹1,00,43,549** (≈ ₹1.00 crore) across **240 orders** and
  **3,645 units**; average order value **₹41,848**.
- **West is the strongest region** with ₹42,44,367 — **42.3%** of all revenue,
  well ahead of South (₹27,66,532). Central is smallest at ₹6,80,342 (6.8%).
- **Electronics leads categories** at ₹32,89,653 (32.8%), closely followed by
  Home & Kitchen at ₹30,44,636. Office Supplies is last at ₹17,79,524.
- **Top product by revenue is the Office Chair** (₹13,10,254), then Air Fryer
  (₹12,63,407) and Smart Watch (₹12,49,591) — high price beats high volume.
- **Distributor is the biggest channel** (₹38,05,533, 37.9%), ahead of Online
  (₹31,41,432) and Retail Store (₹30,96,584) — a fairly balanced mix.
- **Revenue peaks in July** (₹12,57,333) and stays strong through the
  October–December festive quarter (₹12,13,881 / ₹11,88,622 / ₹10,10,305),
  while March is the weakest month (₹4,59,863).

## Skills demonstrated

Power Query (import, type fixes, custom columns, refresh) · Pivot Tables and
Pivot Charts · slicers · KPI card design · XLOOKUP for lookups · turning raw
rows into a one-page story.

## Files

- `data/sales_data.csv` — the sample dataset
- `docs/dashboard-guide.md` — step-by-step guide to rebuild the dashboard
