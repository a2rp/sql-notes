| [Previous: Use SQL Operators Correctly](./047-use-sql-operators-correctly.md) | [All chapters](./) | [Next: Remove a Database Safely](./049-remove-a-database-safely.md) |
| --- | :---: | ---: |

# 048 - Create a Database for a Learning Project

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 047 - Use SQL Operators Correctly  
**Core idea:** CREATE DATABASE creates a named database, but exact permissions and syntax depend on the database system.

## Create a database

~~~sql
CREATE DATABASE learning_library;
~~~

This is a common form in MySQL, PostgreSQL, and SQL Server. The account generally needs permission to create databases. Database names may have product-specific rules.

## Select or connect to it

In MySQL, choose the database for subsequent statements with:

~~~sql
USE learning_library;
~~~

In PostgreSQL, applications and command-line tools usually connect to a database rather than switching with USE. SQL Server supports USE in a session. The exact workflow depends on your client and server.

## Avoid duplicate creation failures

Some systems support `IF NOT EXISTS`:

~~~sql
CREATE DATABASE IF NOT EXISTS learning_library;
~~~

Support and syntax vary. In SQL Server, database existence checks are often written with system catalog queries and conditional T-SQL. Do not assume this clause is portable.

## Pick a useful name

Use a clear name that describes the data, such as `book_club` or `training_records`. Avoid spaces and reserved words unless you are prepared to quote identifiers using your database's rules.

## Common mistakes

- Running a database-level command without sufficient privileges.
- Assuming CREATE DATABASE syntax is identical in every product.
- Creating a database on a shared or production server without checking the target.
- Naming it after a reserved keyword or with confusing capitalization.

## Solved review questions

1. **What does CREATE DATABASE do?** It asks the server to create a new database.
2. **Does every account have permission?** No, database creation usually requires an appropriate privilege.
3. **Does USE work everywhere?** No. Connection and database-selection workflows differ.
4. **Is IF NOT EXISTS universal?** No, check the selected database's syntax.

## Solved exercises

### Exercise 1 - Create a training database

~~~sql
CREATE DATABASE training_records;
~~~

This creates a database named `training_records` where supported.

### Exercise 2 - Choose a descriptive database name

A small book catalog can use:

~~~sql
CREATE DATABASE community_library;
~~~

The name communicates the data's purpose.

### Exercise 3 - Select the database in MySQL

~~~sql
USE community_library;
~~~

Subsequent MySQL statements in that session target this database.

### Exercise 4 - Avoid duplicate creation

Where supported, use:

~~~sql
CREATE DATABASE IF NOT EXISTS community_library;
~~~

For products without this syntax, use the documented catalog-checking approach.

## Solved coding challenge - Prepare a practice database

For a MySQL session, create and select a database for a classroom inventory:

~~~sql
CREATE DATABASE IF NOT EXISTS classroom_inventory;
USE classroom_inventory;
~~~

The conditional avoids an error if the database already exists in systems that support the clause. Confirm the server and account before running database-level DDL.

## Further practice

Choose a database name for a music collection. Identify which database product you will use and how its client connects to the new database.

| [Previous: Use SQL Operators Correctly](./047-use-sql-operators-correctly.md) | [All chapters](./) | [Next: Remove a Database Safely](./049-remove-a-database-safely.md) |
| --- | :---: | ---: |

## References

- [CREATE DATABASE](https://www.postgresql.org/docs/current/sql-createdatabase.html)
