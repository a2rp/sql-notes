| [Previous: Compare SQL Dialects and Choose Portable Patterns](./088-compare-sql-dialects-and-choose-portable-patterns.md) | [All chapters](./) | Course complete |
| --- | :---: | ---: |

# 089 - Build a SQL Capstone and Complete the Final Review

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 088 - Compare SQL Dialects and Choose Portable Patterns  
**Core idea:** Combine schema design, constraints, safe data changes, joins, aggregation, subqueries, window functions, permissions, and performance review in one small database project.

## Capstone: neighborhood book exchange

Build a database for a community book exchange. Members list books, lend copies, and return them. The schema should make identifiers clear, prevent invalid references, and track loans.

## Create the schema

The following uses broadly familiar SQL. Identity syntax and some constraint details vary by database.

~~~sql
CREATE TABLE members (
    member_id INTEGER PRIMARY KEY,
    display_name VARCHAR(100) NOT NULL,
    email VARCHAR(254) NOT NULL UNIQUE,
    joined_on DATE NOT NULL
);

CREATE TABLE books (
    book_id INTEGER PRIMARY KEY,
    owner_id INTEGER NOT NULL,
    title VARCHAR(200) NOT NULL,
    author VARCHAR(150) NOT NULL,
    published_year INTEGER,
    condition_label VARCHAR(20) NOT NULL,
    is_available BOOLEAN NOT NULL,
    CONSTRAINT fk_books_owner
        FOREIGN KEY (owner_id) REFERENCES members (member_id),
    CONSTRAINT ck_books_year
        CHECK (published_year IS NULL OR published_year BETWEEN 1450 AND 2100),
    CONSTRAINT ck_books_condition
        CHECK (condition_label IN ('new', 'good', 'worn'))
);

CREATE TABLE loans (
    loan_id INTEGER PRIMARY KEY,
    book_id INTEGER NOT NULL,
    borrower_id INTEGER NOT NULL,
    loaned_on DATE NOT NULL,
    due_on DATE NOT NULL,
    returned_on DATE,
    CONSTRAINT fk_loans_book
        FOREIGN KEY (book_id) REFERENCES books (book_id),
    CONSTRAINT fk_loans_borrower
        FOREIGN KEY (borrower_id) REFERENCES members (member_id),
    CONSTRAINT ck_loan_dates
        CHECK (due_on >= loaned_on),
    CONSTRAINT ck_return_date
        CHECK (returned_on IS NULL OR returned_on >= loaned_on)
);
~~~

The example uses explicit identifiers to keep the schema readable. In a real database, configure generated identifiers with that product's supported identity feature. A rule allowing only one active loan per book may need a partial unique index or a different design, depending on the database.

## Add sample data

~~~sql
INSERT INTO members (member_id, display_name, email, joined_on)
VALUES
    (1, 'Mina Patel', 'mina@example.test', DATE '2026-01-10'),
    (2, 'Dev Kumar', 'dev@example.test', DATE '2026-01-12'),
    (3, 'Riya Shah', 'riya@example.test', DATE '2026-01-15');

INSERT INTO books
    (book_id, owner_id, title, author, published_year, condition_label, is_available)
VALUES
    (101, 1, 'The Quiet Garden', 'A. Sen', 2018, 'good', FALSE),
    (102, 1, 'Maps for Tomorrow', 'N. Rao', 2021, 'new', TRUE),
    (103, 2, 'Small Data Stories', 'K. Das', 2016, 'worn', TRUE);

INSERT INTO loans
    (loan_id, book_id, borrower_id, loaned_on, due_on, returned_on)
VALUES
    (1001, 101, 2, DATE '2026-02-01', DATE '2026-02-15', NULL);
~~~

Date literal syntax differs. If the database does not accept `DATE 'YYYY-MM-DD'`, use a correctly typed parameter or its documented date literal form.

## Find available books with their owners

~~~sql
SELECT b.book_id, b.title, b.author, m.display_name AS owner
FROM books AS b
JOIN members AS m ON m.member_id = b.owner_id
WHERE b.is_available = TRUE
ORDER BY b.title, b.book_id;
~~~

## Summarize lending activity

Include members with no loans by using a left join:

~~~sql
SELECT m.member_id,
       m.display_name,
       COUNT(l.loan_id) AS loan_count
FROM members AS m
LEFT JOIN loans AS l ON l.borrower_id = m.member_id
GROUP BY m.member_id, m.display_name
ORDER BY loan_count DESC, m.display_name;
~~~

`COUNT(l.loan_id)` returns zero for a member with no matching loan. `COUNT(*)` would count the preserved member row and produce a different result for that case.

## Find currently overdue loans

~~~sql
SELECT l.loan_id,
       b.title,
       m.display_name AS borrower,
       l.due_on
FROM loans AS l
JOIN books AS b ON b.book_id = l.book_id
JOIN members AS m ON m.member_id = l.borrower_id
WHERE l.returned_on IS NULL
  AND l.due_on < CURRENT_DATE
ORDER BY l.due_on, l.loan_id;
~~~

`CURRENT_DATE` and the database session's time zone behavior should be checked for the target system.

## Rank each member's latest loans

~~~sql
SELECT member_id,
       loan_id,
       loaned_on,
       ROW_NUMBER() OVER (
           PARTITION BY borrower_id
           ORDER BY loaned_on DESC, loan_id DESC
       ) AS member_loan_rank
FROM loans;
~~~

