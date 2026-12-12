| [Previous: Use Wildcards to Match Text](023-use-wildcards-to-match-text.md) | [All chapters](./) | [Next: Filter an Inclusive Range with BETWEEN](025-filter-an-inclusive-range-with-between.md) |
| --- | :---: | ---: |

# 024 - Match a List of Values with IN

**Course section:** Searching and matching  
**Prerequisites:** Chapter 023 - Use Wildcards to Match Text  
**Core idea:** `IN` checks whether one value equals any value in a list or query result.

## Replace repeated OR conditions

~~~sql
SELECT title, category
FROM books
WHERE category IN ('History', 'Science', 'Nature');
~~~

The query returns a book when its category matches any listed value. This is shorter than several equality conditions connected by `OR`.

## Match numeric identifiers

~~~sql
SELECT member_id, member_name
FROM members
WHERE member_id IN (12, 42, 57);
~~~

The list can contain numbers, text, or other comparable values. Each item should be compatible with the column's data type.

## Exclude a list

Use `NOT IN` to reject values in the list:

~~~sql
SELECT title, category
FROM books
WHERE category NOT IN ('History', 'Science');
~~~

If the list contains `NULL`, the result of `NOT IN` can be unknown for values not otherwise matched. Avoid nulls in exclusion lists or handle null behavior explicitly.

## Match a subquery result

`IN` can also compare a value with the results of a subquery:

~~~sql
SELECT member_name
FROM members
WHERE member_id IN (
    SELECT member_id
    FROM loans
);
~~~

This finds members whose identifiers appear in the loans table. Every returned value must be comparable with `member_id`.

## Solved review

1. **What does `IN` test?** Whether a value matches at least one item in its list or subquery result.
2. **When is `IN` helpful?** When several alternatives compare the same column with equality.
3. **What should you watch for in a `NOT IN` list?** A null value can make comparisons unknown.

## Solved exercises

### Exercise 1: Find books from three categories

~~~sql
SELECT title, category
FROM books
WHERE category IN ('History', 'Science', 'Nature');
~~~

### Exercise 2: Find selected members

~~~sql
SELECT member_id, member_name
FROM members
WHERE member_id IN (42, 43, 44);
~~~

### Exercise 3: Exclude two cities

~~~sql
SELECT member_name, city
FROM members
WHERE city NOT IN ('Pune', 'Mysuru');
~~~

### Exercise 4: Find members who have at least one loan

~~~sql
SELECT member_id, member_name
FROM members
WHERE member_id IN (
    SELECT member_id
    FROM loans
);
~~~

## Solved coding challenge

List available books from the Nature, History, or Science categories and sort the titles:

~~~sql
SELECT title, category, available_copies
FROM books
WHERE category IN ('Nature', 'History', 'Science')
  AND available_copies > 0
ORDER BY title;
~~~

The list checks category membership, while `AND` adds the stock requirement.

| [Previous: Use Wildcards to Match Text](023-use-wildcards-to-match-text.md) | [All chapters](./) | [Next: Filter an Inclusive Range with BETWEEN](025-filter-an-inclusive-range-with-between.md) |
| --- | :---: | ---: |

## References

- [IN predicate](https://www.postgresql.org/docs/current/functions-comparisons.html)
