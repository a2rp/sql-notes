| [Previous: Count Rows and Values](019-count-rows-and-values.md) | [All chapters](./) | [Next: Calculate Average Values with AVG](021-calculate-average-values-with-avg.md) |
| --- | :---: | ---: |

# 020 - Add Values with SUM

**Course section:** Summarizing data  
**Prerequisites:** Chapter 019 - Count Rows and Values  
**Core idea:** `SUM` adds non-null numeric values from the rows being summarized.

## Total a numeric column

~~~sql
SELECT SUM(available_copies)
FROM books;
~~~

The result is the total known number of available copies. `SUM` is intended for numeric expressions.

## Filter before summing

~~~sql
SELECT SUM(available_copies)
FROM books
WHERE category = 'Science';
~~~

Only matching rows contribute to the total.

## Sum an expression

~~~sql
SELECT SUM(available_copies * 2)
FROM books;
~~~

This adds twice each row's copy count. The expression is calculated for each input row, then the values are added.

## NULL and empty input

`SUM` ignores null values. If no non-null values are available, many SQL systems return `NULL`, not zero. If a report should display zero instead, use a database-supported null-handling function such as `COALESCE`:

~~~sql
SELECT COALESCE(SUM(available_copies), 0)
FROM books
WHERE category = 'Rare';
~~~

`COALESCE` is standard in many current SQL systems, but confirm support for your target.

## Avoid adding unrelated totals

A total is useful only when the values share a meaningful unit. Do not add prices stored in different currencies or counts that represent different measurements without an intentional conversion.

## Solved review

1. **What does `SUM` calculate?** The total of non-null numeric values in its input.
2. **Can a filter be applied first?** Yes, with `WHERE`.
3. **Does `SUM` include null values as zero?** It skips them; an empty set of known values may produce null.
4. **How can an empty total be displayed as zero?** Wrap it with `COALESCE` where supported.

## Solved exercises

### Exercise 1: Total the current book stock

~~~sql
SELECT SUM(available_copies)
FROM books;
~~~

### Exercise 2: Total stock in the History category

~~~sql
SELECT SUM(available_copies)
FROM books
WHERE category = 'History';
~~~

### Exercise 3: Total stock after counting one extra copy per book

~~~sql
SELECT SUM(available_copies + 1)
FROM books;
~~~

### Exercise 4: Show zero when the selected category has no known stock

~~~sql
SELECT COALESCE(SUM(available_copies), 0)
FROM books
WHERE category = 'Rare';
~~~

## Solved coding challenge

Calculate how many known copies are available across books that are not out of stock:

~~~sql
SELECT SUM(available_copies)
FROM books
WHERE available_copies > 0;
~~~

The filter keeps positive values and the aggregate adds those counts. If no rows qualify, use `COALESCE` when the report should show zero.

| [Previous: Count Rows and Values](019-count-rows-and-values.md) | [All chapters](./) | [Next: Calculate Average Values with AVG](021-calculate-average-values-with-avg.md) |
| --- | :---: | ---: |

## References

- [SUM aggregate](https://www.postgresql.org/docs/current/functions-aggregate.html)
