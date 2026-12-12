| [Previous: Remove Repeated Values from Results](005-remove-repeated-values-from-results.md) | [All chapters](./) | [Next: Sort Query Results](007-sort-query-results.md) |
| --- | :---: | ---: |

# 006 - Filter Rows with WHERE

**Course section:** Reading data  
**Prerequisites:** Chapter 005 - Remove Repeated Values from Results  
**Core idea:** `WHERE` keeps rows that satisfy a condition.

## Return only matching rows

Without a filter, a query returns every row from its table. Add `WHERE` to request only matching records:

~~~sql
SELECT title, available_copies
FROM books
WHERE available_copies > 0;
~~~

The condition is checked for each row. A row is included when the comparison is true.

## Compare values

Common comparison operators are `=`, `<>`, `>`, `<`, `>=`, and `<=`:

~~~sql
SELECT title
FROM books
WHERE category = 'History';
~~~

~~~sql
SELECT title, available_copies
FROM books
WHERE available_copies <= 2;
~~~

`<>` means not equal in standard SQL. Some systems also accept `!=`. A comparison with text uses quotes around the text value. Case sensitivity depends on the database and its collation.

## Filter by a date or identifier

Identifiers are often numeric:

~~~sql
SELECT member_name, email
FROM members
WHERE member_id = 42;
~~~

Many SQL systems compare dates using quoted ISO-style values:

~~~sql
SELECT loan_id, member_id, loan_date
FROM loans
WHERE loan_date >= '2026-10-01';
~~~

Exact date types and literal rules can vary by database.

## A condition does not sort rows

`WHERE` chooses which rows appear. It does not promise an order. To sort results, add `ORDER BY` in a later clause:

~~~sql
SELECT title
FROM books
WHERE available_copies > 0;
~~~

The database may return rows in any order unless the query requests ordering.

## Solved review

1. **What does `WHERE` do?** Filters rows by a condition.
2. **What does `>=` mean?** Greater than or equal to.
3. **How is text compared?** For example, `category = 'History'`.
4. **Does a filter set the result order?** No. Use `ORDER BY` to request an order.

## Solved exercises

### Exercise 1: Find member 42

~~~sql
SELECT member_name
FROM members
WHERE member_id = 42;
~~~

### Exercise 2: Find books with no copies available

~~~sql
SELECT title
FROM books
WHERE available_copies = 0;
~~~

### Exercise 3: Find books not in the History category

~~~sql
SELECT title, category
FROM books
WHERE category <> 'History';
~~~

This comparison does not match missing category values. `NULL` needs a separate test.

### Exercise 4: Find branches in Bengaluru

~~~sql
SELECT branch_name
FROM branches
WHERE city = 'Bengaluru';
~~~

## Solved coding challenge

Create a report of members whose identifiers are at least 30 and whose city is Bengaluru. The combined conditions will be studied in the next lessons, so this challenge uses one filter at a time in a subquery-free way by focusing on city:

~~~sql
SELECT member_id, member_name, city
FROM members
WHERE city = 'Bengaluru';
~~~

This returns Bengaluru members. To add the identifier rule, use `AND`:

~~~sql
SELECT member_id, member_name, city
FROM members
WHERE city = 'Bengaluru'
  AND member_id >= 30;
~~~

| [Previous: Remove Repeated Values from Results](005-remove-repeated-values-from-results.md) | [All chapters](./) | [Next: Sort Query Results](007-sort-query-results.md) |
| --- | :---: | ---: |

## References

- [WHERE clause](https://www.postgresql.org/docs/current/sql-select.html)
