| [Previous: Solve a Query Alias Challenge](027-solve-a-query-alias-challenge.md) | [All chapters](./) | [Next: Keep Matching Rows with INNER JOIN](029-keep-matching-rows-with-inner-join.md) |
| --- | :---: | ---: |

# 028 - Combine Related Tables with Joins

**Course section:** Combining data  
**Prerequisites:** Chapter 027 - Solve a Query Alias Challenge  
**Core idea:** A join combines rows from related tables using a matching condition.

## Why tables are joined

Member information belongs in `members`, while borrowing events belong in `loans`. The loan row can store the member's identifier, then a query can join the tables to show both the borrower's name and loan details.

~~~text
members.member_id  ->  loans.member_id
~~~

## Join two tables

~~~sql
SELECT m.member_name, l.loan_id, l.loan_date
FROM members AS m
JOIN loans AS l
  ON m.member_id = l.member_id;
~~~

`ON` states how rows are related. `m` and `l` are table aliases. In many databases, plain `JOIN` means `INNER JOIN`.

## A member can appear several times

If one member has three loans, that member's name can appear in three joined result rows. A join returns matching combinations, not one row per member automatically.

## What happens to unmatched rows

Join types determine what to do with rows that do not find a match:

- `INNER JOIN` keeps only matched pairs.
- `LEFT JOIN` keeps every left-side row and any match.
- `RIGHT JOIN` keeps every right-side row and any match.
- `FULL OUTER JOIN` keeps rows from either side, matched where possible.
- A self join uses one table twice with different aliases.

Later chapters explore each form.

## Use a precise join condition

If the join condition is missing, the query may pair every row in one table with every row in another. This can create a huge result. Always identify the relationship and write the `ON` condition carefully.

~~~sql
SELECT m.member_name, l.loan_id
FROM members AS m
JOIN loans AS l
  ON m.member_id = l.member_id;
~~~

## Solved review

1. **What does a join do?** Combines rows from tables based on a relationship.
2. **What does `ON` describe?** The condition used to match rows.
3. **Can a member name appear more than once?** Yes, if multiple matching loan rows exist.
4. **Why should the join condition be checked?** A missing or incorrect condition can produce many unintended row combinations.

## Solved exercises

### Exercise 1: Show each loan with its member name

~~~sql
SELECT l.loan_id, m.member_name
FROM loans AS l
JOIN members AS m
  ON l.member_id = m.member_id;
~~~

### Exercise 2: Show books and their copy counts with categories

Assume `categories` has a `category_name` and a matching `category` value:

~~~sql
SELECT b.title, c.category_name, b.available_copies
FROM books AS b
JOIN categories AS c
  ON b.category = c.category_name;
~~~

### Exercise 3: Filter a joined result

~~~sql
SELECT m.member_name, l.loan_date
FROM members AS m
JOIN loans AS l
  ON m.member_id = l.member_id
WHERE m.city = 'Bengaluru';
~~~

### Exercise 4: Sort joined rows

~~~sql
SELECT m.member_name, l.loan_id, l.loan_date
FROM members AS m
JOIN loans AS l
  ON m.member_id = l.member_id
ORDER BY m.member_name, l.loan_date;
~~~

## Solved coding challenge

Build a reading activity report for member 42, showing the member name beside each matching loan:

~~~sql
SELECT m.member_name, l.loan_id, l.loan_date, l.returned_on
FROM members AS m
JOIN loans AS l
  ON m.member_id = l.member_id
WHERE m.member_id = 42
ORDER BY l.loan_date DESC;
~~~

The join connects the two tables, the filter chooses one member, and the sort puts the newest loans first.

| [Previous: Solve a Query Alias Challenge](027-solve-a-query-alias-challenge.md) | [All chapters](./) | [Next: Keep Matching Rows with INNER JOIN](029-keep-matching-rows-with-inner-join.md) |
| --- | :---: | ---: |

## References

- [Table expressions and joins](https://www.postgresql.org/docs/current/queries-table-expressions.html)
