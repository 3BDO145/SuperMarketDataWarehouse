# Supermarket Data Warehouse

A small data warehouse for supermarket sales data. The project models the data as a **star schema** in **MySQL** and loads it with a **Python ETL** script (Pandas + SQLAlchemy).

## Overview

The source is a single flat CSV file of supermarket invoices. The project:

1. Designs a star schema (one fact table and five dimension tables) and creates it in MySQL with SQL DDL.
2. Extracts the CSV, builds each dimension, generates surrogate keys, and maps them into the fact table.
3. Loads all tables into MySQL.

## Star Schema

![Star schema](star_diagram.png)

| Table | Type | Rows | Description |
|---|---|---|---|
| `Sales_Fact` | Fact | 1,000 | One row per invoice: quantity, unit price, tax, total, cogs, gross income, gross margin percentage, rating |
| `Branch_Dimension` | Dimension | 3 | Branch name and city |
| `Customer_Dimension` | Dimension | 4 | Customer type (Member / Normal) and gender |
| `Product_Line_Dimension` | Dimension | 6 | Product line name |
| `Payment_Dimension` | Dimension | 3 | Payment method (Ewallet / Cash / Credit card) |
| `Date_Dimension` | Dimension | 89 | Date with month, year, quarter, and day of week |

Each dimension has an integer primary key, and `Sales_Fact` references all five through foreign keys. One dimension row relates to many fact rows.

## ETL Steps

**Extract**
- Read `supermarket_sales - Sheet1.csv` (1,000 rows, 17 columns) with Pandas.

**Transform**
- Build each dimension from the unique values of its source columns.
- Generate surrogate keys (`branch_id`, `customer_id`, `product_line_id`, `payment_id`, `date_id`).
- Convert the date column to a proper date type and derive month, year, quarter, and day of week.
- Merge the dimension keys back into the data to build the fact table.
- Rename columns to match the database schema and remove duplicate invoice IDs.

**Load**
- Write every dimension and the fact table into MySQL with `DataFrame.to_sql` through SQLAlchemy.

## Tech Stack

- Python, Pandas
- SQLAlchemy and `mysql-connector-python`
- MySQL

## Repository Contents

| File | Purpose |
|---|---|
| `Supermarket_QUERY.sql` | SQL DDL: creates the database, the dimension tables, and the fact table with primary and foreign keys |
| `Super_market_notebook.ipynb` | Python ETL: reads the CSV, builds the dimensions and fact table, and loads them into MySQL |
| `star_diagram.png` | Star schema diagram |
| `supermarket_sales - Sheet1.csv` | Source dataset |

## How to Run

1. Install the dependencies:
   ```bash
   pip install pandas sqlalchemy mysql-connector-python
   ```
2. Run `Supermarket_QUERY.sql` in MySQL to create the `Super_market` database and its tables.
3. Open `Super_market_notebook.ipynb` and set your MySQL username, password, host, and the path to the CSV file in the first cells.
4. Run the notebook from top to bottom to load the dimensions and then the fact table.

Run the notebook once per fresh database, because the load appends rows to the existing tables.
