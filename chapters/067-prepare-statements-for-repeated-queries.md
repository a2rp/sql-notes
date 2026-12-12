| [Previous: Use Parameters Instead of SQL String Building](./066-use-parameters-instead-of-sql-string-building.md) | [All chapters](./) | [Next: Connect an Application to a Hosted Database](./068-connect-to-a-hosted-database.md) |
| --- | :---: | ---: |

# 067 - Prepare Statements for Repeated Queries

**Course section:** Secure database access  
**Prerequisites:** Chapter 066 - Use Parameters Instead of SQL String Building  
**Core idea:** A prepared statement separates a query template from values and can be reused with different values.

## Prepare a query template

Conceptually, the database or driver receives SQL with placeholders, then values are bound later:

~~~sql
SELECT product_id, product_name
FROM products
WHERE category_id = ?;
~~~

The placeholder is not replaced through text concatenation. The database treats the supplied category as a value.

## Prepare and execute with a driver

Python DB-API example:

~~~python
cursor.execute(
    "SELECT product_id, product_name FROM products WHERE category_id = ?",
    (category_id,)
)
rows = cursor.fetchall()
~~~

The exact placeholder marker and prepare behavior depend on the Python database driver. Some use `%s`, some use `?`, and some provide named parameters. Follow that driver's API.

## Reuse a prepared statement

~~~python
statement = "INSERT INTO scores (learner_id, score) VALUES (?, ?)"
cursor.execute(statement, (11, 92))
cursor.execute(statement, (12, 87))
~~~

One statement shape is executed with different values. Drivers may prepare statements explicitly, cache them, or parameterize execution behind the scenes.

## Security and performance

Prepared statements are a standard defense against injection when values are bound correctly. Reuse can also reduce repeated parsing or planning in some environments, but performance benefits depend on the driver and database. Parameterization is the essential safety property.

## Statements have a lifecycle

In APIs that expose explicit prepare and close calls, close or release statements when finished. Pooled connections and driver-managed statements have their own lifecycle rules.

## Common mistakes

- Formatting values into the statement before execution.
- Passing a scalar where the driver expects a one-item tuple or array.
- Reusing a statement with parameters in the wrong order.
- Assuming every driver uses the same placeholder style.
- Claiming prepared statements guarantee faster execution in all cases.

## Solved review questions

1. **What is prepared?** The SQL template or statement shape.
2. **How are runtime values supplied?** Through the driver's parameter-binding API.
3. **Are placeholders universal?** No.
4. **Do prepared statements always run faster?** No; performance varies, but correct parameter binding remains valuable for safety.

## Solved exercises

### Exercise 1 - Find by ID in Python

~~~python
cursor.execute(
    "SELECT title FROM books WHERE book_id = ?",
    (book_id,)
)
book = cursor.fetchone()
~~~

The ID is bound as a parameter.

### Exercise 2 - Insert a record

~~~python
cursor.execute(
    "INSERT INTO books (title, author) VALUES (?, ?)",
    (title, author)
)
~~~

Both runtime values are passed separately.

### Exercise 3 - Reuse an INSERT template

~~~python
query = "INSERT INTO attendance (learner_id, attended_on) VALUES (?, ?)"
cursor.execute(query, (21, first_day))
cursor.execute(query, (22, second_day))
~~~

The template is reused with different values.

### Exercise 4 - Fix unsafe interpolation

Replace `f"SELECT ... WHERE id = {user_id}"` with a placeholder query and pass `user_id` through the driver's execute parameters.

## Solved coding challenge - Add a parameterized login lookup

~~~python
cursor.execute(
    "SELECT user_id, password_hash FROM users WHERE username = ?",
    (username,)
)
user = cursor.fetchone()
~~~

The username is safely bound. In a real login flow, compare the submitted password using a secure password-hashing library; never store or compare plaintext passwords.

## Further practice

Prepare a repeated update for a batch of records. Bind each record's values and confirm the driver placeholder style before execution.

| [Previous: Use Parameters Instead of SQL String Building](./066-use-parameters-instead-of-sql-string-building.md) | [All chapters](./) | [Next: Connect an Application to a Hosted Database](./068-connect-to-a-hosted-database.md) |
| --- | :---: | ---: |

## References

- [PREPARE](https://www.postgresql.org/docs/current/sql-prepare.html)
