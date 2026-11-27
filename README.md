# SQL-Playground-simple

Upload CSV, Excel or JSON files, query them with SQL, and see the results – no database setup needed.

## What it does
1. **Upload** several `.csv`, `.xlsx`, `.xls`, `.json` files at once. Each file becomes a table in a local SQLite database (`data/sql_playground.db`, kept between runs).
2. **Clean** automatically: `Customer Name` → `customer_name`, trimmed text, blanks → NULL, numbers detected, IDs like `00123` kept as text.
3. **Query** with a SQL editor (SELECT, JOIN, GROUP BY, subqueries, …). Read-only and one statement at a time, so your data is safe.
4. **See results** in a table with row count and execution time. Errors are explained in plain language.

If a table name already exists you must tick **Replace it** or choose another name – nothing is overwritten silently.
Excel files with several sheets show a sheet selector (each sheet gets its own table, e.g. `sales_data_q2`).

## Install and run (Windows PowerShell)
Needs Python 3.11 or newer.
```powershell
cd SQL_Playground_Simple
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
streamlit run app.py
```
(If PowerShell blocks activation: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.)
Run the tests with `python -m pytest`.

## How to use
1. Click **Load sample data** in the sidebar (creates `customers`, `products`, `orders`) – or upload your own files, check the table names and click **Import**.
2. Type a query and click **▶ Run Query**. The sidebar lists every table with its columns.

## Sample queries
```sql
-- 1. Total spent per customer (JOIN + GROUP BY)
SELECT c.customer_name, SUM(o.total_amount) AS total_spent
FROM customers c JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_name ORDER BY total_spent DESC;

-- 2. Customers who never ordered (LEFT JOIN)
SELECT c.customer_name, c.city
FROM customers c LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;

-- 3. Revenue by category
SELECT p.category, SUM(o.total_amount) AS revenue
FROM orders o JOIN products p ON p.product_id = o.product_id
GROUP BY p.category ORDER BY revenue DESC;

-- 4. Products priced above average (subquery)
SELECT product_name, unit_price FROM products
WHERE unit_price > (SELECT AVG(unit_price) FROM products);

-- 5. Customers with more than 3 orders (HAVING)
SELECT customer_id, COUNT(*) AS orders_placed FROM orders
GROUP BY customer_id HAVING COUNT(*) > 3;
```

## Files
| File | Job | Input → Output |
|---|---|---|
| `app.py` | Streamlit screen: upload, table list, editor, results | user actions → page |
| `loader.py` | Read + clean CSV/Excel/JSON, make table names | file → `LoadedFile` (clean DataFrame) |
| `db.py` | SQLite via SQLAlchemy: save tables, list tables/columns/row counts | DataFrame → table |
| `query.py` | Validate and run one read-only query | SQL text → `QueryResult` |
| `config.py` | Paths and limits (max 5,000 result rows) | – |
| `data/` | Sample CSVs | – |
| `tests/` | 41 pytest tests (temporary databases only) | – |

**Flow:** file → `loader.load_file` → `db.save_dataframe` (`df.to_sql`) → `query.run_query` → DataFrame → `st.dataframe`.

## Limits
Results show at most 5,000 rows. Dates are stored as text (`YYYY-MM-DD`). To start fresh, delete `data/sql_playground.db`.
