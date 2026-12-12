| [Previous: Compare with ALL Values](./040-compare-with-all-values.md) | [All chapters](./) | [Next: Insert Query Results into an Existing Table](./042-insert-query-results-into-table.md) |
| --- | :---: | ---: |

# 041 - Create a Table from Query Results

**Course section:** Creating and shaping data  
**Prerequisites:** Chapter 040 - Compare with ALL Values  
**Core idea:** A SELECT INTO statement can create a new table and fill it with the rows returned by a query.

## Create a new table from a query

In SQL Server, SELECT INTO creates a table that does not already exist:

~~~sql
SELECT customer_id, customer_name, city
INTO city_customers
FROM customers
WHERE city = 'Bengaluru';
~~~

The database creates `city_customers` from the selected columns and inserts the matching rows. This is useful for snapshots, staging data, and one-time extracts.

## Select expressions and aliases become columns

~~~sql
SELECT order_id,
       order_total * 1.10 AS total_with_tax
INTO order_totals_snapshot
FROM orders;
~~~

The output expression needs a column name. The alias becomes the new column name.

## Create an empty table from a query shape

A condition that is always false can copy the selected column shape without copying rows:

~~~sql
SELECT customer_id, customer_name, city
INTO empty_customer_stage
FROM customers
WHERE 1 = 0;
~~~

The exact schema details copied by SELECT INTO depend on the database. Do not assume indexes, keys, defaults, or all constraints are copied.

## Database syntax differs

- SQL Server uses SELECT ... INTO new_table FROM ...
- PostgreSQL and several other systems commonly use CREATE TABLE new_table AS SELECT ...
- MySQL commonly uses CREATE TABLE new_table AS SELECT ...

Check the syntax and schema behavior for the database you are using.

## SELECT INTO does not append to an existing table

SELECT INTO is for creating a new table. To add query rows to a table that already exists, use INSERT INTO ... SELECT.

## Common mistakes

- Running SELECT INTO when the destination table already exists.
- Expecting indexes, keys, or constraints to be copied automatically.
- Forgetting aliases for calculated columns.
- Using syntax from one database product in another.

## Solved review questions

1. **What does SQL Server SELECT INTO do?** Creates a new table from selected columns and inserts the query results.
2. **Does it append to an existing table?** No. Use INSERT INTO ... SELECT for that.
3. **Are indexes guaranteed to copy?** No. Create and verify required constraints and indexes separately.
4. **What is a common PostgreSQL alternative?** CREATE TABLE ... AS SELECT.

## Solved exercises

### Exercise 1 - Snapshot active members

~~~sql
SELECT member_id, member_name, joined_at
INTO active_member_snapshot
FROM members
WHERE status = 'active';
~~~

This creates and fills a new table with active members in SQL Server.

### Exercise 2 - Save a summary extract

~~~sql
SELECT department_id, COUNT(*) AS staff_count
INTO department_staff_snapshot
FROM employees
GROUP BY department_id;
~~~

The new table stores one row per department.

### Exercise 3 - Create an empty staging table

~~~sql
SELECT product_id, product_name, price
INTO product_import_stage
FROM products
WHERE 1 = 0;
~~~

The query returns no rows but creates the selected table shape.

### Exercise 4 - Choose a portable-style alternative

~~~sql
CREATE TABLE recent_orders AS
SELECT order_id, customer_id, order_date
FROM orders
WHERE order_date >= '2026-01-01';
~~~

This is a common CREATE TABLE AS form. Confirm availability and exact behavior in your database.

## Solved coding challenge - Archive completed tasks

~~~sql
SELECT task_id, owner_id, completed_at
INTO completed_task_archive
FROM tasks
WHERE status = 'completed'
  AND completed_at < '2025-01-01';
~~~

This SQL Server statement creates a new archive table containing completed tasks older than the cutoff.

## Further practice

Design a snapshot query for products below a chosen stock threshold. Decide whether the snapshot should preserve only selected columns or a full row.

| [Previous: Compare with ALL Values](./040-compare-with-all-values.md) | [All chapters](./) | [Next: Insert Query Results into an Existing Table](./042-insert-query-results-into-table.md) |
| --- | :---: | ---: |

## References

- [CREATE TABLE AS](https://www.postgresql.org/docs/current/sql-createtableas.html)
