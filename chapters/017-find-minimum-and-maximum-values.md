| [Previous: Summarize Data with Aggregate Functions](016-summarize-data-with-aggregate-functions.md) | [All chapters](./) | [Next: Find the Largest Value with MAX](018-find-the-largest-value-with-max.md) |
| --- | :---: | ---: |

# 017 - Find Minimum and Maximum Values

**Course section:** Summarizing data  
**Prerequisites:** Chapter 016 - Summarize Data with Aggregate Functions  
**Core idea:** `MIN` and `MAX` return the smallest and largest non-null values in a set.

## Find the smallest value

~~~sql
SELECT MIN(available_copies)
FROM books;
~~~

For a numeric column, `MIN` returns the lowest value. For text or dates, ordering follows the database's comparison rules.

## Find the largest value

~~~sql
SELECT MAX(available_copies)
FROM books;
~~~

`MAX` returns the highest value in the input set. Both functions return a single summary value when no grouping is used.

## Apply a filter first

~~~sql
SELECT MIN(available_copies), MAX(available_copies)
FROM books
WHERE category = 'Science';
~~~

The query finds the smallest and largest copy counts among Science books only. If no row matches, the aggregate result is null.

## Text and date values

~~~sql
SELECT MIN(loan_date), MAX(loan_date)
FROM loans;
~~~

For dates, the values represent the earliest and latest dates. For text, the result is based on collation and may vary with locale or database configuration.

## NULL values

`MIN` and `MAX` skip null values. If every input value is null, the result is `NULL`. Add `WHERE column IS NOT NULL` when the query should operate only on known values.

## Solved review

1. **What does `MIN` return for a numeric column?** Its smallest non-null value.
2. **What does `MAX` return?** Its largest non-null value.
3. **Can these functions find earliest and latest dates?** Yes, when applied to a date column.
4. **What happens if every value is null?** The result is null.

## Solved exercises

### Exercise 1: Find the smallest stock count

~~~sql
SELECT MIN(available_copies)
FROM books;
~~~

### Exercise 2: Find the largest member identifier

~~~sql
SELECT MAX(member_id)
FROM members;
~~~

### Exercise 3: Find the oldest loan date for member 42

~~~sql
SELECT MIN(loan_date)
FROM loans
WHERE member_id = 42;
~~~

### Exercise 4: Find known minimum and maximum stock values

~~~sql
SELECT MIN(available_copies), MAX(available_copies)
FROM books
WHERE available_copies IS NOT NULL;
~~~

## Solved coding challenge

Create a result that shows the lowest and highest stock counts among books that currently have copies:

~~~sql
SELECT MIN(available_copies), MAX(available_copies)
FROM books
WHERE available_copies > 0;
~~~

The filter removes zero and negative counts before the two aggregates calculate their results.

| [Previous: Summarize Data with Aggregate Functions](016-summarize-data-with-aggregate-functions.md) | [All chapters](./) | [Next: Find the Largest Value with MAX](018-find-the-largest-value-with-max.md) |
| --- | :---: | ---: |

## References

- [Aggregate functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
