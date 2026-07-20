# Digital Platform Performance & User Behavior Analysis

## Project Overview

This project serves as the final capstone for the data analytics internship at LogicStacks. The objective is to analyze user behavior within a digital platform, identify key drop-off points in the conversion funnel, and provide actionable business recommendations based on marketing and engagement metrics.

## The Business Problem

A digital company needs data-driven insights to understand:

* How users move through the platform (Funnel Analysis).
* Where users drop off in the conversion pipeline.
* Which marketing channels yield the highest efficiency and ROI.
* Which devices generate the most valuable engagement.
* Which global regions drive the most revenue.

## Data Source

The analysis is based on the `Business_Platform_Performance.csv` dataset, a daily aggregated data mart containing over 10,000 records of digital marketing performance.

* **Key Dimensions:** `Date`, `Marketing_Channel`, `Region`, `Device`
* **Key Metrics:** `Impressions`, `Website_Clicks`, `Lead_Signups`, `Total_Orders`, `Total_Revenue`

## Tech Stack & Methodology

* **SQL Server (SSMS):** Used for initial data ingestion, structural validation, and writing high-level aggregate queries to extract initial insights.
* **Power BI:** Used as the primary visualization engine to build an interactive, end-to-end executive dashboard.
* **DAX (Data Analysis Expressions):** Utilized to create dynamic calculated measures for conversion rates, overall efficiency, and Average Order Value (AOV).

## Key Deliverables

1. **SQL Query Scripts:** Aggregation scripts calculating step-by-step funnel drop-offs, channel efficiency, and regional revenue.
2. **Interactive Dashboard:** A Power BI report featuring:
* Executive KPI cards (Revenue, Orders, Conversion Rate).
* A visual conversion funnel.
* Marketing channel performance matrix.
* Demographic breakdowns (Device and Region).


3. **Business Recommendations:** Strategic insights derived from the data (e.g., highlighting the disparity between mobile traffic volume and desktop conversion rates).

## Author

*Shahmir Ali, LogicStacks*
