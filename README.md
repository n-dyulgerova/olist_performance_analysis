
# Olist Performance Analysis | Excel, Power Query & Power Pivot

An interactive sales and delivery performance dashboard for Olist, built entirely in Excel. Power Query was used to prepare the data, Power Pivot to build the data model, and DAX to create the main KPIs.

## Goal

Give business users an interactive view of revenue, delivery performance and customer satisfaction. The aim was to bring the raw Olist tables into a structured data model and make the main performance measures easy to explore using slicers.

## Data Model

The source tables, including orders, order items, products, sellers, customers and reviews, were loaded and cleaned with Power Query.

In Power Pivot, the data was organised into a star-schema model with `FactSales` as the central table, linked to `Dim_Date`, `Dim_Product`, `Dim_Seller`, `Dim_Customer` and `Reviews_Summary`. `Dim_State` was kept as a standalone lookup table in the displayed model.

![Power Pivot Data Model](images/power-pivot-data-model.png)

### Key DAX Measures

- Revenue
- Total Orders
- Average Order Value (AOV)
- Average Delivery Days
- On-Time %
- Average Review

## Dashboard

The Executive Dashboard brings the main measures together with interactive slicers for year, month, state and product category.

The dashboard includes:

- Revenue trend by year and month
- On-time, delayed and not-delivered order split
- Seller performance table covering revenue, orders, average rating, AOV, delivery time and on-time percentage
- Average review score and delivery time by state
- Revenue and review score by product category

The slicers allow users to explore the results by different periods, states and product categories.

## Demo

The dashboard demo video shows how the slicers and cross-filtering work. Selecting a state or product category updates the dashboard visuals and KPIs.

[Dashboard Demo Video](Olist_Dashboard_Demo.mp4)

## Notes & Assumptions

- All monetary values, including revenue, price, freight and AOV, are in Brazilian Reals (BRL).
- 2016 was excluded from the analysis due to insufficient transaction volume.

## Tools

Excel, Power Query, Power Pivot, DAX



