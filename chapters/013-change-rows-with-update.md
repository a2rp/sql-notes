| [Previous: Understand Missing Values with NULL](012-understand-missing-values-with-null.md) | [All chapters](./) | [Next: Remove Rows with DELETE](014-remove-rows-with-delete.md) |
| --- | :---: | ---: |

# 013 - Change Rows with UPDATE

**Course section:** Changing data  
**Prerequisites:** Chapter 012 - Understand Missing Values with NULL  
**Core idea:** `UPDATE` changes columns in rows that match its `WHERE` condition.

## Change one row

~~~sql
UPDATE books
SET available_copies = 5
WHERE book_id = 301;
~~~

`SET` names the column and new value. `WHERE` identifies which row to change. A unique key is often the clearest target for a one-row update.

## Change more than one column

~~~sql
UPDATE members
SET city = 'Mysuru', email = 'tara@example.test'
WHERE member_id = 43;
~~~

Separate assignments with commas. The same matching rows receive both changes.

## Use an expression based on the old value

~~~sql
UPDATE books
SET available_copies = available_copies + 1
WHERE book_id = 301;
~~~

This increments the current value rather than replacing it with a fixed number.

## Filter a group of rows

~~~sql
UPDATE books
SET category = 'Reference'
WHERE category = 'Reference Shelf';
~~~

This updates every matching row. Before changing a group, run the same condition in a `SELECT` to inspect which rows will match.

~~~sql
SELECT book_id, title, category
FROM books
WHERE category = 'Reference Shelf';
~~~

## Treat WHERE as essential

An `UPDATE` without `WHERE` changes every row:

~~~sql
UPDATE books
SET category = 'Reference';
~~~

Use a database transaction and a backup for important data changes. Transaction commands and behavior vary across systems.

## Solved review

1. **What does `SET` specify?** The column assignments for matching rows.
2. **What limits the rows changed?** The `WHERE` condition.
3. **What happens when `WHERE` is omitted?** Every row is updated.
4. **How can you preview the target rows?** Run a `SELECT` using the same `WHERE` condition.

## Solved exercises

### Exercise 1: Update one member's city

~~~sql
UPDATE members
SET city = 'Pune'
WHERE member_id = 42;
~~~

### Exercise 2: Add one copy to a book

~~~sql
UPDATE books
SET available_copies = available_copies + 1
WHERE book_id = 302;
~~~

### Exercise 3: Fill a missing email

~~~sql
UPDATE members
SET email = 'ira@example.test'
WHERE member_id = 45
  AND email IS NULL;
~~~

The extra condition avoids replacing an email that is already present.

### Exercise 4: Preview before updating

Rows to review:

~~~sql
SELECT book_id, title, available_copies
FROM books
WHERE available_copies = 0;
~~~

If those are the intended rows, update them:

~~~sql
UPDATE books
SET available_copies = 1
WHERE available_copies = 0;
~~~

## Solved coding challenge

For member 44, set the city to Bengaluru and fill the missing email only if it is still unknown:

~~~sql
UPDATE members
SET city = 'Bengaluru', email = 'dev@example.test'
WHERE member_id = 44
  AND email IS NULL;
~~~

Because of the final condition, this update only affects member 44 if their email is still null. Run a `SELECT` with the same filter first when practicing on persistent data.

| [Previous: Understand Missing Values with NULL](012-understand-missing-values-with-null.md) | [All chapters](./) | [Next: Remove Rows with DELETE](014-remove-rows-with-delete.md) |
| --- | :---: | ---: |

## References

- [UPDATE](https://www.postgresql.org/docs/current/sql-update.html)
