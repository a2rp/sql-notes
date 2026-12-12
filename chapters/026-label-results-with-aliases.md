| [Previous: Filter an Inclusive Range with BETWEEN](025-filter-an-inclusive-range-with-between.md) | [All chapters](./) | [Next: Solve a Query Alias Challenge](027-solve-a-query-alias-challenge.md) |
| --- | :---: | ---: |

# 026 - Label Results with Aliases

**Course section:** Building readable queries  
**Prerequisites:** Chapter 025 - Filter an Inclusive Range with BETWEEN  
**Core idea:** An alias gives a table or result column a temporary name inside a query.

## Label a result column

Use `AS` to give an output column a clear heading:

~~~sql
SELECT title AS book_title,
       available_copies AS copies_in_stock
FROM books;
~~~

The alias changes the result label only. It does not rename the stored column.

## Label calculated values

~~~sql
SELECT title,
       available_copies + 1 AS stock_after_delivery
FROM books;
~~~

The expression is computed for each row, and the alias names that result column.

## AS can be optional

Many SQL systems allow an alias without `AS`:

~~~sql
SELECT title book_title
FROM books;
~~~

Using `AS` is more explicit and helps avoid confusion with complex expressions. Alias quoting rules differ across database products. Prefer simple names with letters and underscores.

## Give a table a short name

Table aliases are often used when a query refers to a table repeatedly:

~~~sql
SELECT b.title, b.author
FROM books AS b;
~~~

Here `b` is a short name for `books` within this statement. It does not rename the table.

## Alias scope

Aliases are part of a query result or statement. Their use in `ORDER BY`, `GROUP BY`, or `WHERE` can differ based on database rules and query evaluation. The safest approach is to use the original expression in a filter and use an alias to label the returned value.

## Solved review

1. **Does a column alias rename the database column?** No. It labels a query result.
2. **What does `AS b` do after a table name?** It gives the table a short alias within the statement.
3. **Why prefer `AS`?** It makes the alias boundary easy to read.
4. **Can an expression have an alias?** Yes.

## Solved exercises

### Exercise 1: Label book titles

~~~sql
SELECT title AS book_title
FROM books;
~~~

### Exercise 2: Label a calculated field

~~~sql
SELECT available_copies * 2 AS projected_stock
FROM books;
~~~

### Exercise 3: Label a summary

~~~sql
SELECT COUNT(*) AS number_of_members
FROM members;
~~~

### Exercise 4: Use a table alias

~~~sql
SELECT m.member_name, m.city
FROM members AS m;
~~~

## Solved coding challenge

Create a compact library inventory output with readable result names and only books with stock:

~~~sql
SELECT b.title AS book_title,
       b.category AS shelf_category,
       b.available_copies AS copies_ready
FROM books AS b
WHERE b.available_copies > 0
ORDER BY b.title;
~~~

The table alias shortens qualified names. The column aliases make the output headings suitable for a report.

| [Previous: Filter an Inclusive Range with BETWEEN](025-filter-an-inclusive-range-with-between.md) | [All chapters](./) | [Next: Solve a Query Alias Challenge](027-solve-a-query-alias-challenge.md) |
| --- | :---: | ---: |

## References

- [SELECT output columns](https://www.postgresql.org/docs/current/sql-select.html)
