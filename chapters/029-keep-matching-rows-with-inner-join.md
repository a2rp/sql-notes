| [Previous: Combine Related Tables with Joins](028-combine-related-tables-with-joins.md) | [All chapters](./) | [Next: Keep Every Left Row with LEFT JOIN](030-keep-every-left-row-with-left-join.md) |
| --- | :---: | ---: |

# 029 - Keep Matching Rows with INNER JOIN

**Course section:** Combining data  
**Prerequisites:** Chapter 028 - Combine Related Tables with Joins  
**Core idea:** `INNER JOIN` returns pairs of rows for which the join condition matches.

## Match members to loans

~~~sql
SELECT m.member_name, l.loan_id, l.loan_date
FROM members AS m
INNER JOIN loans AS l
  ON m.member_id = l.member_id;
~~~

Only members with a matching loan and loans with a matching member are included. The word `INNER` may be omitted in many systems:

~~~sql
SELECT m.member_name, l.loan_id
FROM members AS m
JOIN loans AS l
  ON m.member_id = l.member_id;
~~~

## Match multiple key columns

Some relationships use more than one column. Include every part of the key in the condition:

~~~sql
SELECT r.room_name, s.session_date
FROM rooms AS r
INNER JOIN sessions AS s
  ON r.building_id = s.building_id
 AND r.room_number = s.room_number;
~~~

This example assumes room identity is defined by both building and room number.

## Matching duplicates are retained

If one member has several loans, the joined output contains one row per matching loan. `INNER JOIN` does not automatically remove duplicate-looking values. Use `DISTINCT` only when the desired output is a set of unique selected values.

## Filter joined rows

~~~sql
SELECT m.member_name, l.loan_id
FROM members AS m
INNER JOIN loans AS l
  ON m.member_id = l.member_id
WHERE l.returned_on IS NULL;
~~~

This keeps matched loans that have no recorded return date.

## Solved review

1. **What rows does an inner join keep?** Rows with a match according to the `ON` condition.
2. **What happens to a member with no loans?** That member is absent from this result.
3. **Does an inner join remove repeated member names?** No. Each matching loan can produce another row.
4. **Where can result filters be written?** In a `WHERE` clause after the join.

## Solved exercises

### Exercise 1: Show loans with member names

~~~sql
SELECT l.loan_id, m.member_name
FROM loans AS l
INNER JOIN members AS m
  ON l.member_id = m.member_id;
~~~

### Exercise 2: Show books with matching categories

~~~sql
SELECT b.title, c.category_name
FROM books AS b
INNER JOIN categories AS c
  ON b.category = c.category_name;
~~~

### Exercise 3: Show only open loans

~~~sql
SELECT m.member_name, l.loan_id
FROM members AS m
INNER JOIN loans AS l
  ON m.member_id = l.member_id
WHERE l.returned_on IS NULL;
~~~

### Exercise 4: Keep only loans for selected cities

~~~sql
SELECT m.member_name, m.city, l.loan_id
FROM members AS m
INNER JOIN loans AS l
  ON m.member_id = l.member_id
WHERE m.city IN ('Pune', 'Bengaluru');
~~~

## Solved coding challenge

Create a report of each open loan with its member's name and email, ordered by due date. Assume `loans` contains `due_date`:

~~~sql
SELECT m.member_name, m.email, l.loan_id, l.due_date
FROM members AS m
INNER JOIN loans AS l
  ON m.member_id = l.member_id
WHERE l.returned_on IS NULL
ORDER BY l.due_date ASC;
~~~

Only loans linked to a member appear. Open loans are identified by a missing return date.

| [Previous: Combine Related Tables with Joins](028-combine-related-tables-with-joins.md) | [All chapters](./) | [Next: Keep Every Left Row with LEFT JOIN](030-keep-every-left-row-with-left-join.md) |
| --- | :---: | ---: |

## References

- [INNER JOIN](https://www.postgresql.org/docs/current/queries-table-expressions.html)
