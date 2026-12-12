| [Previous: Add Values with SUM](020-add-values-with-sum.md) | [All chapters](./) | [Next: Search Text with LIKE](022-search-text-with-like.md) |
| --- | :---: | ---: |

# 021 - Calculate Average Values with AVG

**Course section:** Summarizing data  
**Prerequisites:** Chapter 020 - Add Values with SUM  
**Core idea:** `AVG` calculates the arithmetic mean of non-null numeric values.

## Calculate a mean

~~~sql
SELECT AVG(available_copies)
FROM books;
~~~

The arithmetic mean is the sum of the known values divided by their count. A database may return a decimal result even when the input column stores whole numbers.

## Average a filtered set

~~~sql
SELECT AVG(available_copies)
FROM books
WHERE category = 'Science';
~~~

The filter is applied before the average is calculated. Averages are often more useful when paired with the group or time period they describe.

## NULL values and no matching rows

`AVG` ignores null values. If there are no non-null values to average, the result is `NULL`. It does not automatically treat a missing value as zero. That distinction can affect a report, so decide how missing measurements should be interpreted.

## Compare average with individual values

~~~sql
SELECT AVG(available_copies)
FROM books
WHERE available_copies IS NOT NULL;
~~~

The explicit null check is not required for `AVG`, but it communicates which values are being used.

## Solved review

1. **What is the arithmetic mean?** The total of values divided by the number of values.
2. **Does `AVG` treat null as zero?** No. It ignores null values.
3. **What if there are no known values?** The result is null.
4. **Can `WHERE` choose which values are averaged?** Yes.

## Solved exercises

### Exercise 1: Find average book stock

~~~sql
SELECT AVG(available_copies)
FROM books;
~~~

### Exercise 2: Find average stock for History books

~~~sql
SELECT AVG(available_copies)
FROM books
WHERE category = 'History';
~~~

### Exercise 3: Find the average loan identifier for one member

~~~sql
SELECT AVG(loan_id)
FROM loans
WHERE member_id = 42;
~~~

This is valid arithmetic, though an identifier average is rarely a useful business measurement.

### Exercise 4: Average only positive stock counts

~~~sql
SELECT AVG(available_copies)
FROM books
WHERE available_copies > 0;
~~~

## Solved coding challenge

Compare the average stock among books with known counts to the average for books that have copies available:

~~~sql
SELECT AVG(available_copies)
FROM books
WHERE available_copies IS NOT NULL;

SELECT AVG(available_copies)
FROM books
WHERE available_copies > 0;
~~~

The first average includes zero counts and skips nulls. The second includes only positive counts. They answer different questions.

| [Previous: Add Values with SUM](020-add-values-with-sum.md) | [All chapters](./) | [Next: Search Text with LIKE](022-search-text-with-like.md) |
| --- | :---: | ---: |

## References

- [AVG aggregate](https://www.postgresql.org/docs/current/functions-aggregate.html)
