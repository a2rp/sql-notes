| [Previous: Write Clear SQL Comments](./046-write-clear-sql-comments.md) | [All chapters](./) | [Next: Create a Database for a Learning Project](048-create-a-database.md) |
| --- | :---: | ---: |

# 047 - Use SQL Operators Correctly

**Course section:** Writing and maintaining SQL  
**Prerequisites:** Chapter 046 - Write Clear SQL Comments  
**Core idea:** SQL operators calculate values, compare data, and combine conditions. Parentheses and null-aware tests help make their meaning precise.

## Arithmetic operators

~~~sql
SELECT product_name,
       unit_price * quantity AS line_total,
       unit_price - discount AS discounted_price
FROM order_items;
~~~

Common arithmetic operators include addition `+`, subtraction `-`, multiplication `*`, division `/`, and modulo `%` in many systems. Integer division, modulo, and numeric precision can vary by database and data type.

## Comparison operators

~~~sql
SELECT product_name, price
FROM products
WHERE price >= 25
  AND price <> 100;
~~~

Common comparisons include `=`, `<>`, `!=` in many systems, `<`, `>`, `<=`, and `>=`. The standard not-equal spelling is `<>`; prefer it for portable SQL.

## Logical operators

~~~sql
SELECT customer_id, customer_name
FROM customers
WHERE is_active = 1
  AND (city = 'Bengaluru' OR city = 'Mysuru');
~~~

- AND requires both sides to be true.
- OR requires at least one side to be true.
- NOT reverses a condition.

Parentheses make mixed AND and OR logic explicit. Without them, precedence rules may produce a different result than intended.

## Membership, ranges, and patterns

~~~sql
SELECT product_name
FROM products
WHERE category_id IN (2, 5, 8)
  AND price BETWEEN 10 AND 50
  AND product_name LIKE 'Desk%';
~~~

IN checks for one of several values. BETWEEN includes both endpoints in standard comparisons. LIKE uses pattern markers such as percent for any sequence and underscore for one character. Pattern and case sensitivity depend on collation and database settings.

## Test nulls correctly

~~~sql
SELECT customer_id
FROM customers
WHERE phone_number IS NULL;
~~~

Do not write `phone_number = NULL`. Comparisons with NULL produce unknown, not true or false in the usual way. Use IS NULL and IS NOT NULL.

## Concatenation varies

String concatenation is not uniform across products. Some use `||`, SQL Server commonly uses `+`, and CONCAT is available in many databases. Check the target dialect and how it treats null operands.

## Operator precedence

Multiplication and division usually happen before addition and subtraction. Comparisons happen before logical combination. Parentheses are the clearest way to express intended grouping:

~~~sql
SELECT order_id
FROM orders
WHERE (status = 'paid' OR status = 'shipped')
  AND total >= 100;
~~~

This requires a qualifying status and a total of at least 100.

## Common mistakes

- Combining AND and OR without parentheses.
- Using equals with NULL.
- Assuming string concatenation works the same in every database.
- Forgetting that BETWEEN includes both endpoints.
- Assuming division always returns a decimal result.

## Solved review questions

1. **Which logical operator requires both conditions?** AND.
2. **How do you test a missing value?** Use IS NULL.
3. **Are BETWEEN endpoints included?** Yes, in the ordinary inclusive range comparison.
4. **How can mixed AND/OR intent be made clear?** Add parentheses.
5. **Is string concatenation syntax universal?** No. Check the database dialect.

## Solved exercises

### Exercise 1 - Find a price range

~~~sql
SELECT product_name, price
FROM products
WHERE price BETWEEN 20 AND 80;
~~~

This includes products priced at both 20 and 80 as well as values between them.

### Exercise 2 - Match selected statuses

~~~sql
SELECT order_id, status
FROM orders
WHERE status IN ('paid', 'shipped', 'complete');
~~~

Only the listed status values match.

### Exercise 3 - Find names beginning with A

~~~sql
SELECT customer_name
FROM customers
WHERE customer_name LIKE 'A%';
~~~

The percent marker matches zero or more following characters.

### Exercise 4 - Group logic explicitly

~~~sql
SELECT customer_id
FROM customers
WHERE is_active = 1
  AND (city = 'Bengaluru' OR city = 'Mysuru');
~~~

The customer must be active and live in either city.

## Solved coding challenge - Find eligible discounted orders

~~~sql
SELECT order_id,
       subtotal - discount_amount AS amount_after_discount
FROM orders
WHERE status IN ('paid', 'shipped')
  AND subtotal BETWEEN 100 AND 1000
  AND discount_amount IS NOT NULL
  AND (priority = 'high' OR expedited = 1);
~~~

The query checks status membership, an inclusive subtotal range, a known discount, and one of two delivery conditions. Parentheses ensure the final OR does not bypass the earlier requirements.

## Further practice

Write a query that selects active products in two chosen categories, with a non-null price below a maximum. Use parentheses if you combine AND and OR conditions.

| [Previous: Write Clear SQL Comments](./046-write-clear-sql-comments.md) | [All chapters](./) | [Next: Create a Database for a Learning Project](048-create-a-database.md) |
| --- | :---: | ---: |

## References

- [SQL expressions and operators](https://www.postgresql.org/docs/current/sql-expressions.html)
