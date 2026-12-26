# Samsung Executive Dashboard and Supply Chain Report

A Power BI dashboard and a three-page written report on a consumer electronics business for FY 2023-2024: revenue and margin by product category, manufacturing quality, supplier and carrier performance, and inventory health.

This is a practice case study built on a modelled dataset, not Samsung's published results and not an official Samsung document. The report PDF is written in the voice of a Samsung business intelligence unit and the repo carries the Samsung name; the work, the model and the conclusions are the project's own.

## What the dashboard covers

`Sam.pbix` has two pages.

**Samsung Executive Dashboard**: KPI cards for total revenue, profit, cost, units sold, profit margin, year over year growth and average order value; a map of revenue by country; revenue by product; profit by category; revenue by month with year as series; slicers for product and channel.

**Supply Chain & Operations**: KPI cards for units produced, defects, defect rate, average supplier quality, average lead time, current stock and low stock count; units produced by facility with defect rate as a tooltip; shipping cost by carrier; supplier quality against procurement cost; stock level by category and product with reorder point and safety stock as tooltips.

## What the report says

`Samsung_Executive_Report.pdf` is three pages and carries these figures.

- Total net revenue $176.95M, profit $48.56M, average margin 27.4%, year over year growth 99%.
- Revenue by category: Smartphone $98.7M at 26.1% margin, Television $26.6M at 31.1%, Tablet $20.1M at 25.9%, Appliance $16.4M at 31.3%, Wearable $15.1M at 25.7%. Smartphones are 56% of revenue while televisions and appliances carry the higher margins.
- Three production sites (Gumi Manufacturing 1, Thai Nguyen Plant, Gumi Appliance Plant) with defect rates of 0.628%, 0.632% and 0.627% against a 1% target.
- Five suppliers with procurement spend, quality score and average lead time. BOE Technology is flagged as the highest risk, with the lowest quality score at 95.6.
- Four carriers with shipping cost and delay rate: Maersk Line 10.39%, DHL Express 8.01%, Kuehne+Nagel 6.41%, UPS Worldwide 7.22%.
- Stock across distribution centres 9,297 units, 36.3 days of cover, with Galaxy S24 Ultra, Galaxy Z Fold5 and the OLED 65" 4K below their reorder points.

## The model

The dashboard reads a star schema held inside the `.pbix`: `dim_product`, `dim_customer`, `dim_date`, `dim_facility`, `dim_supplier`, `fact_shipment`, `fact_procurement`, `fact_inventory`, and a `KPIs` table of measures. The data files behind it are not in the repo, so the model can be explored but not rebuilt from what is committed here.

## Files

| File | What it is |
| --- | --- |
| `Sam.pbix` | Power BI dashboard, two pages |
| `Samsung_Executive_Report.pdf` | Written report, three pages |

## How to open it

Power BI Desktop for `Sam.pbix`, any PDF reader for the report.
