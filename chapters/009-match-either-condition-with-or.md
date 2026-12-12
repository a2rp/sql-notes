| [Previous: Combine Conditions with AND](008-combine-conditions-with-and.md) | [All chapters](./) | [Next: Exclude Matches with NOT](010-exclude-matches-with-not.md) |
| --- | :---: | ---: |

# 009 - Match Either Condition with OR

**Course section:** Filtering data  
**Prerequisites:** Chapter 008 - Combine Conditions with AND  
**Core idea:** `OR` keeps a row when at least one joined condition is true.

## Match one of two values

~~~sql
SELECT title, category
FROM books
WHERE category = 'History'
   OR category = 'Science';
~~~

The query includes books from either category. If a row somehow satisfies both conditions, it still appears once in the result.

## Combine OR with AND

Use parentheses so the database groups the intended alternatives:

~~~sql
SELECT title, category, available_copies
FROM books
WHERE available_copies > 0
  AND (category = 'History' OR category = 'Science');
~~~

This means that a book must be available and must belong to one of the two categories. Without parentheses, operators follow SQL precedence rules, which can surprise readers.

## Check alternatives across columns

~~~sql
SELECT member_id, member_name, city
FROM members
WHERE city = 'Pune'
   OR city = 'Bengaluru';
~~~

The same idea can be expressed with `IN`, which will be introduced later:

~~~sql
SELECT member_id, member_name, city
FROM members
WHERE city IN ('Pune', 'Bengaluru');
~~~

## A false alternative does not remove a true match

Suppose the condition is `city = 'Pune' OR member_id = 42`. A row is included if either statement is true. This is different from `AND`, which requires both to be true.

## Solved review

1. **How many `OR` conditions must be true for inclusion?** At least one.
2. **When should parentheses be added?** When combining alternatives with other conditions, to make the intended grouping explicit.
3. **Does OR mean both conditions must match?** No. That is the role of `AND`.

## Solved exercises

### Exercise 1: Find books in either category

~~~sql
SELECT title
FROM books
WHERE category = 'History'
   OR category = 'Science';
~~~

### Exercise 2: Find members from two cities

~~~sql
SELECT member_name, city
FROM members
WHERE city = 'Pune'
   OR city = 'Bengaluru';
~~~

### Exercise 3: Find low stock or a specific title

~~~sql
SELECT title, available_copies
FROM books
WHERE available_copies < 2
   OR title = 'Small Garden Atlas';
~~~

### Exercise 4: Keep only available books from either category

~~~sql
SELECT title, category
FROM books
WHERE available_copies > 0
  AND (category = 'History' OR category = 'Science');
~~~

## Solved coding challenge

List members from Bengaluru or Pune whose identifier is greater than 20:

~~~sql
SELECT member_id, member_name, city
FROM members
WHERE (city = 'Bengaluru' OR city = 'Pune')
  AND member_id > 20;
~~~

The city alternatives are grouped together. The identifier condition applies to both.

| [Previous: Combine Conditions with AND](008-combine-conditions-with-and.md) | [All chapters](./) | [Next: Exclude Matches with NOT](010-exclude-matches-with-not.md) |
| --- | :---: | ---: |

## References

- [Logical operators](https://www.postgresql.org/docs/current/functions-logical.html)
