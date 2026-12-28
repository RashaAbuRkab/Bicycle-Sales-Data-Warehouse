# Bicycle Sales Data Warehouse

**Data engineering project · PostgreSQL · SQL · Python**

A case-study implementation of a dimensional data warehouse for a bicycle retail scenario. The goal is to organize product, customer, store, staff and inventory/order records for analytical queries.

## Data model

The conceptual snowflake schema uses a sales fact table connected to product, customer, store and staff dimensions; product categories and brands are separated into related dimensions.

## Repository map

| File | Purpose |
|---|---|
| [Business case (PDF)](./Business%20Case_%20Bicycle%20Sales%20Data%20Warehouse.pdf) | Original scenario and data model design |
| [create_raw_tables.sql](./create_raw_tables.sql) | Initial raw schema DDL |
| [ingestion.py](./ingestion.py) | Load local CSV records into PostgreSQL |
| [create_dw_tabels.sql](./create_dw_tabels.sql) | Original dimensional schema and transformation experiments |
| [Business_Questions.sql](./Business_Questions.sql) | Example analytical queries |
| [raw_data/](./raw_data/) | Source CSV folder |

## Configuration

The ingestion script now reads PostgreSQL connection settings from environment variables (`PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`) and resolves CSV files relative to the repository. Do not commit passwords or credentials.

Install Python dependencies with `pip install pandas psycopg2-binary`. Create a separate local PostgreSQL database for testing and review the schema scripts before running any statements.

## Analytical questions

The original exercise investigates sales by category, bestselling products and store performance. An accurate calculation of real sales revenue requires transaction-level order line quantities, unit prices and discounts. The supplied source files do not contain an explicit order-line table; inventory quantities must not be treated as sales quantities. Use the existing SQL as a learning/design exercise, not as verified revenue reporting.

## Reproducibility notes

The original DDL and transformation SQL are preserved. They require reconciliation of foreign-key creation order, fact-table columns and the date dimension before a clean end-to-end execution. The Python configuration change has passed syntax validation, but PostgreSQL execution was not tested in this update. No results are claimed as production-validated.

---
Part of [Rasha Abu Rkab's portfolio](https://rasha-abu-rkab-portfolio.boundlesspage16.chatgpt.site).
