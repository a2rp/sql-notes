| [Previous: Use the SQL Learning Quick Reference](./074-use-the-sql-learning-quick-reference.md) | [All chapters](./) | [Next: Find Common and Different Query Rows](076-find-common-and-different-query-rows.md) |
| --- | :---: | ---: |

# 075 - Practice SQL with Complete Examples

**Course section:** SQL types and reference  
**Prerequisites:** Chapter 074 - Use the SQL Learning Quick Reference  
**Core idea:** Complete examples combine schema, queries, constraints, and safe application practices into small workflows.

## Example schema

The following statements create a small reading-club database. Generated identifier syntax differs by product; this version uses generic integer primary keys so it can be adapted.

~~~sql
CREATE TABLE members (
    member_id INTEGER PRIMARY KEY,
    member_name VARCHAR(120) NOT NULL,
    email VARCHAR(254) NOT NULL UNIQUE,
    joined_on DATE NOT NULL
);

CREATE TABLE books (
    book_id INTEGER PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    author VARCHAR(120) NOT NULL,
    published_year INTEGER CHECK (published_year >= 1450)
);

CREATE TABLE reading_sessions (
    session_id INTEGER PRIMARY KEY,
    member_id INTEGER NOT NULL,
    book_id INTEGER NOT NULL,
    session_date DATE NOT NULL,
    pages_read INTEGER NOT NULL CHECK (pages_read > 0),
    FOREIGN KEY (member_id) REFERENCES members(member_id),
    FOREIGN KEY (book_id) REFERENCES books(book_id)
);
~~~

The schema uses keys, required values, uniqueness, checks, and relationships.

## Add sample records

~~~sql
INSERT INTO members (member_id, member_name, email, joined_on)
VALUES
    (1, 'Mira Das', 'mira@example.test', '2026-01-10'),
    (2, 'Kabir Shah', 'kabir@example.test', '2026-01-12');

INSERT INTO books (book_id, title, author, published_year)
VALUES
    (10, 'The Quiet Map', 'A. Sen', 2020),
    (11, 'Small Data Stories', 'R. Iyer', 2022);
~~~

The referenced members and books must exist before inserting reading sessions.

## Insert related activity

~~~sql
INSERT INTO reading_sessions
    (session_id, member_id, book_id, session_date, pages_read)
VALUES
    (100, 1, 10, '2026-02-01', 24),
    (101, 1, 11, '2026-02-03', 18),
    (102, 2, 10, '2026-02-04', 30);
~~~

Each session points to an existing member and book. Dates should be bound as parameters in application code.

## Build a detail report

~~~sql
SELECT m.member_name, b.title, s.session_date, s.pages_read
FROM reading_sessions AS s
JOIN members AS m ON m.member_id = s.member_id
JOIN books AS b ON b.book_id = s.book_id
ORDER BY s.session_date, m.member_name;
~~~

The joins combine related values into readable rows.

## Build a summary report

~~~sql
SELECT m.member_id, m.member_name,
       COUNT(*) AS sessions,
       SUM(s.pages_read) AS total_pages
FROM members AS m
JOIN reading_sessions AS s ON s.member_id = m.member_id
GROUP BY m.member_id, m.member_name
HAVING SUM(s.pages_read) >= 20
ORDER BY total_pages DESC;
~~~

The result summarizes members with at least twenty pages recorded.

## Find members without sessions

~~~sql
SELECT m.member_id, m.member_name
FROM members AS m
WHERE NOT EXISTS (
    SELECT 1
    FROM reading_sessions AS s
    WHERE s.member_id = m.member_id
);
~~~

This is useful for identifying members who have not logged any reading activity.

## Common mistakes

- Inserting a child row before its referenced parent.
- Using a date string where the application should bind a typed parameter.
- Forgetting a grouping column in a summary.
- Deleting parent data without checking child dependencies.
- Copying generated-key syntax without adapting it to the database.

## Solved review questions

1. **Why create parent tables first?** Child foreign keys depend on their referenced rows and keys.
2. **What combines session and member details?** A JOIN on member_id.
3. **How do you find members without sessions?** Use a correlated NOT EXISTS condition.
4. **How is total reading calculated?** SUM(pages_read) grouped by member.
5. **Why use parameters in application queries?** To keep user-supplied data separate from SQL syntax.

## Solved exercises

### Exercise 1 - Find sessions for one member

~~~sql
SELECT session_date, pages_read
FROM reading_sessions
WHERE member_id = 1
ORDER BY session_date;
~~~

The result lists that member's sessions in date order.

### Exercise 2 - Count sessions by book

~~~sql
SELECT b.book_id, b.title, COUNT(s.session_id) AS session_count
FROM books AS b
LEFT JOIN reading_sessions AS s ON s.book_id = b.book_id
GROUP BY b.book_id, b.title
ORDER BY session_count DESC, b.title;
~~~

LEFT JOIN keeps books that have no sessions; COUNT of the nullable child key returns zero for those books.

### Exercise 3 - Find a date range

~~~sql
SELECT session_id, member_id, session_date
FROM reading_sessions
WHERE session_date >= '2026-02-01'
  AND session_date < '2026-03-01';
~~~

This finds sessions during February 2026.

### Exercise 4 - Add a new book

~~~sql
INSERT INTO books (book_id, title, author, published_year)
VALUES (12, 'Patterns for Practice', 'N. Rao', 2024);
~~~

The statement supplies required values and satisfies the year check.

## Solved coding challenge - Report each member's recent reading total

~~~sql
SELECT m.member_id, m.member_name,
       COALESCE(SUM(s.pages_read), 0) AS pages_read
FROM members AS m
LEFT JOIN reading_sessions AS s
  ON s.member_id = m.member_id
 AND s.session_date >= '2026-02-01'
 AND s.session_date < '2026-03-01'
GROUP BY m.member_id, m.member_name
ORDER BY pages_read DESC, m.member_name;
~~~

The LEFT JOIN keeps members with no sessions in the month. COALESCE displays zero for their missing aggregate. The date range is half-open so all February dates are included.

## Course list complete

This completes the current SQL chapter sequence. Continue practicing by changing the sample data, writing your own queries, and checking syntax against your database engine.

| [Previous: Use the SQL Learning Quick Reference](./074-use-the-sql-learning-quick-reference.md) | [All chapters](./) | [Next: Find Common and Different Query Rows](076-find-common-and-different-query-rows.md) |
| --- | :---: | ---: |

## References

- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html)