To return only the latest loan per borrower, wrap the window query in a common table expression and filter for rank 1.

~~~sql
WITH ranked_loans AS (
    SELECT borrower_id,
           loan_id,
           loaned_on,
           ROW_NUMBER() OVER (
               PARTITION BY borrower_id
               ORDER BY loaned_on DESC, loan_id DESC
           ) AS loan_rank
    FROM loans
)
SELECT borrower_id, loan_id, loaned_on
FROM ranked_loans
WHERE loan_rank = 1;
~~~

## Record a return safely

Use a transaction so the loan and book availability change together. The statements below use common transaction syntax; application code should bind `:loan_id` as a parameter with the syntax supported by its database driver.

~~~sql
BEGIN;

UPDATE loans
SET returned_on = CURRENT_DATE
WHERE loan_id = :loan_id
  AND returned_on IS NULL;

UPDATE books
SET is_available = TRUE
WHERE book_id = (
    SELECT book_id
    FROM loans
    WHERE loan_id = :loan_id
      AND returned_on = CURRENT_DATE
);

COMMIT;
~~~

This illustrative sequence needs application checks: confirm the first update changed exactly one row, and handle the case where the loan was already returned. If any step fails, roll back. A production design may use a stored routine or a transaction that locks the relevant rows to prevent concurrent inconsistencies. Driver placeholder syntax and date behavior vary.

## Add useful indexes and inspect the plan

Possible starting indexes for common lookups:

~~~sql
CREATE INDEX idx_books_owner_title
ON books (owner_id, title);

CREATE INDEX idx_loans_borrower_date
ON loans (borrower_id, loaned_on);
~~~

Indexes should be justified by observed query patterns. Inspect plans using representative data and balance read gains against extra storage and write cost.

## Protect report access

Expose a limited view for a catalog report:

~~~sql
CREATE VIEW available_book_catalog AS
SELECT b.book_id, b.title, b.author, m.display_name AS owner
FROM books AS b
JOIN members AS m ON m.member_id = b.owner_id
WHERE b.is_available = TRUE;
~~~

Grant a reporting role SELECT on this view using the target database's privilege syntax. Do not also grant it direct access to private member fields unless required.

## Solved review questions

1. **Why is `email` marked UNIQUE and NOT NULL?** Each member must have an email in this schema, and no two members may share one.
2. **Why use foreign keys for book owners and loan borrowers?** They prevent references to members that do not exist.
3. **Why use a LEFT JOIN in the lending summary?** It keeps members who have no loans in the result.
4. **Why does the transaction update both the loan and book?** The two related changes should succeed or fail together.
5. **Why bind `loan_id` as a parameter?** Parameter binding keeps data separate from SQL code and prevents unsafe string construction.
6. **Should every table column receive an index?** No. Indexes have storage and write costs and should support measured access patterns.

## Solved exercises

1. **List members who have never borrowed a book.**

~~~sql
SELECT m.member_id, m.display_name
FROM members AS m
LEFT JOIN loans AS l ON l.borrower_id = m.member_id
WHERE l.loan_id IS NULL
ORDER BY m.display_name;
~~~

2. **Count available books per owner, including owners with zero available books.**

~~~sql
SELECT m.member_id,
       m.display_name,
       COUNT(b.book_id) AS available_book_count
FROM members AS m
LEFT JOIN books AS b
    ON b.owner_id = m.member_id
   AND b.is_available = TRUE
GROUP BY m.member_id, m.display_name
ORDER BY m.display_name;
~~~

3. **Find the most borrowed book.**

~~~sql
SELECT b.book_id, b.title, COUNT(l.loan_id) AS loan_count
FROM books AS b
JOIN loans AS l ON l.book_id = b.book_id
GROUP BY b.book_id, b.title
ORDER BY loan_count DESC, b.title
FETCH FIRST 1 ROW ONLY;
~~~

`FETCH FIRST` may need to be replaced by the target database's row-limit syntax.

4. **Add a member safely from an application.** Use an INSERT statement with bound parameters for display name, email, and joined date. Do not concatenate user input into the SQL string. Handle a unique-email violation as a normal validation result.

## Solved coding challenge

Create a report showing each book's total loan count and its most recent loan date, including books that have never been loaned.

~~~sql
SELECT b.book_id,
       b.title,
       COUNT(l.loan_id) AS loan_count,
       MAX(l.loaned_on) AS most_recent_loan
FROM books AS b
LEFT JOIN loans AS l ON l.book_id = b.book_id
GROUP BY b.book_id, b.title
ORDER BY loan_count DESC, b.title;
~~~

The left join preserves never-loaned books, `COUNT(l.loan_id)` gives them a zero count, and `MAX` returns NULL when there is no loan date. The ordering makes the report easy to scan.

## Course completion checklist

- Explain tables, columns, rows, keys, and constraints.
- Write safe queries to select, filter, sort, join, group, and summarize data.
- Change data carefully using INSERT, UPDATE, DELETE, transactions, and parameters.
- Use subqueries, CTEs, set operations, and window functions to answer layered questions.
- Create and review schemas, indexes, views, roles, routines, and migrations.
- Recognize dialect differences and test queries on the database that will run them.
- Make and restore backups, inspect query plans, and protect sensitive access.

| [Previous: Compare SQL Dialects and Choose Portable Patterns](./088-compare-sql-dialects-and-choose-portable-patterns.md) | [All chapters](./) | Course complete |
| --- | :---: | ---: |

## References

- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html)
