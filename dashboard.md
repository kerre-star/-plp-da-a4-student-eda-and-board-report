# Duka Electronics: Looker Studio Dashboard

## Live dashboard

**Public link:** [https://datastudio.google.com/s/t4It2xuLT9Q](https://datastudio.google.com/reporting/e3b10c70-8b5a-434d-ac45-8e4f1310c154)

The dashboard is shared with **Anyone with the link can view** and is built from the same 1,000 orders (1 January to 29 June 2026) as the board report.

## Screenshots

![Dashboard overview: scorecards, monthly trend and breakdowns](figures/dashboard_overview.png)

![Dashboard with the channel filter and date range applied](figures/dashboard_filters.png)

## What the dashboard shows

| Element | Content | Looker Studio setup |
|---|---|---|
| **Scorecard 1** | Total revenue (KES 71.8M for the full period) | Metric: `SUM(revenue)` |
| **Scorecard 2** | Number of orders (1,000) | Metric: `Count Distinct` of `order_id` |
| **Scorecard 3** | Average order value (KES 71,793) | Calculated field: `SUM(revenue) / COUNT_DISTINCT(order_id)` |
| **Trend** | Monthly revenue, which peaks in April | Time series, dimension `order_date`, granularity Month, metric `SUM(revenue)` |
| **Breakdown 1** | Revenue by branch, sorted, Nairobi highlighted | Bar chart, dimension `branch`, sorted by revenue descending |
| **Breakdown 2** | Revenue by product, sorted, Laptop highlighted | Bar chart, dimension `product`, sorted by revenue descending |
| **Filter controls** | Date range and channel | Date range control, plus a drop-down control on `channel` |

All charts respond to both controls. Colours follow the board report: redberry `#8E0000` for the highlight and teal `#0BA184` as the accent, with grey for everything else. Each chart has an insight title (for example "Nairobi earns 36% of revenue") and a text box gives the source: *Duka Electronics order data, 1 Jan to 29 Jun 2026*.

## How the data was prepared

`board_report.ipynb` exports `duka_dashboard_data.csv` (columns: `order_id`, `order_date`, `branch`, `product`, `channel`, `quantity`, `unit_price`, `revenue`, `price_band`, `day_type`). The file was imported into Google Sheets, then added to Looker Studio as the data source with `order_date` typed as a Date and `revenue` as a Number.

## Cross-check against the notebook

The dashboard's numbers should match the pandas results in `board_report.ipynb`:

| Figure | Value |
|---|---|
| Total revenue | KES 71,792,500 |
| Orders | 1,000 |
| Average order value | KES 71,792.50 |
| Nairobi revenue | KES 26,106,100 (36.4%) |
| Laptop revenue | KES 41,535,000 (57.9%) |
| Best month (April) | KES 13,518,300 |
