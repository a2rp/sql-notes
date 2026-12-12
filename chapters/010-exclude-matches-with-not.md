| [Previous: Match Either Condition with OR](009-match-either-condition-with-or.md) | [All chapters](./) | [Next: Add Rows with INSERT](011-add-rows-with-insert.md) |
| --- | :---: | ---: |

# 010 - Exclude Matches with NOT

**Course section:** Filtering data  
**Prerequisites:** Chapter 009 - Match Either Condition with OR  
**Core idea:** `NOT` reverses a condition so the query keeps rows that do not satisfy it.

## Negate a comparison

~~~sql
SELECT title, category
FROM books
WHERE NOT category = 'History';
~~~

This returns rows whose category comparison is not true. The more familiar not-equal operator expresses the same idea for a non-null value:

~~~sql
SELECT title, category
FROM books
WHERE category <> 'History';
~~~

`<>` is standard SQL. Some database systems also accept `!=`.

## Negate a group

Parentheses help show which full expression is being reversed:

~~~sql
SELECT title, category, available_copies
FROM books
WHERE NOT (category = 'History' OR available_copies = 0);
~~~

This excludes History books and books with zero available copies. De Morgan's law gives an equivalent condition:

~~~sql
SELECT title, category, available_copies
FROM books
WHERE category <> 'History'
  AND available_copies <> 0;
~~~

Both conditions must hold in the second form.

## NOT with membership checks

`NOT IN` excludes values in a list:

~~~sql
SELECT member_name, city
FROM members
WHERE city NOT IN ('Pune', 'Bengaluru');
~~~

Be careful when a list or subquery contains `NULL`. SQL uses an unknown state for comparisons with missing values, so `NOT IN` can produce surprising results. Learn null checks before using it with uncertain data.

## Missing values need special handling

`NOT column = value` does not include rows where `column` is `NULL`. Use `IS NULL` or `IS NOT NULL` to test missing values. The next chapter on null values explores this carefully.

## Solved review

1. **What does `NOT` do to a condition?** Reverses its true and false result for known values.
2. **Which operator means not equal in standard SQL?** `<>`.
3. **Why use parentheses around a combined expression?** To make clear which entire condition is being negated.
4. **Does `NOT condition` automatically include missing values?** No. `NULL` comparisons evaluate as unknown.

## Solved exercises

### Exercise 1: Exclude History books

~~~sql
SELECT title
FROM books
WHERE category <> 'History';
~~~

### Exercise 2: Exclude two cities

~~~sql
SELECT member_name, city
FROM members
WHERE city NOT IN ('Pune', 'Bengaluru');
~~~

### Exercise 3: Find nonzero stock

~~~sql
SELECT title, available_copies
FROM books
WHERE NOT available_copies = 0;
~~~

### Exercise 4: Exclude both conditions together

Find books that are neither History books nor out of stock:

~~~sql
SELECT title, category, available_copies
FROM books
WHERE NOT (category = 'History' OR available_copies = 0);
~~~

## Solved coding challenge

Prepare a list of books outside the History and Science categories, then sort by title:

~~~sql
SELECT title, category
FROM books
WHERE category NOT IN ('History', 'Science')
ORDER BY title;
~~~

This excludes rows whose category matches either listed value. If category may be missing and those rows should be included, add an explicit `OR category IS NULL` condition.

| [Previous: Match Either Condition with OR](009-match-either-condition-with-or.md) | [All chapters](./) | [Next: Add Rows with INSERT](011-add-rows-with-insert.md) |
| --- | :---: | ---: |

## References

- [Logical operators](https://www.postgresql.org/docs/current/functions-logical.html)
