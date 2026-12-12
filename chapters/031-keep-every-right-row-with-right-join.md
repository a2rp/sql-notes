| [Previous: Keep Every Left Row with LEFT JOIN](030-keep-every-left-row-with-left-join.md) | [All chapters](./) | [Next: Keep Matched and Unmatched Rows with FULL JOIN](032-keep-matched-and-unmatched-rows-with-full-join.md) |
| --- | :---: | ---: |

# 031 - Keep Every Right Row with RIGHT JOIN

**Course section:** Combining data  
**Prerequisites:** Chapter 030 - Keep Every Left Row with LEFT JOIN  
**Core idea:** `RIGHT JOIN` preserves every row from the right table and adds matching values from the left when available.

## Preserve rows from the right table

~~~sql
SELECT m.member_name, l.loan_id, l.member_id
FROM members AS m
RIGHT JOIN loans AS l
  ON m.member_id = l.member_id;
~~~

Every loan remains in the result. If a loan has no matching member row, member columns are `NULL`. A valid foreign key may make such unmatched loans impossible, but legacy or imperfect data can still contain them.

## Express the same preservation with LEFT JOIN

Reverse the table order to preserve `loans` using a left join:

~~~sql
SELECT m.member_name, l.loan_id, l.member_id
FROM loans AS l
LEFT JOIN members AS m
  ON l.member_id = m.member_id;
~~~

This form is supported by more database systems than `RIGHT JOIN`. Prefer whichever is clearer for the project.

## Find unmatched right-side rows

~~~sql
SELECT l.loan_id, l.member_id
FROM members AS m
RIGHT JOIN loans AS l
  ON m.member_id = l.member_id
WHERE m.member_id IS NULL;
~~~

The test identifies loans without a matching member. Use a left-side key that cannot be null for a matched row.

## Solved review

1. **Which rows does `RIGHT JOIN` preserve?** All rows from the right-hand table.
2. **What fills missing left-side values?** `NULL`.
3. **How can the same preservation often be written without `RIGHT JOIN`?** Put the right table first and use `LEFT JOIN`.
4. **How do you find an unmatched right row?** Test a non-nullable left key for `IS NULL`.

## Solved exercises

### Exercise 1: Keep all loans and show any member name

~~~sql
SELECT l.loan_id, m.member_name
FROM members AS m
RIGHT JOIN loans AS l
  ON m.member_id = l.member_id;
~~~

### Exercise 2: Keep all workshops and show any branch

~~~sql
SELECT w.title, b.branch_name
FROM branches AS b
RIGHT JOIN workshops AS w
  ON b.branch_id = w.branch_id;
~~~

This assumes workshops store a branch identifier.

### Exercise 3: Find loans with no matching member

~~~sql
SELECT l.loan_id, l.member_id
FROM members AS m
RIGHT JOIN loans AS l
  ON m.member_id = l.member_id
WHERE m.member_id IS NULL;
~~~

### Exercise 4: Rewrite a right join as a left join

~~~sql
SELECT l.loan_id, m.member_name
FROM loans AS l
LEFT JOIN members AS m
  ON l.member_id = m.member_id;
~~~

The loan table is now on the preserved left side.

## Solved coding challenge

Produce a loan audit that retains every loan even if its member record is missing:

~~~sql
SELECT l.loan_id,
       l.loan_date,
       l.member_id,
       m.member_name
FROM members AS m
RIGHT JOIN loans AS l
  ON m.member_id = l.member_id
ORDER BY l.loan_date DESC;
~~~

The right-side loan row is preserved. The member's name is null if the relationship cannot be found.

| [Previous: Keep Every Left Row with LEFT JOIN](030-keep-every-left-row-with-left-join.md) | [All chapters](./) | [Next: Keep Matched and Unmatched Rows with FULL JOIN](032-keep-matched-and-unmatched-rows-with-full-join.md) |
| --- | :---: | ---: |

## References

- [RIGHT OUTER JOIN](https://www.postgresql.org/docs/current/queries-table-expressions.html)
