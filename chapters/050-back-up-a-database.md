| [Previous: Remove a Database Safely](./049-remove-a-database-safely.md) | [All chapters](./) | [Next: Create a Table with a Clear Schema](./051-create-a-table-with-a-clear-schema.md) |
| --- | :---: | ---: |

# 050 - Back Up a Database

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 049 - Remove a Database Safely  
**Core idea:** A backup is a separate copy that can help restore data after loss or an unwanted change. Backup commands and reliability depend on the database system.

## Backups are more than a SQL keyword

There is no one portable SQL statement that backs up every database. Database products provide their own tools, commands, and managed backup services. A backup plan should define what is copied, how often, how long it is kept, and how restoration is tested.

## Common tool-based examples

MySQL commonly provides the `mysqldump` utility for logical exports:

~~~text
mysqldump -u app_user -p community_library > community_library.sql
~~~

PostgreSQL commonly provides `pg_dump`:

~~~text
pg_dump -U app_user -d community_library -F c -f community_library.backup
~~~

These are command-line examples, not SQL statements to paste into a query editor. Options and authentication should follow the installed tool's documentation.

## SQL Server backup example

SQL Server supports a T-SQL BACKUP DATABASE statement. A simplified example is:

~~~sql
BACKUP DATABASE CommunityLibrary
TO DISK = 'D:\backups\CommunityLibrary.bak';
~~~

The SQL Server service account must be able to access the destination path. Production backup plans require appropriate storage, retention, encryption, monitoring, and restore testing.

## A backup is useful only if it restores

A successful command does not prove the copy is usable. Verify that the file exists, protect it from unauthorized access, and periodically restore it into a safe test environment.

## Common mistakes

- Assuming one backup command works for all database products.
- Saving the only backup on the same failing device as the database.
- Treating an export as proof of recoverability without testing a restore.
- Exposing credentials in shell history or shared scripts.
- Forgetting permissions, retention, encryption, or recovery objectives.

## Solved review questions

1. **Is backup syntax portable SQL?** No. It is product- and tooling-specific.
2. **What does mysqldump create?** A logical export of a MySQL database or selected objects.
3. **Why test restoration?** To verify the backup can actually recover usable data.
4. **Where should the only backup live?** Not solely on the same device or failure domain as the source.

## Solved exercises

### Exercise 1 - Identify the command type

`pg_dump` is a PostgreSQL command-line utility, not a SELECT statement.

### Exercise 2 - Pick a SQL Server destination

~~~sql
BACKUP DATABASE TrainingRecords
TO DISK = 'D:\backups\TrainingRecords.bak';
~~~

The target directory must exist and be writable by the SQL Server service account.

### Exercise 3 - Improve an unsafe backup plan

One copy on the database server is insufficient. Add a protected off-server copy, a retention schedule, monitoring, and a documented restore test.

### Exercise 4 - Keep secrets out of scripts

Use an approved credential prompt, secret manager, or managed identity supported by the tool. Do not put a live password in a shared command file.

## Solved coding challenge - Define a small learning backup plan

For a local MySQL learning database, export it with:

~~~text
mysqldump -u app_user -p classroom_inventory > classroom_inventory.sql
~~~

Then restore the export into a separate test database using the documented MySQL import workflow and compare expected tables and rows. The password prompt avoids placing a password directly in the command text.

## Further practice

Write down how often a changing project database should be backed up and how you would verify a restore without overwriting the original.

| [Previous: Remove a Database Safely](./049-remove-a-database-safely.md) | [All chapters](./) | [Next: Create a Table with a Clear Schema](./051-create-a-table-with-a-clear-schema.md) |
| --- | :---: | ---: |

## References

- [PostgreSQL backup and restore](https://www.postgresql.org/docs/current/backup.html)
