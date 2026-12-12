| [Previous: Read Rows with SELECT](004-read-rows-with-select.md) | [All chapters](./) | [Next: Filter Rows with WHERE](006-filter-rows-with-where.md) |
| --- | :---: | ---: |

# 005 - Remove Repeated Values from Results

**Course section:** Reading data  
**Prerequisites:** Chapter 004 - Read Rows with SELECT  
**Core idea:** `DISTINCT` returns unique combinations from the selected columns.

## Why repeated results appear

A table can contain many books in the same category. This query returns one category value for every book, so a category may appear repeatedly:

~~~sql
SELECT category
FROM books;
~~~

Add `DISTINCT` after `SELECT` to return each category value once:

~~~sql
SELECT DISTINCT category
FROM books;
~~~

`DISTINCT` changes the result, not the stored rows.

## Uniqueness applies to the selected columns

When more than one column is selected, SQL keeps unique combinations of all selected values:

~~~sql
SELECT DISTINCT author, category
FROM books;
~~~

An author who writes in two categories can appear twice because the pairs differ. `DISTINCT` does not mean “unique author” when category is also selected.

## Compare with a normal result

~~~sql
SELECT category
FROM books;
~~~

This preserves repeated categories. The distinct version removes duplicate result rows:

~~~sql
SELECT DISTINCT category
FROM books;
~~~

Neither query deletes books or changes a category.

## Unique counts

Many SQL systems allow `COUNT(DISTINCT column)` to count different non-null values:

~~~sql
SELECT COUNT(DISTINCT category)
FROM books;
~~~

Aggregate functions will be covered later. Availability and exact behavior should be checked for the database being used.

## Solved review

1. **What does `DISTINCT` remove?** Duplicate rows from the query result based on the selected columns.
2. **Does it alter the original table?** No.
3. **What counts as a duplicate when two columns are selected?** A row with the same value in both selected columns.
4. **Can the same author appear more than once in a distinct author and category result?** Yes, if the author has different categories.

## Solved exercises

### Exercise 1: List every category once

~~~sql
SELECT DISTINCT category
FROM books;
~~~

### Exercise 2: List unique cities where members live

~~~sql
SELECT DISTINCT city
FROM members;
~~~

### Exercise 3: List unique title and author pairs

~~~sql
SELECT DISTINCT title, author
FROM books;
~~~

Both values together define whether a result row is repeated.

### Exercise 4: Keep repetitions

To show each book's category, including repeated values, omit `DISTINCT`:

~~~sql
SELECT category
FROM books;
~~~

## Solved coding challenge

Show all unique combinations of branch city and branch name:

~~~sql
SELECT DISTINCT city, branch_name
FROM branches;
~~~

If a city has multiple branch names, each different pair remains in the result.

| [Previous: Read Rows with SELECT](004-read-rows-with-select.md) | [All chapters](./) | [Next: Filter Rows with WHERE](006-filter-rows-with-where.md) |
| --- | :---: | ---: |

## References

- [SELECT DISTINCT](https://www.postgresql.org/docs/current/sql-select.html)
