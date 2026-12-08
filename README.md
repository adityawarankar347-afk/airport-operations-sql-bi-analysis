# Airport Operations & Passenger Traffic Analysis (SQL, Power BI & Python Dash)

An end-to-end aviation analytics project evaluating **134M flights**, **10B passengers**, and **3B miles flown** across **683 origin** and **708 destination airports** (1990–2009) using **SQL**, **Power BI**, and **Python (SQLAlchemy, Plotly, Dash)**.

![Airline Operations & Passenger Analysis Report](airport_dashboard.png)

## Executive KPI Summary (1990–2009)
* **Total Passengers:** **10 Billion** (peaking at **579M** in 2007 and **568M** in 2005)
* **Total Flights:** **134 Million** across **683 Origin** and **708 Destination Airports**
* **Total Distance Flown:** **3 Billion Miles**
* **Top Origin Hubs:** **ATL** (`0.58B`), **ORD** (`0.53B`), and **DFW** (`0.46B`)
* **Quarterly Flight Distribution:** **Q3** leads at **34.34M** flights, followed by **Q4** (`33.85M`), **Q2** (`33.71M`), and **Q1** (`32.38M`)

## SQL Analysis Scope (20 Business Problem Statements)
* **Foundational Operational Queries (`Airport_Normal_Questions.sql`):** Route passenger totals, seat utilization percentage, top 5 airport pairs, city-level hub departures, origin distance reach, monthly/yearly seasonality, underutilized routes (`< 0.5` passenger-to-seat ratio), top 3 busiest origin airports, feeder traffic into Bend, OR, and longest route distance.
* **Advanced Analytical Queries (`Airport_Challenging_Questions.sql`):** Peak vs. off-peak months using CTEs, YoY route passenger growth (`LAG()`), consistent multi-year route growth, flight-weighted seat utilization (`SUM() OVER ()`), city peak traffic months with tie handling, largest YoY passenger declines, underperforming high-frequency routes (`>= 10` flights and `< 50%` load factor), longest city-to-city average distances, annual growth rates, and distance-weighted busiest corridors.

## Interactive Dashboards & Storytelling
* **Power BI Executive Report (`airportreport.pbix` / `airport_rec.pdf`):** Geospatial route flow map, hub passenger rankings, quarterly flight volume, and multi-decade passenger trends with interactive date and city slicers.
* **Python Interactive Web App (`AirportProject.ipynb`):** Connects MySQL (`airport_db`) to Plotly Dash via SQLAlchemy/PyMySQL with multi-airport dropdown and date-range callbacks.
* **Business Presentation (`Airport_SQL_Project.pptx`):** 35-slide strategic deck translating SQL findings into route optimization, aircraft right-sizing, and seasonal capacity recommendations.

## Repository Files
* `Airport_Normal_Questions.sql` — SQL queries for Business Problem Statements 1–10.
* `Airport_Challenging_Questions.sql` — Advanced SQL queries (CTEs, window functions, YoY growth) for Business Problem Statements 11–20.
* `AirportProject.ipynb` — Interactive Plotly Dash web application connected to MySQL.
* `airportreport.pbix` & `airport_rec.pdf` — Power BI desktop report and exported PDF view.
* `airport_dashboard.png` — Visual preview of the Power BI executive report.
* `Airport_SQL_Project.pptx` — 35-slide executive presentation and strategic roadmap.

## Note on Dataset
The source `airports2` dataset is omitted due to file size; all SQL schemas, queries, interactive notebook code, and BI reports are included to reproduce the full workflow.
