| [Previous: Search Text with LIKE](022-search-text-with-like.md) | [All chapters](./) | [Next: Match a List of Values with IN](024-match-a-list-of-values-with-in.md) |
| --- | :---: | ---: |

# 023 - Use Wildcards to Match Text

**Course section:** Searching and matching  
**Prerequisites:** Chapter 022 - Search Text with LIKE  
**Core idea:** Wildcards make a `LIKE` pattern match a range of text values instead of one exact string.

## Percent matches a sequence

In common SQL `LIKE` syntax, `%` represents zero or more characters:

~~~sql
SELECT title
FROM books
WHERE title LIKE 'The%';
~~~

The pattern can match `The`, `The River`, or `The Long Road`. A trailing percent finds a prefix, a leading percent finds a suffix, and percent signs on both sides find a substring.

~~~sql
SELECT title
FROM books
WHERE title LIKE '%Guide%';
~~~

## Underscore matches one character

`_` stands for exactly one character in common SQL pattern syntax:

~~~sql
SELECT member_name
FROM members
WHERE member_name LIKE 'A_i%';
~~~

This needs one character between `A` and `i`, followed by any number of characters. To match two characters at that position, use two underscores.

~~~sql
SELECT member_name
FROM members
WHERE member_name LIKE 'A__i%';
~~~

## SQL Server bracket patterns

SQL Server supports bracket expressions such as `[ABC]` for one listed character and `[A-F]` for a range:

~~~sql
SELECT title
FROM books
WHERE title LIKE '[AB]%' ;
~~~

This example is specific to SQL Server pattern syntax. Other databases may use different features or require a regular expression. Do not assume bracket patterns are portable.

## Wildcards are pattern symbols

The symbol `%` in a pattern is not automatically a literal percent sign. SQL systems provide escaping rules, often through an `ESCAPE` clause. The details vary, so check the chosen database when searching for literal wildcard characters.

## Match behavior can vary

Case sensitivity, accent handling, and character ordering can depend on collation. Test patterns with representative data rather than assuming every server treats text identically.

## Solved review

1. **What does `%` represent?** Zero or more characters.
2. **What does `_` represent?** Exactly one character in common SQL patterns.
3. **Are SQL Server bracket patterns portable?** No. They are product-specific syntax.
4. **What can affect case matching?** The database and the selected collation.

## Solved exercises

### Exercise 1: Find every title beginning with `River`

~~~sql
SELECT title
FROM books
WHERE title LIKE 'River%';
~~~

### Exercise 2: Find titles ending in `Atlas`

~~~sql
SELECT title
FROM books
WHERE title LIKE '%Atlas';
~~~

### Exercise 3: Find a four-letter name beginning with `M`

~~~sql
SELECT member_name
FROM members
WHERE member_name LIKE 'M___';
~~~

The pattern contains `M` and three one-character wildcards.

### Exercise 4: Match a title beginning with A or B in SQL Server

~~~sql
SELECT title
FROM books
WHERE title LIKE '[AB]%';
~~~

This syntax is for SQL Server. A portable alternative may need multiple `LIKE` comparisons connected with `OR`.

## Solved coding challenge

Find titles that contain `Map` and end with `Guide`:

~~~sql
SELECT title
FROM books
WHERE title LIKE '%Map%'
  AND title LIKE '%Guide';
~~~

Both patterns must match. If your database uses case-sensitive matching, adjust the data or use its documented case-insensitive search feature.

| [Previous: Search Text with LIKE](022-search-text-with-like.md) | [All chapters](./) | [Next: Match a List of Values with IN](024-match-a-list-of-values-with-in.md) |
| --- | :---: | ---: |

## References

- [Pattern matching](https://www.postgresql.org/docs/current/functions-matching.html)
