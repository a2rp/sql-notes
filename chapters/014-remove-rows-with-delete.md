| [Previous: Change Rows with UPDATE](013-change-rows-with-update.md) | [All chapters](./) | [Next: Limit Query Results](015-limit-query-results.md) |
| --- | :---: | ---: |

# 014 - Remove Rows with DELETE

**Course section:** Changing data  
**Prerequisites:** Chapter 013 - Change Rows with UPDATE  
**Core idea:** `DELETE FROM` removes matching rows but leaves the table itself in place.

## Delete a particular row

~~~sql
DELETE FROM books
WHERE book_id = 302;
~~~

The condition identifies which book row to remove. A database may also reject the delete if related rows depend on it.

## Delete a group of matching rows

~~~sql
DELETE FROM loans
WHERE returned_on < '2025-01-01';
~~~

This removes every loan row before the date. Check the matching set first:

~~~sql
SELECT loan_id, member_id, returned_on
FROM loans
WHERE returned_on < '2025-01-01';
~~~

## Omitting WHERE removes every row

~~~sql
DELETE FROM loans;
~~~

This removes all rows from `loans` while preserving its table structure. Do not run a broad delete unless that is the explicit goal and you have a safe recovery plan.

`DROP TABLE loans` is different: it removes the table definition as well as its data. Database tools may offer transactions, backups, or other recovery controls.

## Use a precise condition

Prefer a primary key for a single-row delete:

~~~sql
DELETE FROM members
WHERE member_id = 45;
~~~

If the condition can match many rows, inspect it with `SELECT` before deleting.

## Solved review

1. **What does `DELETE FROM books WHERE book_id = 302` remove?** The matching book row.
2. **Does `DELETE` remove the table structure?** No.
3. **What does `DELETE FROM table` do without a filter?** Removes all rows from that table.
4. **How should you preview a deletion?** Run a `SELECT` with the same condition.

## Solved exercises

### Exercise 1: Delete member 44

~~~sql
DELETE FROM members
WHERE member_id = 44;
~~~

### Exercise 2: Delete one returned loan

~~~sql
DELETE FROM loans
WHERE loan_id = 9001;
~~~

### Exercise 3: Preview books with no copies

~~~sql
SELECT book_id, title
FROM books
WHERE available_copies = 0;
~~~

Use that same condition only if the listed books are the intended rows to remove.

### Exercise 4: Keep the table but clear its rows

~~~sql
DELETE FROM temporary_import;
~~~

This removes every row from the named table. Use only for a disposable staging table after confirming that it is the right table.

## Solved coding challenge

Remove expired returned loans from before 2025 after previewing them:

~~~sql
SELECT loan_id, returned_on
FROM loans
WHERE returned_on < '2025-01-01';

DELETE FROM loans
WHERE returned_on < '2025-01-01';
~~~

The `SELECT` lets you inspect the affected rows before the delete. Practice destructive statements only with data you can restore.

| [Previous: Change Rows with UPDATE](013-change-rows-with-update.md) | [All chapters](./) | [Next: Limit Query Results](015-limit-query-results.md) |
| --- | :---: | ---: |

## References

- [DELETE](https://www.postgresql.org/docs/current/sql-delete.html)
