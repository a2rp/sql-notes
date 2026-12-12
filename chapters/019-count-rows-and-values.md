| [Previous: Find the Largest Value with MAX](018-find-the-largest-value-with-max.md) | [All chapters](./) | [Next: Add Values with SUM](020-add-values-with-sum.md) |
| --- | :---: | ---: |

# 019 - Count Rows and Values

**Course section:** Summarizing data  
**Prerequisites:** Chapter 018 - Find the Largest Value with MAX  
**Core idea:** `COUNT` can count rows, non-null values in a column, or distinct values.

## Count rows

~~~sql
SELECT COUNT(*)
FROM books;
~~~

`COUNT(*)` counts every row in the filtered input set, regardless of whether any particular column is null.

## Count non-null values

~~~sql
SELECT COUNT(email)
FROM members;
~~~

`COUNT(email)` counts rows where `email` is not null. It does not count empty text as missing unless the database stores it as `NULL`.

## Count distinct values

~~~sql
SELECT COUNT(DISTINCT city)
FROM members;
~~~

This counts unique non-null city values. Check support for this syntax in the target database, especially when counting several columns.

## Count after filtering

~~~sql
SELECT COUNT(*)
FROM books
WHERE available_copies > 0;
~~~

The filter chooses the input rows. `COUNT` summarizes only those rows.

## Count grouped values preview

Counting rows per category needs grouping, a separate clause not in this lesson list. A basic aggregate without `GROUP BY` returns one overall count; do not add an ordinary detail column and expect one count per value.

## Solved review

1. **Does `COUNT(*)` skip rows with a null column?** No, it counts rows.
2. **What does `COUNT(email)` skip?** Rows where email is null.
3. **What does `COUNT(DISTINCT city)` count?** Different non-null city values.
4. **Can `WHERE` be used with `COUNT`?** Yes. It filters rows before the count is calculated.

## Solved exercises

### Exercise 1: Count all books

~~~sql
SELECT COUNT(*)
FROM books;
~~~

### Exercise 2: Count books with copies available

~~~sql
SELECT COUNT(*)
FROM books
WHERE available_copies > 0;
~~~

### Exercise 3: Count members with an email value

~~~sql
SELECT COUNT(email)
FROM members;
~~~

### Exercise 4: Count different member cities

~~~sql
SELECT COUNT(DISTINCT city)
FROM members;
~~~

## Solved coding challenge

Report the number of loans made for member 42 and the number of those rows with a recorded return date:

~~~sql
SELECT COUNT(*) AS loan_rows,
       COUNT(returned_on) AS returned_rows
FROM loans
WHERE member_id = 42;
~~~

The first count includes all matching loan rows. The second only counts rows with a non-null return date.

| [Previous: Find the Largest Value with MAX](018-find-the-largest-value-with-max.md) | [All chapters](./) | [Next: Add Values with SUM](020-add-values-with-sum.md) |
| --- | :---: | ---: |

## References

- [COUNT aggregate](https://www.postgresql.org/docs/current/functions-aggregate.html)
