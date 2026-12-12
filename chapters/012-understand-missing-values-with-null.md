| [Previous: Add Rows with INSERT](011-add-rows-with-insert.md) | [All chapters](./) | [Next: Change Rows with UPDATE](013-change-rows-with-update.md) |
| --- | :---: | ---: |

# 012 - Understand Missing Values with NULL

**Course section:** Changing and checking data  
**Prerequisites:** Chapter 011 - Add Rows with INSERT  
**Core idea:** `NULL` represents an unknown or absent value and must be tested with `IS NULL` or `IS NOT NULL`.

## NULL is not zero or an empty string

`NULL` means a value is missing, unknown, or not supplied. It is different from numeric zero and from empty text:

| value | possible meaning |
| --- | --- |
| `NULL` | No known email address was recorded |
| `0` | A measured count is zero |
| `''` | A text value exists but has no characters |

The right interpretation depends on the application.

## Test for a missing value

Do not compare with `= NULL`. Use `IS NULL`:

~~~sql
SELECT member_id, member_name
FROM members
WHERE email IS NULL;
~~~

To find rows that have a value, use `IS NOT NULL`:

~~~sql
SELECT member_id, member_name, email
FROM members
WHERE email IS NOT NULL;
~~~

## Why equality does not work

SQL comparisons with `NULL` result in unknown rather than true or false. For example, `email = NULL` is not a reliable way to find missing email values. Use the special null predicate instead.

This also affects negation. `NOT (email = 'x@example.test')` does not include a row whose email is null because the comparison is unknown.

## Insert an unknown value

If a column allows missing values, a row can be inserted with the SQL keyword `NULL`:

~~~sql
INSERT INTO members (member_id, member_name, email, city)
VALUES (44, 'Dev Rao', NULL, 'Pune');
~~~

Do not put quotes around the keyword. `'NULL'` is four letters of text, not a missing value.

## Solved review

1. **Is `NULL` the same as zero?** No. Zero is a known numeric value.
2. **How do you find missing emails?** `WHERE email IS NULL`.
3. **Why is `email = NULL` incorrect?** Comparisons with null evaluate to unknown.
4. **What is the difference between `NULL` and `'NULL'`?** The first means missing data; the second is text.

## Solved exercises

### Exercise 1: Find books without an assigned category

~~~sql
SELECT title
FROM books
WHERE category IS NULL;
~~~

### Exercise 2: Find members with an email address

~~~sql
SELECT member_name, email
FROM members
WHERE email IS NOT NULL;
~~~

### Exercise 3: Insert a member whose email is unknown

~~~sql
INSERT INTO members (member_id, member_name, email, city)
VALUES (45, 'Ira Nair', NULL, 'Mysuru');
~~~

### Exercise 4: Repair a null comparison

Incorrect:

~~~sql
SELECT title FROM books WHERE category = NULL;
~~~

Correct:

~~~sql
SELECT title FROM books WHERE category IS NULL;
~~~

## Solved coding challenge

List books that have a category and at least one available copy:

~~~sql
SELECT title, category, available_copies
FROM books
WHERE category IS NOT NULL
  AND available_copies > 0;
~~~

The null predicate checks that a category is present. The numeric comparison independently checks stock.

| [Previous: Add Rows with INSERT](011-add-rows-with-insert.md) | [All chapters](./) | [Next: Change Rows with UPDATE](013-change-rows-with-update.md) |
| --- | :---: | ---: |

## References

- [NULL values](https://www.postgresql.org/docs/current/functions-comparison.html)
