| [Previous: Create a Table with a Clear Schema](./051-create-a-table-with-a-clear-schema.md) | [All chapters](./) | [Next: Change a Table with ALTER TABLE](./053-change-a-table-with-alter-table.md) |
| --- | :---: | ---: |

# 052 - Remove a Table Safely

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 051 - Create a Table with a Clear Schema  
**Core idea:** DROP TABLE removes a table definition and its stored rows. Check dependencies and backups before using it.

## Drop one table

~~~sql
DROP TABLE temporary_import;
~~~

This removes the table and its data. It does not merely clear the rows. The action may fail if other objects depend on the table, or the database may apply product-specific dependency behavior.

## Conditional drop

Some systems support:

~~~sql
DROP TABLE IF EXISTS temporary_import;
~~~

This avoids an error if that table is absent. If it exists, it is still removed. The clause is not a safety confirmation and is not supported identically everywhere.

## Clearing rows is different

To remove rows while keeping the table structure, use DELETE:

~~~sql
DELETE FROM temporary_import;
~~~

Some databases support TRUNCATE TABLE for fast removal of all rows, but its transaction behavior, identity reset, triggers, and foreign-key restrictions vary.

## Handle dependencies intentionally

A table can be referenced by foreign keys, views, procedures, or application code. Do not add CASCADE casually: it may remove dependent objects too. Review the database's dependency behavior and migration process.

## Common mistakes

- Using DROP TABLE when only the rows should be cleared.
- Forgetting that table data is removed along with its definition.
- Assuming IF EXISTS makes the operation harmless.
- Dropping a referenced table without considering foreign keys or views.

## Solved review questions

1. **What does DROP TABLE remove?** The table structure and its stored rows.
2. **How do you remove rows but keep the table?** Use DELETE or a suitable TRUNCATE operation.
3. **Does IF EXISTS prevent data loss?** No.
4. **Why inspect dependencies?** Other tables and database objects may rely on this table.

## Solved exercises

### Exercise 1 - Remove a disposable staging table

~~~sql
DROP TABLE import_stage;
~~~

This removes the staging table and its rows.

### Exercise 2 - Avoid an absent-table error where supported

~~~sql
DROP TABLE IF EXISTS import_stage;
~~~

The table is still dropped if it exists.

### Exercise 3 - Keep the structure but delete all rows

~~~sql
DELETE FROM import_stage;
~~~

The table remains available for future inserts.

### Exercise 4 - Explain the difference

DROP TABLE removes both structure and data. DELETE removes matching rows and leaves the table definition in place.

## Solved coding challenge - Remove a temporary practice table

For a disposable local exercise table, use:

~~~sql
DROP TABLE IF EXISTS practice_results;
~~~

Before running it, confirm the connection is to the intended practice database and that no needed work is stored in the table.

## Further practice

Decide whether a cleanup task should use DELETE, TRUNCATE, or DROP TABLE. State whether it needs to preserve structure, trigger behavior, and identity values.

| [Previous: Create a Table with a Clear Schema](./051-create-a-table-with-a-clear-schema.md) | [All chapters](./) | [Next: Change a Table with ALTER TABLE](./053-change-a-table-with-alter-table.md) |
| --- | :---: | ---: |

## References

- [DROP TABLE](https://www.postgresql.org/docs/current/sql-droptable.html)
