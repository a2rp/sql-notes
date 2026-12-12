| [Previous: Create a Table from Query Results](./041-create-table-from-query-results.md) | [All chapters](./) | [Next: Return Categories with CASE](./043-return-categories-with-case.md) |
| --- | :---: | ---: |

# 042 - Insert Query Results into an Existing Table

**Course section:** Creating and shaping data  
**Prerequisites:** Chapter 041 - Create a Table from Query Results  
**Core idea:** INSERT INTO ... SELECT copies rows returned by a query into a table that already exists.

## Insert selected rows

~~~sql
INSERT INTO archived_orders (order_id, customer_id, order_date, total)
SELECT order_id, customer_id, order_date, total
FROM orders
WHERE order_date < '2025-01-01';
~~~

The destination table must already exist. The SELECT result provides the values for each inserted row.

## Match destination columns explicitly

Write the destination column list. Then return the same number of values in the same order:

~~~sql
INSERT INTO newsletter_contacts (email, display_name)
SELECT email_address, full_name
FROM customers
WHERE wants_newsletter = 1;
~~~

Source and destination column names may differ. Their values must fit the destination types and constraints.

## Transform while copying

~~~sql
INSERT INTO product_labels (product_id, label, current_price)
SELECT product_id, product_name, price
FROM products
WHERE is_visible = 1;
~~~

The SELECT can filter, calculate, join, or aggregate rows before inserting. Check that the result does not violate unique keys or required fields.

## Avoid accidental repeated inserts

Running the same statement twice may insert rows twice. Use a suitable NOT EXISTS check or a database constraint when the destination should contain each business key once:

~~~sql
INSERT INTO mailing_list (email)
SELECT c.email
FROM customers AS c
WHERE c.email IS NOT NULL
  AND NOT EXISTS (
      SELECT 1
      FROM mailing_list AS m
      WHERE m.email = c.email
  );
~~~

A unique constraint is still the strongest protection against duplicates when the data model requires uniqueness.

## SELECT INTO versus INSERT INTO SELECT

- SELECT INTO creates a new table in supported dialects.
- INSERT INTO ... SELECT adds rows to an existing table.
- Both use a query to produce values, but their destination requirements differ.

## Common mistakes

- Destination column count differs from SELECT output count.
- Column order does not match the destination list.
- Source values violate destination nullability, uniqueness, or type requirements.
- Re-running a batch inserts duplicates.
- Omitting the destination column list and relying on table order.

## Solved review questions

1. **Must the destination already exist?** Yes.
2. **Why list destination columns?** To make the mapping explicit and resilient to table column order.
3. **Can the SELECT filter rows?** Yes.
4. **How can duplicate insertion be prevented?** Use a unique constraint and, where appropriate, a NOT EXISTS filter.

## Solved exercises

### Exercise 1 - Copy eligible learners

~~~sql
INSERT INTO course_enrollments (learner_id, course_id)
SELECT learner_id, 7
FROM learners
WHERE placement_score >= 70;
~~~

Each qualifying learner is enrolled in course 7.

### Exercise 2 - Copy current inventory

~~~sql
INSERT INTO inventory_snapshot (product_id, quantity)
SELECT product_id, quantity
FROM inventory
WHERE warehouse_id = 2;
~~~

Rows from one warehouse are inserted into the existing snapshot table.

### Exercise 3 - Insert a grouped result

~~~sql
INSERT INTO monthly_sales_summary (month_start, sales_total)
SELECT month_start, SUM(amount)
FROM sales
GROUP BY month_start;
~~~

The destination receives one row per month. Its columns must accept the selected values.

### Exercise 4 - Skip existing email addresses

~~~sql
INSERT INTO mailing_list (email)
SELECT c.email
FROM customers AS c
WHERE c.email IS NOT NULL
  AND NOT EXISTS (
      SELECT 1 FROM mailing_list AS m
      WHERE m.email = c.email
  );
~~~

The query excludes addresses already in the destination.

## Solved coding challenge - Copy overdue invoices for review

~~~sql
INSERT INTO invoice_review_queue (invoice_id, customer_id, due_date, balance)
SELECT invoice_id, customer_id, due_date, balance
FROM invoices
WHERE status = 'open'
  AND due_date < CURRENT_DATE;
~~~

This inserts open overdue invoices into the existing review queue. Date functions vary by database, so adjust CURRENT_DATE if your SQL dialect uses another expression.

## Further practice

Write an INSERT ... SELECT that transfers inactive user accounts to an existing archive table, mapping only the columns the archive needs.

| [Previous: Create a Table from Query Results](./041-create-table-from-query-results.md) | [All chapters](./) | [Next: Return Categories with CASE](./043-return-categories-with-case.md) |
| --- | :---: | ---: |

## References

- [INSERT](https://www.postgresql.org/docs/current/sql-insert.html)
