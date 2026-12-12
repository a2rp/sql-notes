| [Previous: Read Microsoft Access SQL Examples](./073-read-microsoft-access-sql-examples.md) | [All chapters](./) | [Next: Practice SQL with Complete Examples](./075-practice-sql-with-complete-examples.md) |
| --- | :---: | ---: |

# 074 - Use the SQL Learning Quick Reference

**Course section:** SQL types and reference  
**Prerequisites:** Chapter 073 - Read Microsoft Access SQL Examples  
**Core idea:** A quick reference helps recall common SQL patterns, but exact syntax should be checked against the database product in use.

## Read rows

~~~sql
SELECT column_a, column_b
FROM table_name
WHERE condition
ORDER BY column_a;
~~~

Use explicit columns for clear output. Add a row limit with the syntax supported by the database.

## Add and change rows

~~~sql
INSERT INTO table_name (column_a, column_b)
VALUES ('text value', 25);

UPDATE table_name
SET column_b = 30
WHERE id = 7;
~~~

Always verify the UPDATE filter. Without WHERE, every row can change.

## Remove rows

~~~sql
DELETE FROM table_name
WHERE id = 7;
~~~

Without a WHERE condition, DELETE removes all rows from the table. It does not remove the table definition.

## Summarize data

~~~sql
SELECT category_id, COUNT(*) AS item_count
FROM products
WHERE is_active = 1
GROUP BY category_id
HAVING COUNT(*) >= 2
ORDER BY item_count DESC;
~~~

WHERE filters rows, GROUP BY forms groups, HAVING filters groups, and ORDER BY sorts the result.

## Join related tables

~~~sql
SELECT o.order_id, c.customer_name
FROM orders AS o
JOIN customers AS c
  ON c.customer_id = o.customer_id;
~~~

Use a join when related columns should appear together. Use EXISTS when you only need to test whether a related row exists.

## Define structure

~~~sql
CREATE TABLE tasks (
    task_id INTEGER PRIMARY KEY,
    title VARCHAR(160) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'new'
);
~~~

Types, generated-key declarations, and constraint details vary by database.

## Remember safe querying

- Bind runtime values with parameters.
- Do not concatenate untrusted input into SQL.
- Allowlist dynamic identifiers such as sort columns.
- Give database accounts only the permissions they need.
- Back up important data and verify restoration.

## Common mistakes

- Treating a quick reference as a substitute for understanding.
- Copying dialect-specific syntax into another engine.
- Running UPDATE or DELETE without checking its filter.
- Assuming SELECT has a stable order without ORDER BY.
- Placing untrusted text directly in SQL.

## Solved review questions

1. **What ensures result order?** ORDER BY.
2. **What removes selected rows but retains the table?** DELETE.
3. **What filters aggregate groups?** HAVING.
4. **How should runtime values enter a query?** Through the driver's parameter-binding API.
5. **What must be checked before copying a syntax example?** The database product, version, and driver.

## Solved exercises

### Exercise 1 - Find a product by ID

~~~sql
SELECT product_id, product_name
FROM products
WHERE product_id = ?;
~~~

Bind the ID through the driver. Placeholder syntax varies.

### Exercise 2 - Count orders per customer

~~~sql
SELECT customer_id, COUNT(*) AS order_count
FROM orders
GROUP BY customer_id
ORDER BY order_count DESC;
~~~

Each customer group gets a count.

### Exercise 3 - Add a row

~~~sql
INSERT INTO categories (category_name)
VALUES ('Stationery');
~~~

The category name is supplied to an existing table.

### Exercise 4 - Delete one expired session

~~~sql
DELETE FROM sessions
WHERE session_id = 25
  AND expires_at < '2026-01-01';
~~~

The WHERE clause narrows the deletion. Confirm the target row with SELECT first.

## Solved coding challenge - Write a safe inventory report

~~~sql
SELECT p.product_id, p.product_name, p.quantity,
       c.category_name
FROM products AS p
JOIN categories AS c
  ON c.category_id = p.category_id
WHERE p.quantity < ?
ORDER BY p.quantity, p.product_name;
~~~

The query joins category labels, filters using a bound threshold, and sorts the lowest stock first.

## Further practice

Keep this chapter as a pattern reminder. For an actual project, verify every dialect-sensitive feature against its database and driver documentation.

| [Previous: Read Microsoft Access SQL Examples](./073-read-microsoft-access-sql-examples.md) | [All chapters](./) | [Next: Practice SQL with Complete Examples](./075-practice-sql-with-complete-examples.md) |
| --- | :---: | ---: |

## References

- [PostgreSQL SQL reference](https://www.postgresql.org/docs/current/sql.html)
