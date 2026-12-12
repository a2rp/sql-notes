| [Previous: Read MySQL Syntax Examples](./071-read-mysql-syntax-examples.md) | [All chapters](./) | [Next: Read Microsoft Access SQL Examples](./073-read-microsoft-access-sql-examples.md) |
| --- | :---: | ---: |

# 072 - Read SQL Server Syntax Examples

**Course section:** SQL types and reference  
**Prerequisites:** Chapter 071 - Read MySQL Syntax Examples  
**Core idea:** SQL Server uses Transact-SQL, which extends SQL with product-specific types, functions, variables, and administrative commands.

## Create a table with an identity key

~~~sql
CREATE TABLE dbo.Products (
    ProductId INT IDENTITY(1, 1) PRIMARY KEY,
    ProductName NVARCHAR(150) NOT NULL,
    Price DECIMAL(10, 2) NOT NULL,
    CreatedAt DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME()
);
~~~

IDENTITY generates values. NVARCHAR stores Unicode text. DATETIME2 supports date-time precision. These are SQL Server types and features.

## Use TOP to limit rows

~~~sql
SELECT TOP (10) ProductId, ProductName, Price
FROM dbo.Products
ORDER BY Price DESC;
~~~

TOP is SQL Server syntax. Include ORDER BY when the selected rows need a predictable ranking.

## Variables and parameters

T-SQL variables use an at sign:

~~~sql
DECLARE @MinimumPrice DECIMAL(10, 2) = 10.00;

SELECT ProductName, Price
FROM dbo.Products
WHERE Price >= @MinimumPrice;
~~~

Stored procedures use typed parameters. Application code should bind parameters through its SQL Server driver rather than concatenating values.

## Product-specific functions and commands

SQL Server has functions such as ISNULL and administrative statements such as BACKUP DATABASE. Equivalent tasks in other database products use different syntax and tools.

## Common mistakes

- Assuming TOP, IDENTITY, or NVARCHAR is portable SQL.
- Confusing a T-SQL variable with an application parameter.
- Omitting ordering when TOP must return a particular set.
- Running schema or backup commands with insufficient permissions.

## Solved review questions

1. **What is Transact-SQL?** Microsoft's SQL Server dialect with SQL plus product-specific features.
2. **What does IDENTITY do?** Generates values for a column.
3. **How do you limit rows in a SQL Server query?** TOP or supported OFFSET/FETCH syntax.
4. **Why use ORDER BY with TOP?** To define which rows rank first.

## Solved exercises

### Exercise 1 - Select the five lowest priced products

~~~sql
SELECT TOP (5) ProductName, Price
FROM dbo.Products
ORDER BY Price ASC;
~~~

ORDER BY defines which five products are selected.

### Exercise 2 - Use a SQL Server date-time type

~~~sql
DECLARE @StartedAt DATETIME2 = SYSUTCDATETIME();
SELECT @StartedAt AS started_at;
~~~

This records a UTC date-time value in SQL Server.

### Exercise 3 - Use a variable in a filter

~~~sql
DECLARE @CategoryId INT = 3;

SELECT ProductId, ProductName
FROM dbo.Products
WHERE CategoryId = @CategoryId;
~~~

The T-SQL variable holds the filter value.

### Exercise 4 - Recognize a backup statement

~~~sql
BACKUP DATABASE LearningStore
TO DISK = 'D:\backups\LearningStore.bak';
~~~

This is SQL Server-specific and requires service-account access to the destination.

## Solved coding challenge - Return recent high-value orders

~~~sql
DECLARE @MinimumTotal DECIMAL(10, 2) = 100.00;

SELECT TOP (20) OrderId, CustomerId, OrderDate, Total
FROM dbo.Orders
WHERE Total >= @MinimumTotal
ORDER BY OrderDate DESC;
~~~

The query uses a typed T-SQL variable, filters qualifying totals, and returns the twenty newest orders.

## Further practice

Translate a LIMIT query into SQL Server syntax. Preserve the intended ordering and test it against your target SQL Server version.

| [Previous: Read MySQL Syntax Examples](./071-read-mysql-syntax-examples.md) | [All chapters](./) | [Next: Read Microsoft Access SQL Examples](./073-read-microsoft-access-sql-examples.md) |
| --- | :---: | ---: |

## References

- [Transact-SQL reference](https://learn.microsoft.com/en-us/sql/t-sql/language-reference)
