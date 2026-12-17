# Olist E-commerce Performance Analysis Dashboard (Excel)

Two-page interactive Excel dashboard built on the Olist Brazilian e-commerce dataset (about 443K rows across 6 tables).

## Business questions
1. Which product categories and states contribute the most revenue?
2. How often are deliveries late, and how does this relate to review scores?
3. What percentage of customers place a repeat order?
4. What are the monthly trends in orders and revenue?

## Tools
Excel: Power Query, Data Model (Power Pivot), DAX, PivotTables and PivotCharts, slicers, XLOOKUP and INDEX-MATCH, Data Validation, conditional formatting.

## What's inside
- Overview dashboard and Delivery & Reviews page, with slicers for year and state
- Data model with 6 tables and 5 relationships
- [16] DAX measures (revenue, AOV, late %, average review score, repeat %, and more)
- Data quality log with before/after row counts, data dictionary, assumptions and limitations
- QA checks that reconcile control totals after a refresh
- Insights sheet with findings, evidence and recommendations
- [Formula toolkit sheet with XLOOKUP, INDEX-MATCH, SUMIFS, COUNTIFS and AVERAGEIFS on a 500-row practice table] (delete this line if you did not finish it)

## Preview
![Overview](screenshots/dashboard-overview.png)
![Delivery and reviews](screenshots/dashboard-delivery.png)
![Data model](screenshots/data-model.png)

## Key findings
- Late deliveries are 6.77% of delivered orders (6,535 of 96,476).
- Average review score falls from 4.29 for on-time orders to 1.70 for orders delivered 8+ days late. This is an association, not proven cause.
- SP accounts for about 38% of revenue, and only 3.12% of customers place a repeat order.

## Data quality highlights
- price and freight_value were read 100x too large because of the Windows locale; fixed and verified against expected min/max.
- 551 excess reviews were removed (latest review kept per order).
- 610 products had no category and were labeled "unknown"; 2 missing category translations were added manually.

## Data and license
- Source: "Brazilian E-Commerce Public Dataset by Olist", published by Olist on Kaggle: (https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- License: CC BY-NC-SA 4.0 (https://creativecommons.org/licenses/by-nc-sa/4.0/)
- Changes made: the data was cleaned and transformed in Excel Power Query (data types, duplicate reviews removed, derived columns) and modeled in the Excel Data Model.
- The `raw data` folder contains the original CSV files so the analysis can be reproduced. This project uses 6 of them (orders, order items, customers, products, order reviews, category translation).
- This workbook and README are shared under the same license (CC BY-NC-SA 4.0), for non-commercial portfolio use.

## Notes
- The workbook stores the full data in its Data Model, so slicers, pivots and charts work without refreshing.
- To refresh Power Query on your own machine, download the `raw data` folder and point each query's Source step to your local copy.
- Open with desktop Excel (Microsoft 365) to use slicers and the Data Model.