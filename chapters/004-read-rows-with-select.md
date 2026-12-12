| [Previous: Write Clear SQL Statements](003-write-clear-sql-statements.md) | [All chapters](./) | [Next: Remove Repeated Values from Results](005-remove-repeated-values-from-results.md) |
| --- | :---: | ---: |

# 004 - Read Rows with SELECT

**Course section:** Reading data  
**Prerequisites:** Chapter 003 - Write Clear SQL Statements  
**Core idea:** `SELECT` chooses the columns to return, while `FROM` names the table to read.

## Return selected columns

Use a comma-separated list when the result only needs some columns:

~~~sql
SELECT title, author
FROM books;
~~~

The result has two columns and one result row for every book. Selecting columns explicitly keeps reports focused.

~~~sql
SELECT book_id, title, available_copies
FROM books;
~~~

The order in the `SELECT` list is the order of columns in the result. It does not change the table's stored column order.

## Return every column

An asterisk asks for all columns:

~~~sql
SELECT *
FROM books;
~~~

This is useful while exploring an unfamiliar table. In saved queries, explicit column names usually make output easier to understand and less likely to change unexpectedly.

## Select a calculated value

Expressions can produce result values without changing the table:

~~~sql
SELECT title, available_copies + 1
FROM books;
~~~

The second result column contains each stored count plus one. We will learn how to give that result column a friendly label later.

## Select a fixed value

A query can return a constant alongside each row:

~~~sql
SELECT title, 'Library copy' 
FROM books;
~~~

The text value appears for every returned book. This can help build a display result, but the value is not stored in the table.

## Choose columns from another table

The table after `FROM` determines where SQL looks for column values:

~~~sql
SELECT member_name, email
FROM members;
~~~

If a table does not contain the requested column, the database reports an error. Check spelling and table structure when a query fails.

## Solved review

1. **What does `SELECT title` choose?** The `title` column for the result.
2. **What does `FROM books` specify?** The table to read.
3. **How do you request every column?** Write `SELECT *`.
4. **Does a calculated expression update the stored row?** No. It only computes a value in the result.

## Solved exercises

### Exercise 1: Return book titles

~~~sql
SELECT title
FROM books;
~~~

### Exercise 2: Return each member's identifier and email

~~~sql
SELECT member_id, email
FROM members;
~~~

### Exercise 3: Return all columns from `loans`

~~~sql
SELECT *
FROM loans;
~~~

### Exercise 4: Return titles and a calculated copy count

~~~sql
SELECT title, available_copies + 2
FROM books;
~~~

The calculation is only part of the output.

## Solved coding challenge

Create a simple inventory report with a book title, author, and a calculated total if two new copies arrive:

~~~sql
SELECT title, author, available_copies + 2
FROM books;
~~~

For every book, the result shows the current count plus two. No rows are changed.

| [Previous: Write Clear SQL Statements](003-write-clear-sql-statements.md) | [All chapters](./) | [Next: Remove Repeated Values from Results](005-remove-repeated-values-from-results.md) |
| --- | :---: | ---: |

## References

- [SELECT](https://www.postgresql.org/docs/current/sql-select.html)
