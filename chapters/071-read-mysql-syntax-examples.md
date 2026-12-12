| [Previous: Recognize SQL Keywords and Their Roles](./070-recognize-sql-keywords-and-their-roles.md) | [All chapters](./) | [Next: Read SQL Server Syntax Examples](./072-read-sql-server-syntax-examples.md) |
| --- | :---: | ---: |

# 071 - Read MySQL Syntax Examples

**Course section:** SQL types and reference  
**Prerequisites:** Chapter 070 - Recognize SQL Keywords and Their Roles  
**Core idea:** MySQL supports standard SQL concepts plus its own syntax, types, functions, and command-line tools.

## Create a MySQL database and table

~~~sql
CREATE DATABASE learning_store;
USE learning_store;

CREATE TABLE products (
    product_id INT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(150) NOT NULL,
    price DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
~~~

AUTO_INCREMENT is MySQL-style syntax. Other products use different identity declarations.

## Insert and select

~~~sql
INSERT INTO products (product_name, price)
VALUES ('Notebook', 6.50);

SELECT product_id, product_name, price
FROM products
WHERE price >= 5
ORDER BY price DESC
LIMIT 10;
~~~

LIMIT is commonly used in MySQL to cap result rows.

## MySQL-specific reminders

- Use backticks to quote identifiers when needed, though avoiding reserved names is clearer.
- The command-line client uses DELIMITER to define stored routines with internal semicolons. DELIMITER is a client command.
- `IFNULL` and `AUTO_INCREMENT` are examples of product-specific syntax.
- SQL mode and server version can affect accepted syntax and behavior.

## Check version and documentation

A query's validity can depend on the MySQL or MariaDB version, enabled SQL modes, storage engine, and client. Test examples in a disposable database and consult the exact server documentation.

## Common mistakes

- Assuming MySQL syntax runs unchanged on SQL Server or PostgreSQL.
- Confusing MySQL with MariaDB without checking version behavior.
- Using DELIMITER inside an application SQL string.
- Relying on permissive SQL modes that differ in production.

## Solved review questions

1. **What does AUTO_INCREMENT do in MySQL?** Generates integer values for a column when omitted.
2. **What does LIMIT do?** Restricts how many rows a SELECT returns.
3. **Is DELIMITER a SQL statement?** No, it is a command used by a client.
4. **Why test on the target version?** Server version and SQL mode can affect syntax and behavior.

## Solved exercises

### Exercise 1 - Add a MySQL generated key

~~~sql
CREATE TABLE tags (
    tag_id INT AUTO_INCREMENT PRIMARY KEY,
    tag_name VARCHAR(80) NOT NULL UNIQUE
);
~~~

The key is generated and tag names are constrained to be unique.

### Exercise 2 - Show the newest five rows

~~~sql
SELECT product_id, product_name
FROM products
ORDER BY created_at DESC
LIMIT 5;
~~~

Ordering happens before the limit selects the first five rows.

### Exercise 3 - Replace a null display value

~~~sql
SELECT IFNULL(description, 'No description') AS description
FROM products;
~~~

IFNULL is MySQL-compatible syntax; COALESCE is more portable.

### Exercise 4 - Bind an input safely

Use a parameterized query through the MySQL driver, such as `WHERE product_id = ?`, and pass the ID through its parameter array.

## Solved coding challenge - Build a small MySQL catalog query

~~~sql
SELECT product_id, product_name, price
FROM products
WHERE price BETWEEN 5 AND 25
ORDER BY price, product_name
LIMIT 20;
~~~

This returns up to twenty products within the inclusive price range.

## Further practice

Run these examples against the MySQL version you use. Record which type names, SQL mode settings, and client commands are specific to that environment.

| [Previous: Recognize SQL Keywords and Their Roles](./070-recognize-sql-keywords-and-their-roles.md) | [All chapters](./) | [Next: Read SQL Server Syntax Examples](./072-read-sql-server-syntax-examples.md) |
| --- | :---: | ---: |

## References

- [MySQL Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/)
