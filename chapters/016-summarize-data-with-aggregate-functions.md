| [Previous: Limit Query Results](015-limit-query-results.md) | [All chapters](./) | [Next: Find Minimum and Maximum Values](017-find-minimum-and-maximum-values.md) |
| --- | :---: | ---: |

# 016 - Summarize Data with Aggregate Functions

**Course section:** Summarizing data  
**Prerequisites:** Chapter 015 - Limit Query Results  
**Core idea:** Aggregate functions turn values from multiple rows into a summary value.

## A single result can summarize many rows

Instead of returning one row per book, an aggregate can return one value for the whole set:

~~~sql
SELECT COUNT(*)
FROM books;
~~~

This counts rows in the table. Other common aggregates include `MIN`, `MAX`, `SUM`, and `AVG`.

~~~sql
SELECT MIN(available_copies), MAX(available_copies)
FROM books;
~~~

The query returns the smallest and largest copy counts.

## Aggregates can summarize filtered rows

Use `WHERE` before the aggregate result is calculated:

~~~sql
SELECT AVG(available_copies)
FROM books
WHERE category = 'Science';
~~~

This calculates the average only for Science books.

## NULL values are usually skipped

Most aggregate functions ignore null values in the expression. `COUNT(*)` counts rows, while `COUNT(email)` counts rows with a non-null email. If all selected values are null, `MIN`, `MAX`, `SUM`, or `AVG` may return `NULL`.

~~~sql
SELECT COUNT(*), COUNT(email)
FROM members;
~~~

Knowing which value is being counted is important when columns may be missing.

## Aggregate distinct values

Some aggregate functions can work on distinct values:

~~~sql
SELECT COUNT(DISTINCT city)
FROM members;
~~~

This counts different non-null city values. Exact support for distinct expressions can vary by system.

## One result versus grouped results

Without grouping, an aggregate summarizes the entire filtered set. A later lesson can group records to produce one summary per category. Keep ordinary detail columns out of a single aggregate query unless the database can determine how they relate to the summary.

## Solved review

1. **What does an aggregate function do?** Summarizes values from multiple rows into a result.
2. **Name five common aggregates.** `COUNT`, `MIN`, `MAX`, `SUM`, and `AVG`.
3. **What is counted by `COUNT(*)`?** Rows in the filtered input set.
4. **Does `COUNT(email)` count null emails?** No. It counts non-null email values.

## Solved exercises

### Exercise 1: Count all books

~~~sql
SELECT COUNT(*)
FROM books;
~~~

### Exercise 2: Find the highest stock count

~~~sql
SELECT MAX(available_copies)
FROM books;
~~~

### Exercise 3: Average copies for Science books

~~~sql
SELECT AVG(available_copies)
FROM books
WHERE category = 'Science';
~~~

### Exercise 4: Count members who supplied an email

~~~sql
SELECT COUNT(email)
FROM members;
~~~

## Solved coding challenge

Create a compact inventory summary with book count, total available copies, and average copies:

~~~sql
SELECT COUNT(*) AS book_count,
       SUM(available_copies) AS copies_in_stock,
       AVG(available_copies) AS average_copies
FROM books;
~~~

The aliases label the summary columns. The next lessons study each aggregate separately. Alias syntax is covered in detail later.

| [Previous: Limit Query Results](015-limit-query-results.md) | [All chapters](./) | [Next: Find Minimum and Maximum Values](017-find-minimum-and-maximum-values.md) |
| --- | :---: | ---: |

## References

- [Aggregate functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
