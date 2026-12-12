| [Previous: Match a List of Values with IN](024-match-a-list-of-values-with-in.md) | [All chapters](./) | [Next: Label Results with Aliases](026-label-results-with-aliases.md) |
| --- | :---: | ---: |

# 025 - Filter an Inclusive Range with BETWEEN

**Course section:** Searching and matching  
**Prerequisites:** Chapter 024 - Match a List of Values with IN  
**Core idea:** `BETWEEN` matches values from a lower boundary through an upper boundary, including both endpoints.

## Match a numeric range

~~~sql
SELECT title, available_copies
FROM books
WHERE available_copies BETWEEN 2 AND 6;
~~~

This includes counts 2 and 6 as well as values between them. It is equivalent to `available_copies >= 2 AND available_copies <= 6`.

## Match a date range

~~~sql
SELECT loan_id, loan_date
FROM loans
WHERE loan_date BETWEEN '2026-10-01' AND '2026-10-31';
~~~

For a date-only column, both dates are included. If the column stores date and time, the end date literal can mean midnight at its start, so a half-open interval may be safer:

~~~sql
SELECT loan_id, loan_date
FROM loans
WHERE loan_date >= '2026-10-01'
  AND loan_date < '2026-11-01';
~~~

Exact date-time literals and comparisons vary by database.

## NOT BETWEEN

~~~sql
SELECT title, available_copies
FROM books
WHERE available_copies NOT BETWEEN 2 AND 6;
~~~

This excludes values within the inclusive range. A null value does not match either form because its comparisons are unknown.

## Choose sensible boundaries

The lower expression should be less than or equal to the upper expression for the intended range. If boundaries are reversed, ordinary implementations return no matches. Use compatible types on both ends.

## Solved review

1. **Are the `BETWEEN` endpoints included?** Yes.
2. **What is the equivalent comparison form?** `value >= lower AND value <= upper`.
3. **How can a date-time month query avoid the next month's midnight boundary?** Use an inclusive start and exclusive next-month start.
4. **Does `NOT BETWEEN` include null values?** No.

## Solved exercises

### Exercise 1: Find books with two to five copies

~~~sql
SELECT title, available_copies
FROM books
WHERE available_copies BETWEEN 2 AND 5;
~~~

### Exercise 2: Find member identifiers from 20 through 40

~~~sql
SELECT member_id, member_name
FROM members
WHERE member_id BETWEEN 20 AND 40;
~~~

### Exercise 3: Find loans within October 2026

For a date-only field:

~~~sql
SELECT loan_id, loan_date
FROM loans
WHERE loan_date BETWEEN '2026-10-01' AND '2026-10-31';
~~~

### Exercise 4: Find books outside the stock range

~~~sql
SELECT title, available_copies
FROM books
WHERE available_copies NOT BETWEEN 1 AND 3;
~~~

## Solved coding challenge

List loans for member 42 dated during October, using a half-open date interval that also works when `loan_date` stores time:

~~~sql
SELECT loan_id, loan_date
FROM loans
WHERE member_id = 42
  AND loan_date >= '2026-10-01'
  AND loan_date < '2026-11-01'
ORDER BY loan_date;
~~~

The upper bound includes all times on October 31 without including midnight on November 1.

| [Previous: Match a List of Values with IN](024-match-a-list-of-values-with-in.md) | [All chapters](./) | [Next: Label Results with Aliases](026-label-results-with-aliases.md) |
| --- | :---: | ---: |

## References

- [BETWEEN predicate](https://www.postgresql.org/docs/current/functions-comparison.html)
