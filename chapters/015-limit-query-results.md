| [Previous: Remove Rows with DELETE](014-remove-rows-with-delete.md) | [All chapters](./) | [Next: Summarize Data with Aggregate Functions](016-summarize-data-with-aggregate-functions.md) |
| --- | :---: | ---: |

# 015 - Limit Query Results

**Course section:** Reading data  
**Prerequisites:** Chapter 014 - Remove Rows with DELETE  
**Core idea:** A row limit returns only part of a query result, and the syntax depends on the database system.

## Use TOP in SQL Server

SQL Server places `TOP` after `SELECT`:

~~~sql
SELECT TOP 5 title, author
FROM books;
~~~

This asks for five rows. Without `ORDER BY`, the database is not required to return the most recent, smallest, or otherwise meaningful five rows.

To choose the five titles that come first alphabetically:

~~~sql
SELECT TOP 5 title, author
FROM books
ORDER BY title ASC;
~~~

## Use the syntax for your database

Different systems use different row limiting syntax. For example, SQLite, MySQL, and PostgreSQL commonly use `LIMIT`:

~~~sql
SELECT title, author
FROM books
ORDER BY title ASC
LIMIT 5;
~~~

Standard SQL also defines `FETCH FIRST` syntax, supported by several systems:

~~~sql
SELECT title, author
FROM books
ORDER BY title ASC
FETCH FIRST 5 ROWS ONLY;
~~~

Check the database documentation before copying a limit clause between products.

## TOP with a percentage

SQL Server can request a percentage of the rows:

~~~sql
SELECT TOP 10 PERCENT title
FROM books
ORDER BY title;
~~~

The returned count depends on the number of qualifying rows and the product's rounding rules.

## Combine filtering, ordering, and a limit

~~~sql
SELECT TOP 3 title, available_copies
FROM books
WHERE available_copies > 0
ORDER BY available_copies DESC;
~~~

This filters first, orders qualifying books by stock, then returns the first three according to the requested ordering.

## Solved review

1. **Where does SQL Server place `TOP`?** Immediately after `SELECT`.
2. **Does a row limit alone identify the most useful rows?** No. Add `ORDER BY` to define which rows come first.
3. **Is `TOP` universal SQL syntax?** No. Other systems commonly use `LIMIT` or `FETCH FIRST`.
4. **What should you check before using a limit query?** Which database system runs it and whether an ordering is required.

## Solved exercises

### Exercise 1: Return two book titles in SQL Server

~~~sql
SELECT TOP 2 title
FROM books;
~~~

### Exercise 2: Return the first three titles alphabetically

~~~sql
SELECT TOP 3 title
FROM books
ORDER BY title ASC;
~~~

### Exercise 3: Return the most stocked book

~~~sql
SELECT TOP 1 title, available_copies
FROM books
ORDER BY available_copies DESC;
~~~

### Exercise 4: Express a limit for SQLite

~~~sql
SELECT title
FROM books
ORDER BY title
LIMIT 4;
~~~

## Solved coding challenge

Write a SQL Server query for the three most recent loans. Use `loan_date` to define recency and `loan_id` to break date ties:

~~~sql
SELECT TOP 3 loan_id, member_id, loan_date
FROM loans
ORDER BY loan_date DESC, loan_id DESC;
~~~

The ordering makes the selected three meaningful. On a database that uses `LIMIT`, replace `TOP 3` with `LIMIT 3` at the end.

| [Previous: Remove Rows with DELETE](014-remove-rows-with-delete.md) | [All chapters](./) | [Next: Summarize Data with Aggregate Functions](016-summarize-data-with-aggregate-functions.md) |
| --- | :---: | ---: |

## References

- [LIMIT and OFFSET](https://www.postgresql.org/docs/current/queries-limit.html)
