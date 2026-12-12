| [Previous: Understand How SQL Works](002-understand-how-sql-works.md) | [All chapters](./) | [Next: Read Rows with SELECT](004-read-rows-with-select.md) |
| --- | :---: | ---: |

# 003 - Write Clear SQL Statements

**Course section:** SQL foundations  
**Prerequisites:** Chapter 002 - Understand How SQL Works  
**Core idea:** SQL statements are made from keywords, names, values, and punctuation arranged in a readable order.

## A statement is an instruction

A SQL statement is a complete instruction sent to a database. This query asks for two columns from one table:

~~~sql
SELECT title, author
FROM books;
~~~

`SELECT` and `FROM` are keywords. `title`, `author`, and `books` are identifiers chosen for the database. The comma separates the selected columns, and the semicolon marks the end of the statement in many tools.

## Keywords and letter case

SQL keywords are commonly written in uppercase to make the structure easy to spot. Most systems also accept lowercase keywords:

~~~sql
select title, author
from books;
~~~

The query asks for the same result. Keep a consistent style in a project so statements are easier to review.

## Names and values

Identifiers name tables and columns. Use names that describe the stored information, such as `member_name` or `order_date`.

Text values are usually written in single quotes:

~~~sql
SELECT title
FROM books
WHERE author = 'Mira Sen';
~~~

Numbers do not need quotes for numeric comparisons:

~~~sql
SELECT title, available_copies
FROM books
WHERE available_copies >= 2;
~~~

Date literal syntax can differ between database systems. In many systems, a date is written as a quoted ISO-style value such as `'2026-10-18'`.

## Separate selected columns with commas

Each selected column belongs between `SELECT` and `FROM`:

~~~sql
SELECT book_id, title, author, available_copies
FROM books;
~~~

Do not add a comma after the final selected column:

~~~sql
SELECT book_id, title
FROM books;
~~~

The star selects every column:

~~~sql
SELECT *
FROM books;
~~~

It is handy for quick exploration. Naming the needed columns makes a query's output more predictable if the table later gains another column.

## Put each part on its own line

Whitespace and line breaks make a query easier to read. A common layout is:

~~~sql
SELECT title, author
FROM books
WHERE available_copies > 0
ORDER BY title;
~~~

Extra spaces do not normally change the meaning. Clear indentation becomes more useful when a statement has several conditions or joins.

## Comments explain intent

Use `--` for a line comment in many SQL systems:

~~~sql
-- Show books that can be borrowed today
SELECT title
FROM books
WHERE available_copies > 0;
~~~

Some systems also support a block comment between `/*` and `*/`:

~~~sql
/* This report only needs book titles. */
SELECT title
FROM books;
~~~

Comment syntax and script behavior can vary slightly. Comments should explain why a query exists or what a tricky part means, rather than repeat every keyword.

## Values are different from names

Quotes tell SQL that text is a value. A column name is generally not quoted as a string:

~~~sql
SELECT title
FROM books
WHERE title = 'Small Garden Atlas';
~~~

Here, `title` names a column and `'Small Garden Atlas'` is the value being compared. Identifier quoting rules differ among database products. Do not use quotes around ordinary names unless the database's identifier rules require it.

## Solved review

1. **What does `FROM books` identify?** The table whose rows the query reads.
2. **Why are keywords often uppercase?** It makes SQL structure easier to scan; it is a style choice in many systems.
3. **How is a text value commonly written?** In single quotes, such as `'Mira Sen'`.
4. **What does `--` begin in many SQL tools?** A line comment.
5. **Why avoid a comma after the last selected column?** A trailing comma can make the statement invalid in common SQL syntax.

## Solved exercises

### Exercise 1: Repair the missing comma

This statement is missing a separator between the names:

~~~sql
SELECT title author
FROM books;
~~~

Correct version:

~~~sql
SELECT title, author
FROM books;
~~~

### Exercise 2: Quote the text value

Find books by Mira Sen:

~~~sql
SELECT title
FROM books
WHERE author = 'Mira Sen';
~~~

### Exercise 3: Compare a number

Find books with at least three copies. The number is not a text literal:

~~~sql
SELECT title, available_copies
FROM books
WHERE available_copies >= 3;
~~~

### Exercise 4: Add a useful comment

~~~sql
-- List titles for the shelf label report
SELECT title
FROM books;
~~~

The comment describes the purpose and does not affect the query result.

## Solved coding challenge

Write a readable query that returns each member's name and email for a member whose identifier is 42. Add a comment that explains the query:

~~~sql
-- Find contact details for one library member
SELECT member_name, email
FROM members
WHERE member_id = 42;
~~~

The statement selects two named columns and uses a numeric identifier value in its filter.

| [Previous: Understand How SQL Works](002-understand-how-sql-works.md) | [All chapters](./) | [Next: Read Rows with SELECT](004-read-rows-with-select.md) |
| --- | :---: | ---: |

## References

- [SQL commands](https://www.postgresql.org/docs/current/sql-commands.html)
