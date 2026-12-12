| [Previous: Use SQL String, Number, and Date Functions](./082-use-sql-string-number-and-date-functions.md) | [All chapters](./) | [Next: Control Database Access with Roles and Permissions](./084-control-database-access-with-roles-and-permissions.md) |
| --- | :---: | ---: |

# 083 - Use TRUNCATE, Temporary Tables, and Upserts

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 082 - Use SQL String, Number, and Date Functions  
**Core idea:** TRUNCATE clears table rows, temporary tables hold session-scoped work data, and an upsert inserts a new row or updates a conflicting one. These features vary by database.

## TRUNCATE clears a table

~~~sql
TRUNCATE TABLE import_stage;
~~~

TRUNCATE removes all rows while keeping the table definition. Compared with DELETE, it usually does not take a row filter. Transaction behavior, identity reset, triggers, permissions, and foreign-key restrictions differ across products. Treat it as destructive and verify the table first.

Use DELETE when you need a WHERE filter or row-level delete behavior:

~~~sql
DELETE FROM import_stage
WHERE imported_at < '2026-01-01';
~~~

## Temporary tables hold intermediate data

A temporary table is usually scoped to a session or transaction, depending on the database:

~~~sql
CREATE TEMPORARY TABLE recent_orders AS
SELECT order_id, customer_id, total
FROM orders
WHERE order_date >= '2026-01-01';
~~~

Syntax and lifetime vary. SQL Server commonly uses names beginning with `#` for local temporary tables. Temporary tables use server resources and should contain only the necessary rows and columns.

## Upsert handles a key conflict

An upsert inserts a row when its key is new and updates an existing row when the key conflicts. A unique or primary key defines the conflict.

PostgreSQL example:

~~~sql
INSERT INTO inventory (sku, quantity)
VALUES ('PEN-18', 12)
ON CONFLICT (sku)
DO UPDATE SET quantity = EXCLUDED.quantity;
~~~

MySQL example:

~~~sql
INSERT INTO inventory (sku, quantity)
VALUES ('PEN-18', 12) AS incoming
ON DUPLICATE KEY UPDATE quantity = incoming.quantity;
~~~

The syntax and conflict-target behavior differ. SQL Server solutions may use a carefully designed transaction with UPDATE followed by conditional INSERT, or MERGE where its semantics and version are understood. Do not copy one product's form to another.

## Make update decisions carefully

An upsert may overwrite current data. Decide whether conflict handling should replace a value, add to it, preserve it, or reject the row. Protect concurrent writes with unique constraints and appropriate transactions.

## Common mistakes

- Running TRUNCATE against a production table without confirming the target.
- Assuming TRUNCATE can be rolled back in every product.
- Expecting a temporary table to be visible to another connection.
- Upserting without a unique key to detect conflict.
- Overwriting valuable values with incoming data unintentionally.

## Solved review questions

1. **How does TRUNCATE differ from filtered DELETE?** TRUNCATE clears all rows and has product-specific behavior; DELETE can target rows with WHERE.
2. **What is a temporary table for?** Intermediate data scoped to a session or transaction.
3. **What key does an upsert rely on?** A primary key or unique constraint that identifies conflicts.
4. **Is upsert syntax portable?** No.
5. **Can TRUNCATE behavior be assumed transactional?** No, verify the target engine.

## Solved exercises

### Exercise 1 - Clear a disposable staging table

~~~sql
TRUNCATE TABLE daily_import_stage;
~~~

This clears all rows. Verify that the table is only a disposable staging table.

### Exercise 2 - Keep only recent source rows

~~~sql
DELETE FROM daily_import_stage
WHERE loaded_at < '2026-01-01';
~~~

DELETE is appropriate because only rows before the cutoff should be removed.

### Exercise 3 - Build a temporary summary

~~~sql
CREATE TEMPORARY TABLE category_totals AS
SELECT category_id, SUM(amount) AS total_amount
FROM sales
GROUP BY category_id;
~~~

This creates an intermediate summary in databases supporting this form.

### Exercise 4 - Upsert a category total in PostgreSQL

~~~sql
INSERT INTO category_totals (category_id, total_amount)
VALUES (4, 350.00)
ON CONFLICT (category_id)
DO UPDATE SET total_amount = EXCLUDED.total_amount;
~~~

A unique or primary key on category_id is required for the conflict target.

## Solved coding challenge - Keep a product stock level synchronized

PostgreSQL form:

~~~sql
INSERT INTO inventory (sku, quantity, updated_at)
VALUES (?, ?, CURRENT_TIMESTAMP)
ON CONFLICT (sku)
DO UPDATE SET
    quantity = EXCLUDED.quantity,
    updated_at = CURRENT_TIMESTAMP;
~~~

The SKU unique key determines whether the row is new or existing. Bind SKU and quantity as parameters. Adapt both the placeholder and upsert syntax to your database driver and server.

## Further practice

Write a safe refresh plan for a daily staging table. Decide whether to truncate and reload or incrementally delete and insert, then test transaction and identity behavior in your database.

| [Previous: Use SQL String, Number, and Date Functions](./082-use-sql-string-number-and-date-functions.md) | [All chapters](./) | [Next: Control Database Access with Roles and Permissions](./084-control-database-access-with-roles-and-permissions.md) |
| --- | :---: | ---: |

## References

- [TRUNCATE](https://www.postgresql.org/docs/current/sql-truncate.html)
