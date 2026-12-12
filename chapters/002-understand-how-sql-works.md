| [Previous: Ask Questions of Data with SQL](001-ask-questions-of-data-with-sql.md) | [All chapters](./) | [Next: Write Clear SQL Statements](003-write-clear-sql-statements.md) |
| --- | :---: | ---: |

# 002 - Understand How SQL Works

**Course section:** SQL foundations  
**Prerequisites:** Chapter 001 - Ask Questions of Data with SQL  
**Core idea:** SQL is a shared language for describing operations on relational data, while a database system does the actual work.

## What SQL is used for

SQL means Structured Query Language. An application or a person sends SQL statements to a database system to ask for information or make a change. The system checks the statement, finds the requested data, and returns a result or a status.

For example, a library could ask:

~~~sql
SELECT title
FROM books
WHERE available_copies > 0;
~~~

This asks for titles of books with at least one available copy. SQL describes the request; the database reads the stored rows.

## A database is a collection of related tables

A relational database stores information in tables. A table has a defined set of columns and any number of rows. Each row represents one record, such as one book or one member.

~~~text
books
- book_id
- title
- author
- available_copies
~~~

The `book_id` can identify a book. A separate `members` table can store people. A `loans` table can record which member borrowed which book. Identifiers let related records refer to one another without copying every detail into every table.

## SQL describes different kinds of work

### Read information

`SELECT` returns data without changing the stored rows:

~~~sql
SELECT title, author
FROM books;
~~~

### Add information

`INSERT` creates a row:

~~~sql
INSERT INTO books (book_id, title, author, available_copies)
VALUES (301, 'Small Garden Atlas', 'Mira Sen', 4);
~~~

### Change information

`UPDATE` changes selected rows:

~~~sql
UPDATE books
SET available_copies = 3
WHERE book_id = 301;
~~~

### Remove information

`DELETE` removes selected rows:

~~~sql
DELETE FROM books
WHERE book_id = 301;
~~~

The `WHERE` condition matters for update and delete statements. Without one, the statement can affect every row in the table.

### Define the table shape

`CREATE TABLE` describes columns and their types:

~~~sql
CREATE TABLE reading_lists (
    list_id INTEGER PRIMARY KEY,
    list_name VARCHAR(80) NOT NULL,
    created_on DATE
);
~~~

The exact type names and rules can vary by database system. We will keep examples focused on ideas that transfer between systems and point out important differences.

## SQL is declarative

In a query, you describe the result you want. The database decides how to find it. For example, this request names the desired columns and condition:

~~~sql
SELECT title, author
FROM books
WHERE available_copies >= 2;
~~~

You do not manually tell the database which disk block to read first. The database engine plans the work using its knowledge of the tables and available indexes.

## SQL and database products

SQLite, MySQL, PostgreSQL, SQL Server, and Oracle Database all support SQL. Their common statements often look alike, but functions, data types, and features can differ. A limit on returned rows, for instance, is written differently in some systems. Learn the general idea first, then check the syntax for the database you are using.

## Solved review

1. **What does SQL stand for?** Structured Query Language.
2. **Which statement reads rows?** `SELECT`.
3. **Which statement adds a row?** `INSERT`.
4. **Does SQL itself store the database files?** No. A database management system stores and manages the data and interprets SQL.
5. **Will every SQL feature look identical in every database product?** No. The shared ideas are broad, but some syntax and behavior differ.

## Solved exercises

### Exercise 1: Choose a statement

A librarian wants to list book titles. Use `SELECT`:

~~~sql
SELECT title
FROM books;
~~~

### Exercise 2: Add a member

Assume `members` has columns `member_id`, `member_name`, and `email`. Add one member:

~~~sql
INSERT INTO members (member_id, member_name, email)
VALUES (42, 'Noah Iyer', 'noah@example.test');
~~~

### Exercise 3: Explain the filter

~~~sql
SELECT title
FROM books
WHERE available_copies > 0;
~~~

The query returns the `title` column only for rows where `available_copies` is greater than zero.

### Exercise 4: Add a safety condition

Set book 301's copy count to 5. The identifier keeps the update focused on one book:

~~~sql
UPDATE books
SET available_copies = 5
WHERE book_id = 301;
~~~

## Solved coding challenge

Create a table for library branches, add one branch, and read it back:

~~~sql
CREATE TABLE branches (
    branch_id INTEGER PRIMARY KEY,
    branch_name VARCHAR(100) NOT NULL,
    city VARCHAR(80) NOT NULL
);

INSERT INTO branches (branch_id, branch_name, city)
VALUES (1, 'Riverbend Library', 'Bengaluru');

SELECT branch_id, branch_name, city
FROM branches;
~~~

The `CREATE TABLE` statement defines the shape, `INSERT` adds a record, and `SELECT` checks the result. Type details can depend on the database system.

| [Previous: Ask Questions of Data with SQL](001-ask-questions-of-data-with-sql.md) | [All chapters](./) | [Next: Write Clear SQL Statements](003-write-clear-sql-statements.md) |
| --- | :---: | ---: |

## References

- [PostgreSQL SQL syntax](https://www.postgresql.org/docs/current/sql-syntax.html)
