| [Previous: Read SQL Server Syntax Examples](./072-read-sql-server-syntax-examples.md) | [All chapters](./) | [Next: Use the SQL Learning Quick Reference](./074-use-the-sql-learning-quick-reference.md) |
| --- | :---: | ---: |

# 073 - Read Microsoft Access SQL Examples

**Course section:** SQL types and reference  
**Prerequisites:** Chapter 072 - Read SQL Server Syntax Examples  
**Core idea:** Microsoft Access uses an SQL dialect connected to its database engine and interface, with syntax and type differences from server databases.

## Create an Access table

Access SQL supports data types such as AUTOINCREMENT, TEXT, LONG, DATETIME, and YESNO, though exact names and limits can depend on the Access version and database engine.

~~~sql
CREATE TABLE Learners (
    LearnerID AUTOINCREMENT PRIMARY KEY,
    LearnerName TEXT(120) NOT NULL,
    IsActive YESNO
);
~~~

Access object names that contain spaces or reserved words may need square brackets, but simple names are easier to maintain.

## Select a limited number of rows

~~~sql
SELECT TOP 5 LearnerID, LearnerName
FROM Learners
ORDER BY LearnerName;
~~~

TOP is supported in Access query syntax. Add ORDER BY to make the selected top rows deterministic.

## Access date literals

Access SQL commonly uses hash marks around date literals:

~~~sql
SELECT AppointmentID, AppointmentDate
FROM Appointments
WHERE AppointmentDate >= #2026-07-01#
  AND AppointmentDate < #2026-08-01#;
~~~

Date interpretation can be affected by regional settings and the Access interface. Prefer parameters for application-supplied dates and verify literals in the target environment.

## Access and server SQL differ

Access can work with local Access databases and can also connect to external data sources. SQL features, data types, functions, and limits depend on the data source and whether a query is native Access SQL or pass-through SQL.

## Common mistakes

- Copying SQL Server IDENTITY syntax into Access.
- Assuming Access types and limits equal MySQL or SQL Server.
- Misreading date literals due to locale settings.
- Using pass-through query syntax as if it were Access SQL.
- Assuming Access is suitable for every multi-user or large-scale workload.

## Solved review questions

1. **What does AUTOINCREMENT represent?** An Access-style generated numeric identifier.
2. **How are Access date literals commonly delimited?** With hash marks.
3. **Is Access SQL identical to SQL Server T-SQL?** No.
4. **Why can pass-through SQL differ?** It is sent to the connected database, which parses its own dialect.

## Solved exercises

### Exercise 1 - Return the first five learners

~~~sql
SELECT TOP 5 LearnerID, LearnerName
FROM Learners
ORDER BY LearnerName;
~~~

The sort defines which five names are first.

### Exercise 2 - Filter a July date range

~~~sql
SELECT AppointmentID
FROM Appointments
WHERE AppointmentDate >= #2026-07-01#
  AND AppointmentDate < #2026-08-01#;
~~~

The exclusive end boundary handles date-time values through July.

### Exercise 3 - Use brackets when needed

~~~sql
SELECT [Order], [Customer Name]
FROM [Customer Orders];
~~~

Brackets allow identifiers with spaces or keyword collisions, though simple identifiers are preferable.

### Exercise 4 - Identify a pass-through query

A pass-through query sends SQL to the external database. Use that server's syntax, not automatically the Access engine's syntax.

## Solved coding challenge - Build an Access event listing

~~~sql
SELECT TOP 10 EventID, EventName, StartsAt
FROM Events
WHERE StartsAt >= #2026-01-01#
ORDER BY StartsAt;
~~~

The query selects upcoming events in order and caps the result. Adjust date values and field names for the actual Access schema.

## Further practice

Take an Access query with TOP and a date literal. Identify which parts belong to Access and what would need changing for another database engine.

| [Previous: Read SQL Server Syntax Examples](./072-read-sql-server-syntax-examples.md) | [All chapters](./) | [Next: Use the SQL Learning Quick Reference](./074-use-the-sql-learning-quick-reference.md) |
| --- | :---: | ---: |

## References

- [Access SQL reference](https://support.microsoft.com/en-us/office/access-sql-basic-concepts-vocabulary-and-syntax-444d0303-cde1-424e-9a74-e8dc3e460671)
