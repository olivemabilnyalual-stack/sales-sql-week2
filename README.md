# Week 2 SQL Assignment (`sales` Database)

SQL queries for practicing data retrieval, filtering, sorting, and limiting results on the `sales` database.

## Project Structure

- `sql/01_retrieve_payments.sql` — Retrieves `checkNumber`, `paymentDate`, and `amount` from `payments`.
- `sql/02_orders_in_process.sql` — Lists `orderDate`, `requiredDate`, and `status` for orders `'In Process'`, ordered by most recent `orderDate`.
- `sql/03_sales_representatives.sql` — Lists `firstName`, `lastName`, and `email` for employees with job title `'Sales Rep'`, ordered by highest `employeeNumber`.
- `sql/04_offices_info.sql` — Retrieves all columns and rows from `offices`.
- `sql/05_five_cheapest_products.sql` — Retrieves `productName` and `quantityInStock` for the 5 lowest `buyPrice` products.

## How to Run

1. Open your SQL client or CLI connected to your database server.
2. Ensure the `sales` database is created and loaded.
3. Run any script in `sql/` (each starts with `USE sales;`).