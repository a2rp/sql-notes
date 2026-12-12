| [Previous: Keep Every Right Row with RIGHT JOIN](031-keep-every-right-row-with-right-join.md) | [All chapters](./) | [Next: Compare Rows with a SELF JOIN](033-compare-rows-with-a-self-join.md) |
| --- | :---: | ---: |

# 032 - Keep Matched and Unmatched Rows with FULL JOIN

**Course section:** Combining data  
**Prerequisites:** Chapter 031 - Keep Every Right Row with RIGHT JOIN  
**Core idea:** `FULL OUTER JOIN` keeps matching rows plus unmatched rows from both input tables.

## Preserve both sides

~~~sql
SELECT m.member_id, m.member_name, l.loan_id
FROM members AS m
FULL OUTER JOIN loans AS l
  ON m.member_id = l.member_id;
~~~

Matching member and loan rows appear together. A member without a loan remains with null loan values. A loan without a member remains with null member values.

Many systems allow the shorter spelling `FULL JOIN`. Support for full outer joins varies; some databases do not implement them directly.

## Read unmatched rows

Check either side's key to find records with no match:

~~~sql
SELECT m.member_id, m.member_name, l.loan_id, l.member_id
FROM members AS m
FULL OUTER JOIN loans AS l
  ON m.member_id = l.member_id
WHERE m.member_id IS NULL
   OR l.loan_id IS NULL;
~~~

This keeps rows unmatched on either side. Use key columns that cannot be null in genuine records.

## Combine the identifiers for display

When a full join has a key from either side, `COALESCE` can display the first non-null key:

~~~sql
SELECT COALESCE(m.member_id, l.member_id) AS member_id,
       m.member_name,
       l.loan_id
FROM members AS m
FULL OUTER JOIN loans AS l
  ON m.member_id = l.member_id;
~~~

`COALESCE` returns the first non-null argument. Check support and type compatibility in the selected database.

## Check database support

Full outer join support differs across products. If unavailable, equivalent results can often be composed with left and right joins plus `UNION`, with care to avoid duplicate matches. Prefer native `FULL OUTER JOIN` when the database supports it.

## Solved review

1. **Which rows does a full outer join preserve?** Matches and unmatched rows from both sides.
2. **What appears for a missing partner?** Null values for columns from that side.
3. **Do all database systems support this join?** No.
4. **What does `COALESCE` do in the example?** It displays the member identifier from whichever side is present.

## Solved exercises

### Exercise 1: Keep all members and all loans

~~~sql
SELECT m.member_name, l.loan_id
FROM members AS m
FULL OUTER JOIN loans AS l
  ON m.member_id = l.member_id;
~~~

### Exercise 2: Keep every branch and workshop

~~~sql
SELECT b.branch_name, w.title
FROM branches AS b
FULL OUTER JOIN workshops AS w
  ON b.branch_id = w.branch_id;
~~~

This assumes workshops have a `branch_id` column.

### Exercise 3: Show only unmatched members or loans

~~~sql
SELECT m.member_id, m.member_name, l.loan_id
FROM members AS m
FULL OUTER JOIN loans AS l
  ON m.member_id = l.member_id
WHERE m.member_id IS NULL
   OR l.loan_id IS NULL;
~~~

### Exercise 4: Display whichever member identifier exists

~~~sql
SELECT COALESCE(m.member_id, l.member_id) AS member_id,
       m.member_name,
       l.loan_id
FROM members AS m
FULL OUTER JOIN loans AS l
  ON m.member_id = l.member_id;
~~~

## Solved coding challenge

Build a reconciliation query that lists every member and every loan, labels the effective member identifier, and identifies whether one side is missing:

~~~sql
SELECT COALESCE(m.member_id, l.member_id) AS member_id,
       m.member_name,
       l.loan_id,
       CASE
           WHEN m.member_id IS NULL THEN 'Missing member'
           WHEN l.loan_id IS NULL THEN 'No loan recorded'
           ELSE 'Matched'
       END AS match_status
FROM members AS m
FULL OUTER JOIN loans AS l
  ON m.member_id = l.member_id;
~~~

`CASE` returns a label based on the join result. The full outer join keeps rows from both tables even when the other side is absent.

| [Previous: Keep Every Right Row with RIGHT JOIN](031-keep-every-right-row-with-right-join.md) | [All chapters](./) | [Next: Compare Rows with a SELF JOIN](033-compare-rows-with-a-self-join.md) |
| --- | :---: | ---: |

## References

- [FULL OUTER JOIN](https://www.postgresql.org/docs/current/queries-table-expressions.html)
