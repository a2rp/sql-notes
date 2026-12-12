| [Previous: Return Categories with CASE](./043-return-categories-with-case.md) | [All chapters](./) | [Next: Create Reusable Queries with Stored Procedures](./045-create-reusable-queries-with-stored-procedures.md) |
| --- | :---: | ---: |

# 044 - Replace NULL Results with Defaults

**Course section:** Expressions and conditional results  
**Prerequisites:** Chapter 043 - Return Categories with CASE  
**Core idea:** Null-replacement functions return a fallback value when an expression is NULL. Function names vary by database.

## SQL Server ISNULL

~~~sql
SELECT customer_name,
       ISNULL(phone_number, 'No phone provided') AS phone_display
FROM customers;
~~~

In SQL Server, ISNULL(expression, replacement) returns the replacement when the first expression is NULL.

## Common alternatives by database

- SQL Server: `ISNULL(value, fallback)`
- MySQL: `IFNULL(value, fallback)`
- Oracle: `NVL(value, fallback)`
- Standard and broadly supported: `COALESCE(value, fallback, ...)`

~~~sql
SELECT customer_name,
       COALESCE(phone_number, alternate_phone, 'No phone') AS phone_display
FROM customers;
~~~

COALESCE returns the first non-null expression from its arguments, so it can check more than two candidates.

## ISNULL is not the IS NULL test

These expressions do different jobs:

~~~sql
SELECT ISNULL(phone_number, 'Unknown') FROM customers;
~~~

This replaces a null value in a result in SQL Server.

~~~sql
SELECT customer_name FROM customers WHERE phone_number IS NULL;
~~~

This filters rows whose phone number is null. Use IS NULL and IS NOT NULL for null conditions.

## Use compatible result types

The fallback should be compatible with the original expression. SQL Server ISNULL returns a type based on its first argument, while COALESCE type resolution follows database rules. Check casts when mixing numbers and text.

~~~sql
SELECT COALESCE(discount_amount, 0) AS discount_amount
FROM orders;
~~~

This keeps the result numeric when the source is numeric.

## Common mistakes

- Using ISNULL as if it were a portable function.
- Writing `= NULL` instead of `IS NULL`.
- Returning a text fallback for a numeric field without intentional conversion.
- Forgetting that a fallback changes display or calculation behavior.

## Solved review questions

1. **What does SQL Server ISNULL do?** Replaces a NULL expression with a fallback value.
2. **What portable-style function can check several values?** COALESCE.
3. **Does ISNULL test whether a value is null in WHERE?** No. Use IS NULL.
4. **Can result types differ by function or database?** Yes. Ensure the replacement is type-compatible.

## Solved exercises

### Exercise 1 - Show a fallback phone label

~~~sql
SELECT customer_name,
       ISNULL(phone_number, 'Not supplied') AS phone_display
FROM customers;
~~~

For SQL Server, missing phone values display the fallback text.

### Exercise 2 - Add missing numeric values as zero

~~~sql
SELECT order_id,
       COALESCE(shipping_fee, 0) AS shipping_fee
FROM orders;
~~~

A missing fee is presented as zero for this result.

### Exercise 3 - Use alternate contact values

~~~sql
SELECT customer_id,
       COALESCE(mobile_phone, home_phone, 'No contact number') AS contact_number
FROM customers;
~~~

The first non-null contact value is selected.

### Exercise 4 - Find missing values instead of replacing them

~~~sql
SELECT customer_id
FROM customers
WHERE phone_number IS NULL;
~~~

This filters for missing values and does not substitute a display value.

## Solved coding challenge - Produce readable invoice totals

~~~sql
SELECT invoice_id,
       COALESCE(subtotal, 0) + COALESCE(tax_amount, 0) AS amount_due
FROM invoices;
~~~

Each nullable numeric component is replaced with zero before addition. Confirm that treating a missing amount as zero matches the business rule.

## Further practice

Display a fallback for missing descriptions, but keep missing prices numeric. Decide separately whether the right behavior is a display substitution, a calculation default, or filtering with IS NULL.

| [Previous: Return Categories with CASE](./043-return-categories-with-case.md) | [All chapters](./) | [Next: Create Reusable Queries with Stored Procedures](./045-create-reusable-queries-with-stored-procedures.md) |
| --- | :---: | ---: |

## References

- [COALESCE](https://www.postgresql.org/docs/current/functions-conditional.html)
