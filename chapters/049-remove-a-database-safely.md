| [Previous: Create a Database for a Learning Project](./048-create-a-database.md) | [All chapters](./) | [Next: Back Up a Database](./050-back-up-a-database.md) |
| --- | :---: | ---: |

# 049 - Remove a Database Safely

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 048 - Create a Database for a Learning Project  
**Core idea:** DROP DATABASE removes a database and its contained objects. Treat it as destructive and verify the target before execution.

## Understand the effect first

~~~sql
DROP DATABASE practice_archive;
~~~

This removes the database named `practice_archive`. Tables, views, and data inside it may be permanently lost unless a separate backup exists. The command is not a way to clear only one table.

## Use conditional syntax only when supported

Some systems support:

~~~sql
DROP DATABASE IF EXISTS practice_archive;
~~~

This avoids an error if the name is absent, but syntax differs between database products. It does not make the action safe: if the named database exists, it is still dropped.

## Verify the target

Before a destructive command:

1. Confirm the server, environment, and database name.
2. Check that the database is not needed by an application or another person.
3. Make and verify a backup if the data matters.
4. Use a least-privileged account and an intentional change process.

## Database-specific restrictions

A server may refuse to drop a database while sessions are connected or while it is in use. SQL Server and other products offer product-specific ways to manage connections. Learn and test those procedures separately rather than copying commands blindly.

## Common mistakes

- Confusing DROP DATABASE with DROP TABLE.
- Running against the wrong server or environment.
- Assuming IF EXISTS protects the data.
- Dropping a database before checking backups and dependencies.

## Solved review questions

1. **What does DROP DATABASE remove?** The database and its contained objects and data.
2. **Does IF EXISTS prevent deletion?** No, it only makes the command conditional on existence.
3. **What should be checked before dropping?** Correct server and name, dependencies, authorization, and backup status.
4. **How is dropping one table different?** DROP TABLE removes a specific table, not the whole database.

## Solved exercises

### Exercise 1 - Identify the effect

~~~sql
DROP DATABASE demo_store;
~~~

This requests removal of the entire `demo_store` database, not merely its products table.

### Exercise 2 - Explain conditional drop

~~~sql
DROP DATABASE IF EXISTS old_practice;
~~~

Where supported, it does nothing if `old_practice` is absent and removes it if present.

### Exercise 3 - Choose a safer action for one table

If only the temporary table should be removed, the target command is:

~~~sql
DROP TABLE temporary_import;
~~~

Confirm the exact table and any dependencies first.

### Exercise 4 - Build a pre-drop checklist

A safe checklist is: confirm environment and database name, confirm ownership and dependencies, verify a restorable backup, then run the approved command.

## Solved coding challenge - Write a guarded cleanup statement

For a disposable local MySQL learning database, the conditional form is:

~~~sql
DROP DATABASE IF EXISTS sql_sandbox;
~~~

This remains destructive when the database exists. Use it only after confirming the connection points to your local sandbox and its contents can be discarded.

## Further practice

Write down a backup and verification plan before removing a sample database. State exactly how you would confirm that the backup can be restored.

| [Previous: Create a Database for a Learning Project](./048-create-a-database.md) | [All chapters](./) | [Next: Back Up a Database](./050-back-up-a-database.md) |
| --- | :---: | ---: |

## References

- [DROP DATABASE](https://www.postgresql.org/docs/current/sql-dropdatabase.html)
