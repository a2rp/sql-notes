| [Previous: Create Reusable Read-Only Views](./064-create-reusable-read-only-views.md) | [All chapters](./) | [Next: Use Parameters Instead of SQL String Building](./066-use-parameters-instead-of-sql-string-building.md) |
| --- | :---: | ---: |

# 065 - Understand SQL Injection Risks

**Course section:** Secure database access  
**Prerequisites:** Chapter 064 - Create Reusable Read-Only Views  
**Core idea:** SQL injection occurs when untrusted input is treated as part of SQL code instead of data.

## How unsafe string building fails

Vulnerable pseudocode:

~~~text
sql = "SELECT user_id FROM users WHERE username = '" + input + "'"
~~~

If the application inserts raw user text into the SQL statement, quotes or operators in that input can change the query structure. The risk is not limited to login forms. Search, filters, reports, and administrative tools can all be affected.

Never use string concatenation to place untrusted input into SQL.

## A safe parameterized shape

~~~sql
SELECT user_id
FROM users
WHERE username = ?;
~~~

The placeholder is bound separately to a value by the database driver. Placeholder syntax varies: some drivers use question marks, others use named markers or numbered parameters. The principle remains the same: SQL code and user data travel separately.

## What parameterization protects

Parameters are for values. They cannot usually stand in for table names, column names, or sort directions. For those choices, map user selections to a fixed allowlist of known identifiers rather than concatenating arbitrary input.

## Use least privilege

The application account should have only the permissions it needs. A read-only screen should not connect with an account that can drop databases. Parameterization prevents injection through values; least privilege reduces impact if another flaw exists.

## Errors and secrets

Do not show raw database errors, connection strings, or credentials to users. Log useful diagnostic detail securely, and return a safe application message.

## Common mistakes

- Escaping quotes manually instead of using parameters.
- Parameterizing values but concatenating untrusted identifiers.
- Using a highly privileged database account in an application.
- Believing input validation alone replaces parameterization.
- Revealing SQL errors or credentials in a response.

## Solved review questions

1. **What is SQL injection?** Untrusted input changes the meaning or structure of an SQL statement.
2. **What is the primary defense for values?** Parameterized queries or prepared statements.
3. **Can a placeholder safely represent a column name?** Usually not; allowlist identifiers and construct only trusted SQL structure.
4. **Why use least privilege?** It limits what an attacker can do if a weakness is exploited.

## Solved exercises

### Exercise 1 - Spot the unsafe pattern

~~~text
"SELECT * FROM products WHERE name = '" + userInput + "'"
~~~

It concatenates untrusted text into SQL and is vulnerable.

### Exercise 2 - Rewrite with a placeholder

~~~sql
SELECT product_id, product_name
FROM products
WHERE product_name = ?;
~~~

Bind the supplied product name through the driver.

### Exercise 3 - Secure a sort choice

Do not concatenate arbitrary `sortColumn`. Map accepted choices, such as `name` and `created`, to fixed SQL identifiers, then bind all filter values.

### Exercise 4 - Reduce account permissions

A page that only displays catalog records should use an account with only the required SELECT permissions, rather than database owner privileges.

## Solved coding challenge - Protect a product lookup

Node.js style with a MySQL driver that supports placeholders:

~~~js
const [rows] = await connection.execute(
    "SELECT product_id, product_name FROM products WHERE product_id = ?",
    [productId],
);
~~~

The driver binds productId as data instead of letting it modify SQL syntax. Use the exact API and placeholder format documented for your installed driver.

## Further practice

Review a query in your own application. Identify every user-controlled value and verify that each is parameterized or selected from a strict allowlist.

| [Previous: Create Reusable Read-Only Views](./064-create-reusable-read-only-views.md) | [All chapters](./) | [Next: Use Parameters Instead of SQL String Building](./066-use-parameters-instead-of-sql-string-building.md) |
| --- | :---: | ---: |

## References

- [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
