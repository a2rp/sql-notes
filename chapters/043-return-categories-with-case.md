| [Previous: Insert Query Results into an Existing Table](./042-insert-query-results-into-table.md) | [All chapters](./) | [Next: Replace NULL Results with Defaults](./044-replace-null-results-with-defaults.md) |
| --- | :---: | ---: |

# 043 - Return Categories with CASE

**Course section:** Expressions and conditional results  
**Prerequisites:** Chapter 042 - Insert Query Results into an Existing Table  
**Core idea:** CASE evaluates conditions and returns a value for the first matching WHEN branch.

## Searched CASE

Use searched CASE when each branch has a condition:

~~~sql
SELECT product_name,
       price,
       CASE
           WHEN price >= 100 THEN 'Premium'
           WHEN price >= 40 THEN 'Standard'
           ELSE 'Budget'
       END AS price_group
FROM products;
~~~

Conditions are checked from top to bottom. The first true branch supplies the result. Put more specific or higher thresholds first.

## Simple CASE

Simple CASE compares one expression to values:

~~~sql
SELECT status_code,
       CASE status_code
           WHEN 'N' THEN 'New'
           WHEN 'P' THEN 'Processing'
           WHEN 'D' THEN 'Done'
           ELSE 'Unknown'
       END AS status_label
FROM tasks;
~~~

Use this form when comparing one expression for equality. Use searched CASE for ranges and multiple conditions.

## Use CASE in calculations

~~~sql
SELECT order_id,
       CASE
           WHEN total >= 500 THEN total * 0.10
           WHEN total >= 200 THEN total * 0.05
           ELSE 0
       END AS discount
FROM orders;
~~~

Keep the THEN and ELSE results compatible in type. CASE is an expression that returns a value, not a control-flow block that runs separate SQL statements.

## CASE inside an aggregate

~~~sql
SELECT
    SUM(CASE WHEN status = 'paid' THEN amount ELSE 0 END) AS paid_total,
    SUM(CASE WHEN status = 'open' THEN amount ELSE 0 END) AS open_total
FROM invoices;
~~~

Conditional aggregation can calculate several summaries in one query.

## Null and missing ELSE

If no WHEN matches and ELSE is omitted, CASE returns NULL. Add ELSE when an explicit fallback is clearer.

## Common mistakes

- Placing a broad condition before a narrower condition.
- Returning incompatible data types across THEN branches.
- Forgetting END.
- Expecting CASE to execute multiple statements.
- Treating NULL as equal to a value in a simple CASE. Use a searched condition with IS NULL.

## Solved review questions

1. **Which WHEN branch is chosen?** The first condition that evaluates true.
2. **What if no branch matches and there is no ELSE?** The CASE result is NULL.
3. **When is simple CASE useful?** When comparing one expression with several exact values.
4. **Can CASE categorize numeric ranges?** Yes, with searched CASE conditions.

## Solved exercises

### Exercise 1 - Label stock levels

~~~sql
SELECT product_name,
       CASE
           WHEN stock = 0 THEN 'Out of stock'
           WHEN stock < 10 THEN 'Low'
           ELSE 'Available'
       END AS stock_status
FROM products;
~~~

Zero is tested first, then low stock, then the fallback.

### Exercise 2 - Map membership codes

~~~sql
SELECT member_id,
       CASE membership_code
           WHEN 'B' THEN 'Basic'
           WHEN 'P' THEN 'Plus'
           ELSE 'Other'
       END AS membership_name
FROM members;
~~~

The code is translated into a readable label.

### Exercise 3 - Find null dates with a searched condition

~~~sql
SELECT task_id,
       CASE
           WHEN due_date IS NULL THEN 'Unscheduled'
           ELSE 'Scheduled'
       END AS schedule_status
FROM tasks;
~~~

IS NULL is the proper null test.

### Exercise 4 - Count active records conditionally

~~~sql
SELECT
    SUM(CASE WHEN status = 'active' THEN 1 ELSE 0 END) AS active_count
FROM accounts;
~~~

The expression contributes one for active rows and zero otherwise.

## Solved coding challenge - Assign shipment priority

~~~sql
SELECT shipment_id, destination,
       CASE
           WHEN delivery_date < CURRENT_DATE THEN 'Overdue'
           WHEN priority_code = 'E' THEN 'Express'
           WHEN priority_code = 'S' THEN 'Standard'
           ELSE 'Unclassified'
       END AS delivery_group
FROM shipments;
~~~

Overdue status takes precedence. The remaining rows are classified by code, with a clear fallback. Adjust the date expression to your SQL dialect.

## Further practice

Use CASE to label order sizes as small, medium, or large. Define thresholds and order the WHEN conditions so each order enters the intended category.

| [Previous: Insert Query Results into an Existing Table](./042-insert-query-results-into-table.md) | [All chapters](./) | [Next: Replace NULL Results with Defaults](./044-replace-null-results-with-defaults.md) |
| --- | :---: | ---: |

## References

- [CASE expressions](https://www.postgresql.org/docs/current/functions-conditional.html)
