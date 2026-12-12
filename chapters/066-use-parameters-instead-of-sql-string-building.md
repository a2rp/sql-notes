| [Previous: Understand SQL Injection Risks](./065-understand-sql-injection-risks.md) | [All chapters](./) | [Next: Prepare Statements for Repeated Queries](./067-prepare-statements-for-repeated-queries.md) |
| --- | :---: | ---: |

# 066 - Use Parameters Instead of SQL String Building

**Course section:** Secure database access  
**Prerequisites:** Chapter 065 - Understand SQL Injection Risks  
**Core idea:** A parameterized query keeps SQL syntax separate from values supplied by a user or application.

## Write SQL with placeholders

~~~sql
SELECT customer_id, customer_name
FROM customers
WHERE email = ?;
~~~

The question mark represents one value for drivers that use positional question-mark placeholders. Other drivers use names such as `:email` or numbered markers such as `$1`.

## Bind values with the driver

Node.js example with a PostgreSQL-style client:

~~~js
const result = await client.query(
    "SELECT customer_id, customer_name FROM customers WHERE email = $1",
    [email],
);
~~~

Node.js example with a MySQL driver using question marks:

~~~js
const [rows] = await connection.execute(
    "SELECT customer_id, customer_name FROM customers WHERE email = ?",
    [email],
);
~~~

Use the driver's parameter API. Do not replace the placeholder yourself with string operations.

## Parameterize every value

~~~sql
SELECT order_id, order_date, total
FROM orders
WHERE customer_id = ?
  AND order_date >= ?
  AND order_date < ?;
~~~

Bind the customer identifier and both date boundaries as separate values.

## Identifiers need an allowlist

Parameters represent values, not SQL grammar. This usually does not work:

~~~sql
SELECT * FROM products ORDER BY ?;
~~~

Instead, map a limited user choice to a trusted identifier:

~~~js
const sortColumns = {
    name: "product_name",
    price: "price",
};
const sortColumn = sortColumns[requestedSort] ?? "product_name";
const sql = `SELECT product_id, product_name, price FROM products ORDER BY ${sortColumn}`;
~~~

Only the preselected allowlist value enters the SQL text. Continue binding all actual data values.

## Common mistakes

- Concatenating one value while parameterizing the rest.
- Assuming the placeholder is quoted like a string literal.
- Using a parameter for a table or column identifier.
- Building an allowlist from unsanitized user text.
- Depending on validation instead of binding.

## Solved review questions

1. **What does parameterization separate?** SQL code from runtime values.
2. **Are placeholder markers identical in all drivers?** No.
3. **Can a value parameter sort by a dynamic column?** Usually not; allowlist trusted identifiers.
4. **Should a parameter be wrapped in SQL quotes?** No, let the driver bind its typed value.

## Solved exercises

### Exercise 1 - Parameterize an email search

~~~sql
SELECT customer_id
FROM customers
WHERE email = ?;
~~~

Bind the email as one value.

### Exercise 2 - Parameterize a range

~~~sql
SELECT order_id
FROM orders
WHERE total >= ?
  AND total <= ?;
~~~

Bind the lower and upper values in the order the driver expects.

### Exercise 3 - Parameterize an INSERT

~~~sql
INSERT INTO feedback (name, message)
VALUES (?, ?);
~~~

Bind both fields separately.

### Exercise 4 - Handle a dynamic sort

Allow only known sort options such as `name` and `price`, map them to fixed column identifiers, and bind all filter values.

## Solved coding challenge - Search orders safely

~~~js
const result = await client.query(
    "SELECT order_id, total FROM orders WHERE customer_id = $1 AND total >= $2 ORDER BY order_id",
    [customerId, minimumTotal],
);
~~~

The driver receives both runtime values separately. This PostgreSQL-style example uses numbered placeholders; change it to match the installed database driver.

## Further practice

Add a parameterized status filter and a safe allowlisted sort option to a report query. Check the driver's documentation for its exact API.

| [Previous: Understand SQL Injection Risks](./065-understand-sql-injection-risks.md) | [All chapters](./) | [Next: Prepare Statements for Repeated Queries](./067-prepare-statements-for-repeated-queries.md) |
| --- | :---: | ---: |

## References

- [PostgreSQL parameterized queries](https://www.postgresql.org/docs/current/libpq-exec.html)
