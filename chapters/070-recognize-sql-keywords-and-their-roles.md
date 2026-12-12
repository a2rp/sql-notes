| [Previous: Choose SQL Data Types with Care](./069-choose-sql-data-types-with-care.md) | [All chapters](./) | [Next: Read MySQL Syntax Examples](./071-read-mysql-syntax-examples.md) |
| --- | :---: | ---: |

# 070 - Recognize SQL Keywords and Their Roles

**Course section:** SQL types and reference  
**Prerequisites:** Chapter 069 - Choose SQL Data Types with Care  
**Core idea:** SQL keywords express query operations and schema rules, while identifiers name database objects.

## Query keywords

~~~sql
SELECT product_name, price
FROM products
WHERE is_active = 1
ORDER BY price;
~~~

SELECT chooses output expressions. FROM identifies a source. WHERE filters rows. ORDER BY sorts returned rows.

## Data-change keywords

~~~sql
INSERT INTO products (product_name, price)
VALUES ('Desk Lamp', 29.50);

UPDATE products
SET price = 31.00
WHERE product_name = 'Desk Lamp';

DELETE FROM products
WHERE is_active = 0;
~~~

INSERT adds rows, UPDATE changes matching rows, and DELETE removes matching rows. Always inspect the WHERE condition before UPDATE or DELETE.

## Schema keywords

~~~sql
CREATE TABLE categories (
    category_id INTEGER PRIMARY KEY,
    name VARCHAR(80) NOT NULL
);
~~~

CREATE defines an object. TABLE names the object type. PRIMARY KEY and NOT NULL express schema constraints.

## A useful query order

A typical query is written in this order:

~~~sql
SELECT ...
FROM ...
JOIN ... ON ...
WHERE ...
GROUP BY ...
HAVING ...
ORDER BY ...
LIMIT ...;
~~~

Some databases use TOP or FETCH instead of LIMIT. Written order is not the same as the database's logical processing order.

## Keywords and identifiers

Many systems allow keyword-like names when quoted, but using reserved words as table or column names creates avoidable confusion. Prefer descriptive identifiers such as `order_status` over `order`.

Keywords are often case-insensitive, but teams commonly capitalize them for readability. Identifier case behavior varies.

## Common mistakes

- Using a keyword as an unquoted identifier.
- Assuming LIMIT syntax works in every database.
- Confusing SQL written order with execution stages.
- Updating or deleting rows without a carefully checked filter.

## Solved review questions

1. **What does SELECT do?** Chooses the expressions returned in a result.
2. **What does WHERE filter?** Source rows that meet a condition.
3. **Is LIMIT universal?** No.
4. **Why avoid reserved-word identifiers?** They can require quoting and make SQL harder to read.

## Solved exercises

### Exercise 1 - Identify the clause roles

In `SELECT name FROM learners WHERE active = 1 ORDER BY name`, SELECT chooses name, FROM uses learners, WHERE filters active rows, and ORDER BY sorts them.

### Exercise 2 - Write a safe deletion pattern

~~~sql
DELETE FROM sessions
WHERE expires_at < '2026-01-01';
~~~

Inspect the matching rows with SELECT before running the DELETE.

### Exercise 3 - Replace an ambiguous name

Use `purchase_orders` instead of a table named `order` to avoid a common keyword collision.

### Exercise 4 - Recognize dialect syntax

TOP, LIMIT, and FETCH can all limit returned rows, but their placement and support differ by database.

## Solved coding challenge - Read an aggregate query

~~~sql
SELECT category_id, COUNT(*) AS item_count
FROM products
WHERE is_active = 1
GROUP BY category_id
HAVING COUNT(*) >= 3
ORDER BY item_count DESC;
~~~

WHERE filters rows, GROUP BY forms category groups, HAVING keeps groups with at least three products, and ORDER BY sorts the result.

## Further practice

Take a query you already know and label each keyword's purpose. Note any product-specific clause it uses.

| [Previous: Choose SQL Data Types with Care](./069-choose-sql-data-types-with-care.md) | [All chapters](./) | [Next: Read MySQL Syntax Examples](./071-read-mysql-syntax-examples.md) |
| --- | :---: | ---: |

## References

- [SQL lexical structure](https://www.postgresql.org/docs/current/sql-syntax-lexical.html)
