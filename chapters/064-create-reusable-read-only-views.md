| [Previous: Store and Compare Dates Correctly](./063-store-and-compare-dates-correctly.md) | [All chapters](./) | [Next: Understand SQL Injection Risks](./065-understand-sql-injection-risks.md) |
| --- | :---: | ---: |

# 064 - Create Reusable Read-Only Views

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 063 - Store and Compare Dates Correctly  
**Core idea:** A view is a named query that can simplify repeated reads and expose a controlled set of columns.

## Create a view

~~~sql
CREATE VIEW active_customers AS
SELECT customer_id, customer_name, email
FROM customers
WHERE status = 'active';
~~~

Query the view like a table:

~~~sql
SELECT customer_name, email
FROM active_customers
ORDER BY customer_name;
~~~

A regular view commonly stores the query definition, not a separate copy of the result. Materialized views and indexed views have different behavior and are database-specific.

## Use aliases for a clear interface

~~~sql
CREATE VIEW order_summary AS
SELECT order_id,
       customer_id,
       order_total AS total
FROM orders;
~~~

Give calculated expressions explicit names. A view is an interface for queries, so stable and clear column names help its consumers.

## Replace a view

Many systems support CREATE OR REPLACE VIEW, while SQL Server commonly provides CREATE OR ALTER VIEW in supported versions. Other systems use DROP VIEW followed by CREATE VIEW. Check syntax and dependencies before changing a view.

## Updatability varies

Some simple views can be updated, but views with grouping, aggregates, joins, or calculated columns may not be. Do not assume an INSERT or UPDATE through a view works unless the database documents it.

## Views and permissions

A view can expose selected columns, but security depends on database permissions, ownership rules, and configuration. Grant users access deliberately and test using their account.

## Common mistakes

- Assuming a view is a stored copy of query results.
- Omitting aliases for expressions.
- Expecting every view to be writable.
- Changing a view without checking dependent reports or applications.
- Treating a view as automatic security without reviewing grants.

## Solved review questions

1. **What does a standard view contain?** A named query definition.
2. **How do you query it?** With SELECT as you would query a table.
3. **Can every view be updated?** No.
4. **Does a view automatically secure data?** No; permissions and database behavior must be configured.

## Solved exercises

### Exercise 1 - Create a public catalog view

~~~sql
CREATE VIEW public_products AS
SELECT product_id, product_name, price
FROM products
WHERE is_public = 1;
~~~

The view exposes only selected columns and public rows.

### Exercise 2 - Query the view

~~~sql
SELECT product_name, price
FROM public_products
WHERE price < 50;
~~~

The view can be used as a query source.

### Exercise 3 - Name an aggregate expression

~~~sql
CREATE VIEW department_headcounts AS
SELECT department_id, COUNT(*) AS employee_count
FROM employees
GROUP BY department_id;
~~~

The aggregate output has a clear column name.

### Exercise 4 - Identify an updatability concern

A grouped view with COUNT(*) is a reporting view. Do not assume changing a count in that view can update source employee rows.

## Solved coding challenge - Build an overdue invoice view

~~~sql
CREATE VIEW open_invoice_summary AS
SELECT invoice_id, customer_id, due_date, balance
FROM invoices
WHERE status = 'open';
~~~

Then read overdue records with a SELECT against this view and a date condition. Use the date expression supported by your database.

## Further practice

Create a view that exposes only course title and publication status to a reporting role. Specify the grants required in your database product.

| [Previous: Store and Compare Dates Correctly](./063-store-and-compare-dates-correctly.md) | [All chapters](./) | [Next: Understand SQL Injection Risks](./065-understand-sql-injection-risks.md) |
| --- | :---: | ---: |

## References

- [CREATE VIEW](https://www.postgresql.org/docs/current/sql-createview.html)
