| [Previous: Calculate Average Values with AVG](021-calculate-average-values-with-avg.md) | [All chapters](./) | [Next: Use Wildcards to Match Text](023-use-wildcards-to-match-text.md) |
| --- | :---: | ---: |

# 022 - Search Text with LIKE

**Course section:** Searching and matching  
**Prerequisites:** Chapter 021 - Calculate Average Values with AVG  
**Core idea:** `LIKE` compares text against a pattern that can include wildcard characters.

## Find an exact pattern

~~~sql
SELECT title
FROM books
WHERE title LIKE 'Small Garden Atlas';
~~~

Without wildcard characters, this pattern behaves like an exact text match in many systems. Case sensitivity and collation rules vary.

## Begin, end, or contain text

The percent wildcard `%` stands for zero or more characters:

~~~sql
SELECT title
FROM books
WHERE title LIKE 'Cloud%';
~~~

This finds titles beginning with `Cloud`. A pattern ending in `%` can find a prefix; one beginning with `%` can find a suffix; `%word%` can find the text anywhere.

~~~sql
SELECT member_name
FROM members
WHERE member_name LIKE '%Iyer%';
~~~

## Match one character

The underscore wildcard `_` stands for one character in common SQL pattern syntax:

~~~sql
SELECT member_name
FROM members
WHERE member_name LIKE 'T_ra%';
~~~

This pattern needs one character at the underscore position, then `ra`, followed by any sequence.

## NOT LIKE

Negate the pattern match to exclude matching values:

~~~sql
SELECT title
FROM books
WHERE title NOT LIKE 'Cloud%';
~~~

Rows with a null title do not match this condition because comparisons with null are unknown.

## Solved review

1. **What does `%` match?** Zero or more characters.
2. **What does `_` match in common SQL pattern syntax?** One character.
3. **What does `NOT LIKE 'Cloud%'` exclude?** Values matching a pattern that starts with `Cloud`.
4. **Is matching always case-sensitive?** No. It depends on the database and collation.

## Solved exercises

### Exercise 1: Find titles that begin with `Small`

~~~sql
SELECT title
FROM books
WHERE title LIKE 'Small%';
~~~

### Exercise 2: Find email values ending in `.test`

~~~sql
SELECT member_name, email
FROM members
WHERE email LIKE '%.test';
~~~

### Exercise 3: Find names containing `an`

~~~sql
SELECT member_name
FROM members
WHERE member_name LIKE '%an%';
~~~

### Exercise 4: Find titles that do not begin with `Cloud`

~~~sql
SELECT title
FROM books
WHERE title NOT LIKE 'Cloud%';
~~~

## Solved coding challenge

Find available books whose title contains the word `Atlas`, then list them alphabetically:

~~~sql
SELECT title, available_copies
FROM books
WHERE title LIKE '%Atlas%'
  AND available_copies > 0
ORDER BY title;
~~~

The pattern can match text before and after `Atlas`, while the second condition removes out-of-stock books.

| [Previous: Calculate Average Values with AVG](021-calculate-average-values-with-avg.md) | [All chapters](./) | [Next: Use Wildcards to Match Text](023-use-wildcards-to-match-text.md) |
| --- | :---: | ---: |

## References

- [Pattern matching](https://www.postgresql.org/docs/current/functions-matching.html)
