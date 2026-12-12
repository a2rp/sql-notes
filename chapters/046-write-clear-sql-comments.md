| [Previous: Create Reusable Queries with Stored Procedures](./045-create-reusable-queries-with-stored-procedures.md) | [All chapters](./) | [Next: Use SQL Operators Correctly](./047-use-sql-operators-correctly.md) |
| --- | :---: | ---: |

# 046 - Write Clear SQL Comments

**Course section:** Writing and maintaining SQL  
**Prerequisites:** Chapter 045 - Create Reusable Queries with Stored Procedures  
**Core idea:** Comments explain SQL to people and are ignored when the database parses a statement.

## Single-line comments

Two hyphens begin a single-line comment in widely used SQL dialects:

~~~sql
-- Return active accounts for the monthly report
SELECT account_id, account_name
FROM accounts
WHERE status = 'active';
~~~

The comment continues to the end of that line.

## Block comments

Use slash-star and star-slash for a block comment:

~~~sql
/*
  This report includes only completed orders.
  The date range uses an exclusive end boundary.
*/
SELECT order_id, order_date, total
FROM orders
WHERE status = 'completed';
~~~

Block comments can span lines. Support for nested comments varies, so avoid relying on nested comment behavior.

## MySQL hash comments

MySQL also accepts `#` as a line comment marker in many contexts:

~~~sql
# Show the newest five entries
SELECT entry_id, created_at
FROM activity_log
ORDER BY created_at DESC
LIMIT 5;
~~~

This form is not portable across all SQL databases. Prefer `--` for broadly readable SQL, while remembering that exact comment rules can vary slightly by product.

## Write comments that add useful context

Helpful comments explain why a non-obvious choice exists, a business rule, or a limitation. They should not merely repeat the SQL:

~~~sql
-- Exclude the current day because today's imports are not complete yet
SELECT batch_id, imported_at
FROM import_batches
WHERE imported_at < CURRENT_DATE;
~~~

If the query changes, update or remove comments that are no longer true.

## Temporarily disable code with care

A comment can hide a SQL fragment while troubleshooting:

~~~sql
SELECT product_id, product_name
-- , internal_cost
FROM products;
~~~

Do not leave confusing commented-out code in maintained queries. Version control is a better place to keep old versions.

## Common mistakes

- Expecting comment text to execute.
- Using a dialect-specific comment marker in a different database.
- Writing comments that contradict the current query.
- Hiding sensitive data in comments. Comments may be committed and shared.
- Depending on nested block comment support.

## Solved review questions

1. **What starts a common SQL line comment?** Two hyphens, `--`.
2. **What marks a block comment?** `/*` starts it and `*/` ends it.
3. **Is MySQL # syntax portable?** No, use the common hyphen marker for broader portability.
4. **What makes a useful comment?** It explains intent or a non-obvious decision that code alone does not show.

## Solved exercises

### Exercise 1 - Comment a report purpose

~~~sql
-- Count orders that have completed payment
SELECT COUNT(*) AS paid_order_count
FROM orders
WHERE payment_status = 'paid';
~~~

The comment states the report's intent.

### Exercise 2 - Add a block explanation

~~~sql
/*
  Keep only published articles.
  Draft and archived records are intentionally excluded.
*/
SELECT article_id, title
FROM articles
WHERE status = 'published';
~~~

The block explains why the filter is present.

### Exercise 3 - Identify the dialect-specific marker

~~~sql
# This is a MySQL-style line comment
SELECT 1;
~~~

This marker is associated with MySQL and should not be assumed to work in every database.

### Exercise 4 - Improve a redundant comment

Weak: `-- Select all columns from users` above `SELECT * FROM users;`.

Better:

~~~sql
-- Use this small sample to inspect recently created accounts during import checks
SELECT user_id, created_at
FROM users
WHERE created_at >= '2026-01-01';
~~~

The better comment explains a purpose rather than narrating obvious syntax.

## Solved coding challenge - Document a retention query

~~~sql
-- Keep events from the last 90 days for the operational dashboard
SELECT event_id, event_type, occurred_at
FROM events
WHERE occurred_at >= CURRENT_DATE - INTERVAL '90' DAY;
~~~

The comment explains the retention window and consumer. Interval syntax varies by database, so adjust it to the chosen system.

## Further practice

Review one of your own queries. Add a short comment only where it explains a business rule, an unusual boundary, or a deliberate tradeoff.

| [Previous: Create Reusable Queries with Stored Procedures](./045-create-reusable-queries-with-stored-procedures.md) | [All chapters](./) | [Next: Use SQL Operators Correctly](./047-use-sql-operators-correctly.md) |
| --- | :---: | ---: |

## References

- [SQL lexical structure and comments](https://www.postgresql.org/docs/current/sql-syntax-lexical.html)
