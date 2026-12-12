| [Previous: Keep Matching Rows with INNER JOIN](029-keep-matching-rows-with-inner-join.md) | [All chapters](./) | [Next: Keep Every Right Row with RIGHT JOIN](031-keep-every-right-row-with-right-join.md) |
| --- | :---: | ---: |

# 030 - Keep Every Left Row with LEFT JOIN

**Course section:** Combining data  
**Prerequisites:** Chapter 029 - Keep Matching Rows with INNER JOIN  
**Core idea:** `LEFT JOIN` keeps every row from its left table and adds matching right-side values when they exist.

## Keep members who have no loans

~~~sql
SELECT m.member_name, l.loan_id, l.loan_date
FROM members AS m
LEFT JOIN loans AS l
  ON m.member_id = l.member_id;
~~~

Every member appears. A member without a loan has `NULL` in the selected loan columns. A member with several loans appears once for each matching loan.

## Find rows without a match

Filter for a null value from the right-side table to find members with no loan:

~~~sql
SELECT m.member_id, m.member_name
FROM members AS m
LEFT JOIN loans AS l
  ON m.member_id = l.member_id
WHERE l.loan_id IS NULL;
~~~

Choose a right-side column that cannot be null for a real matched row, such as a primary key.

## Put relationship conditions in ON

The `ON` clause determines which right-side rows count as a match. To show every member and only their open loans:

~~~sql
SELECT m.member_name, l.loan_id
FROM members AS m
LEFT JOIN loans AS l
  ON m.member_id = l.member_id
 AND l.returned_on IS NULL;
~~~

Moving `l.returned_on IS NULL` into `WHERE` can change the result by filtering rows after the join. Decide whether the condition defines a match or filters the finished result.

## Left and right positions matter

The table named before `LEFT JOIN` is the preserved left side. The table after it is optional on the right. Reversing the table order changes which rows are guaranteed to remain.

## Solved review

1. **Which rows are always preserved by a left join?** Every row from the left table.
2. **What appears in right-side columns when no match exists?** `NULL`.
3. **How can you find left rows with no right match?** Use a left join and test a non-nullable right key with `IS NULL`.
4. **Why does moving a condition from `ON` to `WHERE` matter?** It can remove preserved rows from the final result.

## Solved exercises

### Exercise 1: Show every member with any loan

~~~sql
SELECT m.member_name, l.loan_id
FROM members AS m
LEFT JOIN loans AS l
  ON m.member_id = l.member_id;
~~~

### Exercise 2: Find members who never borrowed a book

~~~sql
SELECT m.member_id, m.member_name
FROM members AS m
LEFT JOIN loans AS l
  ON m.member_id = l.member_id
WHERE l.loan_id IS NULL;
~~~

### Exercise 3: Keep every branch and any workshop there

~~~sql
SELECT b.branch_name, w.title
FROM branches AS b
LEFT JOIN workshops AS w
  ON b.branch_id = w.branch_id;
~~~

This assumes `workshops` has a `branch_id` column.

### Exercise 4: Show every member and only open loans

~~~sql
SELECT m.member_name, l.loan_id
FROM members AS m
LEFT JOIN loans AS l
  ON m.member_id = l.member_id
 AND l.returned_on IS NULL;
~~~

## Solved coding challenge

Report every member with the number of loan identifiers matched, including members with none. This uses `COUNT`, `LEFT JOIN`, and `GROUP BY` together:

~~~sql
SELECT m.member_id, m.member_name, COUNT(l.loan_id) AS loan_count
FROM members AS m
LEFT JOIN loans AS l
  ON m.member_id = l.member_id
GROUP BY m.member_id, m.member_name
ORDER BY m.member_name;
~~~

`COUNT(l.loan_id)` returns zero when no loan key matched. `COUNT(*)` would count the preserved member row and give a different result. Grouping syntax is introduced in a separate topic later in a full SQL course.

| [Previous: Keep Matching Rows with INNER JOIN](029-keep-matching-rows-with-inner-join.md) | [All chapters](./) | [Next: Keep Every Right Row with RIGHT JOIN](031-keep-every-right-row-with-right-join.md) |
| --- | :---: | ---: |

## References

- [LEFT OUTER JOIN](https://www.postgresql.org/docs/current/queries-table-expressions.html)
