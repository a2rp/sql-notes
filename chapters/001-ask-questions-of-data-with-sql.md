| [All chapters](./) | [Next: Understand How SQL Works](002-understand-how-sql-works.md) |
| --- | ---: |

# 001 - Ask Questions of Data with SQL

**Course section:** SQL foundations  
**Prerequisites:** No database experience is needed. Basic familiarity with tables is helpful.  
**Core idea:** SQL is a language for describing how to read and manage structured data in a database.

## What SQL does

SQL stands for Structured Query Language. You write statements that describe a task, such as finding certain rows, adding a record, or creating a table. A database management system interprets the statement and works with the stored data.

An application might use SQL to answer questions such as:

- Which books cost less than 500?
- How many orders were placed this month?
- Which customers have not placed an order?
- What should change when an order is marked as shipped?

SQL describes the data operation. The database system stores and manages the data.

## Think in tables, rows, and columns

A relational database organizes related data into tables. A table has columns that describe the kinds of information it stores, and rows that hold individual records.

Imagine a small shop with a `products` table:

| product_id | product_name | category | price |
| ---: | --- | --- | ---: |
| 101 | Field Journal | Stationery | 240.00 |
| 102 | Trail Bottle | Outdoor | 680.00 |
| 103 | Desk Lamp | Home | 1250.00 |

In this example:

- `products` is the table name.
- `product_id`, `product_name`, `category`, and `price` are columns.
- Each horizontal record is a row.
- `101`, `Field Journal`, `Stationery`, and `240.00` are values in one row.

A table describes one kind of thing. A shop could keep products in one table and orders in another. A product identifier can then connect an order item to the product it refers to.

## Write a query to ask for data

This query asks for every column and every row in the products table:

~~~sql
SELECT *
FROM products;
~~~

The `*` means all columns. For normal application code, it is often clearer to name the columns the result needs:

~~~sql
SELECT product_name, price
FROM products;
~~~

This result contains only the requested columns:

| product_name | price |
| --- | ---: |
| Field Journal | 240.00 |
| Trail Bottle | 680.00 |
| Desk Lamp | 1250.00 |

The database evaluates the statement against its tables and returns a result. The query does not change the stored products.

## SQL has different kinds of statements

SQL statements can read data, change data, or change database structure. These examples use the `products` table shown above.

### Read data

`SELECT` asks the database for data:

~~~sql
SELECT product_name
FROM products;
~~~

### Add a row

`INSERT` adds a new record. Name the columns so the values are clear:

~~~sql
INSERT INTO products (product_id, product_name, category, price)
VALUES (104, 'Canvas Tote', 'Accessories', 320.00);
~~~

Text values use single quotes in SQL. A numeric value such as `320.00` is not quoted here.

### Change existing rows

`UPDATE` changes rows that match a condition:

~~~sql
UPDATE products
SET price = 300.00
WHERE product_id = 104;
~~~

The `WHERE` condition limits which row is changed. Without a `WHERE` condition, an update can change every row in the table. Practice update and delete statements on sample data before using them on important data.

### Remove rows

`DELETE` removes rows that match a condition:

~~~sql
DELETE FROM products
WHERE product_id = 104;
~~~

Without `WHERE`, the statement can remove every row from the table. The table itself remains.

### Define table structure

`CREATE TABLE` defines a table and its columns:

~~~sql
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    category VARCHAR(50),
    price DECIMAL(10, 2)
);
~~~

This example uses familiar data type names, but exact type behavior and syntax vary between database systems. Later lessons will study table definitions and data types in more detail.

## Keep SQL readable

SQL keywords are often written in uppercase so they stand out. Many database systems accept keywords in lowercase too. This statement is equivalent to the earlier query:

~~~sql
select product_name, price
from products;
~~~

Use indentation to make longer statements easier to scan. A semicolon marks the end of a statement in many tools and scripts. Some interactive consoles accept a statement without it, but including it is a clear habit.

~~~sql
SELECT product_name, price
FROM products
WHERE category = 'Outdoor';
~~~

The semicolon ends the statement. The text `'Outdoor'` is a string value, so it is surrounded by single quotes.

## SQL and database systems

SQL is used with database systems such as SQLite, MySQL, PostgreSQL, SQL Server, and Oracle Database. They share many core ideas, but each system can have its own data types, functions, and syntax details. A query that works in one system may need a small change in another.

For example, limiting the number of returned rows has different syntax across systems. Do not assume that a feature-specific statement works everywhere. These notes will identify database-specific syntax when it matters.

## A tiny data model

Suppose a reading club stores books and members. A simple first design could use two tables:

~~~text
books
- book_id
- title
- author

members
- member_id
- member_name
- email
~~~

An order, loan, or membership activity could be stored in another table and use identifiers to refer to a book and a member. This keeps each fact in a suitable place and gives SQL a way to combine related information later.

## Solved review

1. **What does SQL help you do?** Describe operations for reading and managing structured data in a database.
2. **What is a row?** One record in a table.
3. **What is a column?** A named field that describes one kind of value in each row.
4. **Does `SELECT` change stored data?** No. It reads data and returns a result.
5. **What can happen if `UPDATE` has no `WHERE` condition?** Every row in the table can be updated.
6. **Do all database systems support identical SQL syntax?** No. They share many core ideas, but some types and features differ.

## Solved exercises

### Exercise 1: Pick the right table parts

Given this row:

~~~text
201 | Mountain Guide | Books | 450.00
~~~

Assume its columns are `product_id`, `product_name`, `category`, and `price`.

- Table: `products`
- Row: the complete record beginning with `201`
- `product_name` value: `Mountain Guide`
- `price` value: `450.00`

### Exercise 2: Read only two columns

Write a query that returns each product name and price.

~~~sql
SELECT product_name, price
FROM products;
~~~

The query returns those two columns for every row because it does not include a filter.

### Exercise 3: Add a new product

Add product 105, named `Travel Mug`, in category `Outdoor`, priced at 540.00.

~~~sql
INSERT INTO products (product_id, product_name, category, price)
VALUES (105, 'Travel Mug', 'Outdoor', 540.00);
~~~

The values match the columns in the same order.

### Exercise 4: Change one product price

Set product 105's price to 500.00.

~~~sql
UPDATE products
SET price = 500.00
WHERE product_id = 105;
~~~

The identifier condition targets product 105. Without that condition, all product prices could be changed.

## Solved coding challenge

Create a `workshops` table for a learning center. It needs an integer identifier, a required title, and a seat limit. Then add one workshop.

~~~sql
CREATE TABLE workshops (
    workshop_id INTEGER PRIMARY KEY,
    title VARCHAR(120) NOT NULL,
    seat_limit INTEGER NOT NULL
);

INSERT INTO workshops (workshop_id, title, seat_limit)
VALUES (1, 'SQL Starter Lab', 18);

SELECT workshop_id, title, seat_limit
FROM workshops;
~~~

The table stores each workshop as a row. The final query returns the three requested columns. Exact support for `INTEGER PRIMARY KEY` and other type behavior depends on the database system; the next lessons will identify such differences when we use them.

| [All chapters](./) | [Next: Understand How SQL Works](002-understand-how-sql-works.md) |
| --- | ---: |

## References

- [PostgreSQL SQL documentation](https://www.postgresql.org/docs/current/sql.html)
