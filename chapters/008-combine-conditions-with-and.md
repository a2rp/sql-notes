| [Previous: Sort Query Results](007-sort-query-results.md) | [All chapters](./) | [Next: Match Either Condition with OR](009-match-either-condition-with-or.md) |
| --- | :---: | ---: |

# 008 - Combine Conditions with AND

**Course section:** Filtering data  
**Prerequisites:** Chapter 007 - Sort Query Results  
**Core idea:** `AND` keeps a row only when every joined condition is true.

## Require multiple facts

Use `AND` when a row must satisfy all listed requirements:

~~~sql
SELECT title, category, available_copies
FROM books
WHERE category = 'History'
  AND available_copies > 0;
~~~

The result includes History books that have a copy available. A row that satisfies only one condition is left out.

## Combine comparisons

Conditions can compare different columns:

~~~sql
SELECT member_id, member_name, city
FROM members
WHERE city = 'Bengaluru'
  AND member_id >= 30;
~~~

The member must live in Bengaluru and have an identifier of at least 30.

## Add a third condition

~~~sql
SELECT title, category, available_copies
FROM books
WHERE category = 'History'
  AND available_copies > 0
  AND title <> 'Old Survey';
~~~

Every condition must be true for a row to remain. More conditions narrow the results.

## Parentheses make mixed logic clear

When `AND` and `OR` appear together, use parentheses to show the intended grouping:

~~~sql
SELECT title, category, available_copies
FROM books
WHERE available_copies > 0
  AND (category = 'History' OR category = 'Science');
~~~

This asks for an available book that belongs to either category. The next chapter focuses on `OR`.

## Solved review

1. **When does an `AND` filter include a row?** When all its conditions are true.
2. **Does adding another `AND` usually broaden the result?** No. It adds another requirement and usually narrows the result.
3. **How can a query make mixed `AND` and `OR` logic clear?** Group related conditions with parentheses.

## Solved exercises

### Exercise 1: Find available History books

~~~sql
SELECT title
FROM books
WHERE category = 'History'
  AND available_copies > 0;
~~~

### Exercise 2: Find members in Pune with an identifier under 50

~~~sql
SELECT member_id, member_name
FROM members
WHERE city = 'Pune'
  AND member_id < 50;
~~~

### Exercise 3: Find loans for member 42 after a date

~~~sql
SELECT loan_id, loan_date
FROM loans
WHERE member_id = 42
  AND loan_date >= '2026-10-01';
~~~

### Exercise 4: Require three conditions

Find Bengaluru members with an identifier of at least 30 and an email value:

~~~sql
SELECT member_id, member_name, email
FROM members
WHERE city = 'Bengaluru'
  AND member_id >= 30
  AND email IS NOT NULL;
~~~

`IS NOT NULL` checks for a present value. Missing values are covered in a later chapter.

## Solved coding challenge

Find books in either the History or Science category that have at least two copies available:

~~~sql
SELECT title, category, available_copies
FROM books
WHERE (category = 'History' OR category = 'Science')
  AND available_copies >= 2;
~~~

The parentheses ensure the copy requirement applies to both categories.

| [Previous: Sort Query Results](007-sort-query-results.md) | [All chapters](./) | [Next: Match Either Condition with OR](009-match-either-condition-with-or.md) |
| --- | :---: | ---: |

## References

- [Logical operators](https://www.postgresql.org/docs/current/functions-logical.html)
