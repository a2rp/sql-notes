| [Previous: Exclude Matches with NOT](010-exclude-matches-with-not.md) | [All chapters](./) | [Next: Understand Missing Values with NULL](012-understand-missing-values-with-null.md) |
| --- | :---: | ---: |

# 011 - Add Rows with INSERT

**Course section:** Changing data  
**Prerequisites:** Chapter 010 - Exclude Matches with NOT  
**Core idea:** `INSERT INTO` adds one or more records to a table.

## Name the columns and values

The clearest insert lists the target columns and provides values in the same order:

~~~sql
INSERT INTO books (book_id, title, author, category, available_copies)
VALUES (301, 'Small Garden Atlas', 'Mira Sen', 'Nature', 4);
~~~

The first value goes into `book_id`, the next into `title`, and so on. Text values use single quotes. Numeric values are written as numbers.

## Leave columns out when allowed

If a column has a default or permits `NULL`, it can sometimes be omitted:

~~~sql
INSERT INTO members (member_id, member_name, city)
VALUES (42, 'Noah Iyer', 'Bengaluru');
~~~

The database supplies a default or a missing value for omitted columns where the table definition permits it. Required columns still need values.

## Insert several rows

Many database systems support several value groups in one statement:

~~~sql
INSERT INTO branches (branch_id, branch_name, city)
VALUES
    (1, 'Riverbend Library', 'Bengaluru'),
    (2, 'Hillview Reading Room', 'Pune');
~~~

Multi-row insert syntax is widely supported, but check the target database and import tool for details.

## Check the inserted data

Use a query to verify the row:

~~~sql
SELECT book_id, title, available_copies
FROM books
WHERE book_id = 301;
~~~

A successful statement means the database accepted the insert. It is still good practice to check the expected record, especially when importing a batch.

## Common mistakes

- Giving a different number of values than columns.
- Putting values in the wrong column order.
- Forgetting quotes around text values.
- Reusing a primary key that must be unique.
- Omitting a required value with no default.

## Solved review

1. **What does `INSERT INTO` do?** Adds new row data to a table.
2. **Why name columns?** The value-to-column mapping is explicit and safer to read.
3. **How are text values commonly written?** With single quotes.
4. **What can happen if a primary key is reused?** The database can reject the insert because the key must be unique.

## Solved exercises

### Exercise 1: Add a book

~~~sql
INSERT INTO books (book_id, title, author, category, available_copies)
VALUES (302, 'Cloud Atlas for Beginners', 'Arun Das', 'Science', 6);
~~~

### Exercise 2: Add a member

~~~sql
INSERT INTO members (member_id, member_name, email, city)
VALUES (43, 'Tara Bose', 'tara@example.test', 'Pune');
~~~

### Exercise 3: Add a branch

~~~sql
INSERT INTO branches (branch_id, branch_name, city)
VALUES (3, 'Lake Road Library', 'Mysuru');
~~~

### Exercise 4: Verify the new branch

~~~sql
SELECT branch_name, city
FROM branches
WHERE branch_id = 3;
~~~

## Solved coding challenge

Add two workshops for branch 1 and then read back the new rows:

~~~sql
INSERT INTO workshops (workshop_id, title, seat_limit)
VALUES
    (10, 'SQL for Readers', 16),
    (11, 'Data Tables Lab', 12);

SELECT workshop_id, title, seat_limit
FROM workshops
WHERE workshop_id IN (10, 11);
~~~

Each value group supplies an identifier, title, and limit in the listed column order.

| [Previous: Exclude Matches with NOT](010-exclude-matches-with-not.md) | [All chapters](./) | [Next: Understand Missing Values with NULL](012-understand-missing-values-with-null.md) |
| --- | :---: | ---: |

## References

- [INSERT](https://www.postgresql.org/docs/current/sql-insert.html)
