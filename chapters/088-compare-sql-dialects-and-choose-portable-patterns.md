| [Previous: Manage Schema Changes, Migrations, and Backups](./087-manage-schema-changes-migrations-and-backups.md) | [All chapters](./) | [Next: Build a SQL Capstone and Complete the Final Review](./089-build-a-sql-capstone-and-complete-the-final-review.md) |
| --- | :---: | ---: |

# 088 - Compare SQL Dialects and Choose Portable Patterns

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 087 - Manage Schema Changes, Migrations, and Backups  
**Core idea:** SQL has shared foundations, but products differ in data types, functions, generated IDs, pagination, routines, and administration. Know your target database and isolate syntax that is specific to it.

## SQL dialects

A SQL dialect is a database product's syntax and behavior built around the SQL language. PostgreSQL, MySQL, SQL Server, and Microsoft Access all support familiar statements such as SELECT, INSERT, UPDATE, and DELETE, but details vary.

Do not assume a query written for one product will work unchanged in another. Check the target version and driver, especially for schema changes, date handling, generated keys, permissions, stored routines, and transactions.

## Common areas of difference

| Task | PostgreSQL | MySQL | SQL Server | Microsoft Access |
| --- | --- | --- | --- | --- |
| Limit rows | `LIMIT 5` or `FETCH FIRST 5 ROWS ONLY` | `LIMIT 5` | `TOP (5)` or `OFFSET ... FETCH` | Often `TOP 5` |
| Generated numeric key | `GENERATED ... AS IDENTITY` | `AUTO_INCREMENT` | `IDENTITY` | `AUTOINCREMENT` |
| Concatenate text | `||` or `CONCAT` | `CONCAT` or `||` in supported modes | `CONCAT` or `+` with null behavior to consider | `&` or `+`, depending on expression and settings |
| Replace a null value | `COALESCE` | `COALESCE` or `IFNULL` | `COALESCE` or `ISNULL` | `Nz` in Access expressions, `IIf` and `IsNull` in some contexts |
| Upsert pattern | `INSERT ... ON CONFLICT` | `INSERT ... ON DUPLICATE KEY UPDATE` | Often `UPDATE` then `INSERT` in a transaction; `MERGE` has specific caveats | Commonly update/insert logic through queries or application code |

This is a learning comparison, not a promise of support for every version or mode. Exact behavior may differ even when spelling looks similar.

## Keep reusable SQL portable

Common constructs such as basic SELECT, WHERE, joins, GROUP BY, and standard aggregate functions are often portable. Prefer clear, standard patterns when they meet the need. Avoid relying on implicit conversions or product-specific behavior without labeling it.

For example, use explicit columns and aliases:

~~~sql
SELECT customer_id, COUNT(*) AS order_count
FROM orders
GROUP BY customer_id;
~~~

Use parameterized queries through your database driver rather than assembling SQL strings. Placeholder syntax is driver-specific, but binding values remains the safe pattern.

## Separate dialect-specific code

If an application supports multiple database products, keep variation in a narrow, documented layer. Common approaches include:

- separate query versions selected by the database adapter
- migration files specific to each product
- tested repository methods that hide dialect differences from the rest of the application
- integration tests against each supported database

Do not build a complicated abstraction for a database product you do not actually support.

## Check a feature before relying on it

For a new feature, verify its availability in the chosen server and version, its transaction behavior, null behavior, locking, and indexing support. Test with the same driver and configuration used by the application.

## Solved review questions

1. **What is a SQL dialect?** A database product's syntax and behavior for using SQL.
2. **Is `LIMIT` supported with identical syntax by all databases?** No. Some use `TOP`, `FETCH FIRST`, or other forms.
3. **Why can a query that works locally fail in production?** The server product, version, driver, mode, or schema may differ.
4. **What is a portable way to supply values from an application?** Use the driver's parameterized query mechanism, while using its correct placeholder syntax.

## Solved exercises

1. **A query uses `LIMIT 10`, but the production server is SQL Server. What should you do?** Rewrite the row limit using supported SQL Server syntax and test deterministic ordering.
2. **A project supports PostgreSQL and MySQL. Where should upsert differences go?** In a narrow database-specific repository or adapter method with tests for both systems.
3. **A date column is compared to a text value. What is a better practice?** Use a correctly typed parameter or explicit date value supported by the database, avoiding ambiguous implicit conversion.

## Solved coding challenge

Write a query to fetch the five newest orders for customer 42 in both PostgreSQL and SQL Server, with stable tie-breaking.

PostgreSQL:

~~~sql
SELECT order_id, order_date, total_amount
FROM orders
WHERE customer_id = 42
ORDER BY order_date DESC, order_id DESC
LIMIT 5;
~~~

SQL Server:

~~~sql
SELECT TOP (5) order_id, order_date, total_amount
FROM orders
WHERE customer_id = 42
ORDER BY order_date DESC, order_id DESC;
~~~

Both queries sort by date and then unique order ID so ties have a deterministic order. In application code, bind customer ID as a parameter using the driver's placeholder style.

| [Previous: Manage Schema Changes, Migrations, and Backups](./087-manage-schema-changes-migrations-and-backups.md) | [All chapters](./) | [Next: Build a SQL Capstone and Complete the Final Review](./089-build-a-sql-capstone-and-complete-the-final-review.md) |
| --- | :---: | ---: |

## References

- [PostgreSQL SQL reference](https://www.postgresql.org/docs/current/sql.html)
