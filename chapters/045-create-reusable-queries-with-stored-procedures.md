| [Previous: Replace NULL Results with Defaults](./044-replace-null-results-with-defaults.md) | [All chapters](./) | [Next: Write Clear SQL Comments](./046-write-clear-sql-comments.md) |
| --- | :---: | ---: |

# 045 - Create Reusable Queries with Stored Procedures

**Course section:** Reusable database operations  
**Prerequisites:** Chapter 044 - Replace NULL Results with Defaults  
**Core idea:** A stored procedure saves SQL statements in the database so they can be called repeatedly, often with input parameters.

## Why use a stored procedure?

A procedure can package a useful operation behind a named database object. It may accept parameters, run one or more statements, and return result sets or output values. Syntax and capabilities differ across database products.

## SQL Server example

~~~sql
CREATE PROCEDURE GetOrdersForCustomer
    @CustomerId INT
AS
BEGIN
    SET NOCOUNT ON;

    SELECT order_id, order_date, total
    FROM orders
    WHERE customer_id = @CustomerId
    ORDER BY order_date DESC;
END;
~~~

Call it with:

~~~sql
EXEC GetOrdersForCustomer @CustomerId = 42;
~~~

The parameter keeps the customer value separate from the query text. Use parameters instead of concatenating user input into SQL strings.

## MySQL example

~~~sql
CREATE PROCEDURE GetOrdersForCustomer(IN p_customer_id INT)
BEGIN
    SELECT order_id, order_date, total
    FROM orders
    WHERE customer_id = p_customer_id
    ORDER BY order_date DESC;
END;
~~~

A MySQL command-line client often needs a temporary delimiter while defining a procedure body that contains semicolons:

~~~sql
DELIMITER //
CREATE PROCEDURE GetOrdersForCustomer(IN p_customer_id INT)
BEGIN
    SELECT order_id, order_date, total
    FROM orders
    WHERE customer_id = p_customer_id;
END//
DELIMITER ;
~~~

DELIMITER is a client command, not a portable SQL statement. Procedure creation and call syntax vary by database.

## Parameters and safety

Use typed parameters for values supplied by an application. Parameterization helps keep data separate from executable SQL and is a core defense against injection. Database permissions should also grant callers only the access they need.

## Common mistakes

- Assuming procedure syntax is identical across database products.
- Confusing a client delimiter command with SQL syntax.
- Building dynamic SQL by concatenating untrusted text.
- Forgetting to grant required execution permission.
- Expecting a procedure to return the same kind of value as a scalar function.

## Solved review questions

1. **What is a stored procedure?** A named database routine containing one or more statements.
2. **How can it receive input?** Through parameters defined by the database-specific syntax.
3. **Is DELIMITER standard SQL?** No. It is a command used by some clients, such as the MySQL command-line client.
4. **Why use parameters?** They separate input data from SQL code and help prevent injection.

## Solved exercises

### Exercise 1 - Create a lookup procedure in SQL Server

~~~sql
CREATE PROCEDURE GetProduct
    @ProductId INT
AS
BEGIN
    SELECT product_id, product_name, price
    FROM products
    WHERE product_id = @ProductId;
END;
~~~

Call it with `EXEC GetProduct @ProductId = 8;`.

### Exercise 2 - Add a status parameter

~~~sql
CREATE PROCEDURE GetOrdersByStatus
    @Status VARCHAR(20)
AS
BEGIN
    SELECT order_id, customer_id, order_date
    FROM orders
    WHERE status = @Status;
END;
~~~

The status is supplied as a typed parameter.

### Exercise 3 - Understand the MySQL input marker

In `GetOrdersForCustomer(IN p_customer_id INT)`, IN means the caller passes a value into the procedure. OUT and INOUT support other parameter directions in MySQL, with their own syntax.

### Exercise 4 - Improve an unsafe call

Do not build SQL like `"SELECT ... WHERE customer_id = " + userInput`. Call a parameterized procedure or prepared statement and pass the user value as data.

## Solved coding challenge - Create a date-range report procedure

SQL Server version:

~~~sql
CREATE PROCEDURE GetOrdersInDateRange
    @StartDate DATE,
    @EndDate DATE
AS
BEGIN
    SET NOCOUNT ON;

    SELECT order_id, customer_id, order_date, total
    FROM orders
    WHERE order_date >= @StartDate
      AND order_date < @EndDate
    ORDER BY order_date;
END;
~~~

Call it with explicit dates. The end date is exclusive, making the range suitable for adjacent reporting periods. Adjust parameter and date syntax for the target database.

## Further practice

Design a read-only procedure that returns a customer's open invoices. Decide which values should be parameters and what permissions a reporting user needs.

| [Previous: Replace NULL Results with Defaults](./044-replace-null-results-with-defaults.md) | [All chapters](./) | [Next: Write Clear SQL Comments](./046-write-clear-sql-comments.md) |
| --- | :---: | ---: |

## References

- [CREATE PROCEDURE](https://www.postgresql.org/docs/current/sql-createprocedure.html)
