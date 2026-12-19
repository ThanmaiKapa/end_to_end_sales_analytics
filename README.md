# End-to-End Sales Analytics Case Study (SQL, Power Query, Power BI)

## Overview
An end-to-end e-commerce sales analytics project covering database modeling in PostgreSQL, ETL and data cleaning in SQL and Power Query, and interactive executive reporting in Power BI (DAX).

- **Dataset:** [E-Commerce Data Warehouse Dataset (Kaggle)](https://www.kaggle.com/datasets/shandeep777/e-commerce-data-warehouse-dataset)
- **Scale:** ~790K order lines, ~103K returns, ~90K customers, 1,260 products, 113 locations, and 14 payment methods across a 366-day calendar.

## Tech Stack
- **Database & Modeling:** PostgreSQL (7-table star schema)
- **Data Cleaning & Transformation:** SQL (staging tables, date normalization), Power Query
- **Analytics & Visualization:** Power BI Desktop, DAX (12 measures)

## Data Model (Star Schema)
Modeled a 7-table star schema with 2 fact tables and 5 dimension tables connected via one-to-many (`1:*`) single-direction relationships:
- **Fact tables:** `fact_orders` (790,732 rows), `fact_returns` (103,035 rows)
- **Dimension tables:** `dim_calendar` (366), `dim_customer` (90,832), `dim_product` (1,260), `dim_location` (113), `dim_payment` (14)

![Star Schema](images/star_schema.png)

## Key Metrics (DAX)
Built 12 core measures organized in a dedicated `_Measures` table:
- `Gross Revenue`, `Net Revenue`, `Total Discounts`, `Total Refunds`, `Net Revenue After Refunds`
- `Total Orders`, `Total Units Sold`, `AOV`
- `Discount Rate %`, `Return Rate %`, `MoM Revenue Growth %`, `Avg Customer Rating`

## Dashboard Preview

### Page 1: Executive Revenue and Performance Overview
Tracks top-line revenue, refunds, orders, AOV, return rate, monthly trend, regional sales, payment method mix, and customer income brackets.

![Executive Overview](images/page1_overview.png)

### Page 2: Product, Returns and Customer Experience
Breaks down category profitability and return rates, top 10 return reasons, discount vs. return rate correlation, and average delivery delays by region.

![Product and Returns](images/page2_returns_products.png)

## Key Insights
- **Revenue & Refunds:** ₹34.27B in net revenue across 342K orders (AOV ₹100.20K), with a 13.03% overall return rate and ₹11.98M in refunds.
- **Seasonality:** Monthly revenue dipped in February and peaked in April before stabilizing in H2.
- **Regional Performance:** North (₹9.6B) and South (₹9.4B) drove the highest revenue, while delivery delays stayed consistent across regions (~0.45–0.46 days).
- **Payments & Customers:** UPI led payment volume at 28.7% (₹9.84B), and Middle-income customers generated the highest revenue share (₹11.9B).
- **Top Return Drivers:** Size mismatch (4.2K), missing accessories (3.1K), and wrong size (3.0K) were the top reasons for returns.

## Repository Structure
- `sql/sales_analytics.sql` — DDL, staging loads, and 7 EDA queries
- `powerbi/ecommerce_sales_dashboard.pbix` — Power BI report and DAX model
- `images/` — Dashboard and star schema screenshots

## How to Run Locally
1. Download the CSV files from the [Kaggle dataset](https://www.kaggle.com/datasets/shandeep777/e-commerce-data-warehouse-dataset).
2. Create a PostgreSQL database (`ECOMMERCE_DB`) and run the DDL section of `sql/sales_analytics.sql`.
3. Load the CSV files into the tables using `psql` `\copy` commands (update file paths to match your local folder).
4. Run the `INSERT INTO` staging transforms and verify row counts.
5. Open `powerbi/ecommerce_sales_dashboard.pbix` in Power BI Desktop, update the PostgreSQL server/database credentials if prompted, and click **Refresh**.
