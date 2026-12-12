| [Previous: Find Common and Different Query Rows](./076-find-common-and-different-query-rows.md) | [All chapters](./) | [Next: Organize Complex Queries with CTEs](./078-organize-complex-queries-with-ctes.md) |
| --- | :---: | ---: |

# 077 - Use Subqueries to Answer Layered Questions

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 076 - Find Common and Different Query Rows  
**Core idea:** A subquery is a query nested inside another SQL statement. It can return one value, a set of values, or a temporary result table.

## Scalar subqueries return one value

A scalar subquery returns one row and one column:

~~~sql
SELECT product_name, price
FROM products
WHERE price > (
    SELECT AVG(price)
    FROM products
);
~~~

The inner query calculates one average. The outer query compares every product against that value. If a scalar subquery returns multiple rows, the database reports an error.

## Multi-row subqueries work with IN

~~~sql
SELECT customer_id, customer_name
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
    WHERE order_total > 500
);
~~~

The inner query may return multiple customer IDs. IN keeps customers whose ID appears in that set.

## Correlated subqueries refer to an outer row

~~~sql
SELECT p.product_id, p.product_name, p.price
FROM products AS p
WHERE p.price > (
    SELECT AVG(p2.price)
    FROM products AS p2
    WHERE p2.category_id = p.category_id
);
~~~

The subquery uses the current product's category. This compares each product with the average in its own category.

## A subquery can act as a table

~~~sql
SELECT category_id, average_price
FROM (
    SELECT category_id, AVG(price) AS average_price
    FROM products
    GROUP BY category_id
) AS category_summary
WHERE average_price > 40;
~~~

A derived table in FROM needs an alias in many SQL products.

## NULL and NOT IN require care

If a NOT IN subquery contains NULL, comparisons can produce UNKNOWN and exclude rows unexpectedly. NOT EXISTS is often a safer anti-match pattern:

~~~sql
SELECT c.customer_id
FROM customers AS c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.customer_id = c.customer_id
);
~~~

## Subquery or JOIN?

Use a join when columns from multiple sources belong in the output. Use a subquery when you need a calculated value, membership test, or filtered intermediate result. The optimizer may transform either form, so compare plans for performance-sensitive queries.

## Common mistakes

- Returning multiple rows where a scalar value is required.
- Forgetting to correlate an inner query when the comparison should vary by outer row.
- Using NOT IN without handling possible NULL values.
- Leaving a derived table without an alias.
- Assuming one form is always faster than another.

## Solved review questions

1. **What is a scalar subquery?** A nested query returning one value.
2. **How do you test membership in a multi-row result?** Use IN with the subquery.
3. **What makes a subquery correlated?** It refers to a value from the outer query.
4. **Why can NOT IN be surprising with NULL?** A NULL in the returned set can make comparisons UNKNOWN.
5. **Does a subquery always run once per outer row?** Logical correlation describes its relationship; the optimizer may choose an efficient execution plan.

## Solved exercises

### Exercise 1 - Find products above the global average

~~~sql
SELECT product_id, product_name
FROM products
WHERE price > (SELECT AVG(price) FROM products);
~~~

The aggregate subquery returns one value for comparison.

### Exercise 2 - Find customers with a large order

~~~sql
SELECT customer_id, customer_name
FROM customers
WHERE customer_id IN (
    SELECT customer_id FROM orders WHERE order_total >= 1000
);
~~~

IN matches customer IDs in the inner result.

### Exercise 3 - Find above-average products in each category

~~~sql
SELECT p.product_name, p.category_id, p.price
FROM products AS p
WHERE p.price > (
    SELECT AVG(p2.price)
    FROM products AS p2
    WHERE p2.category_id = p.category_id
);
~~~

The correlated condition calculates the relevant category average.

### Exercise 4 - Filter an aggregate derived table

~~~sql
SELECT category_id, item_count
FROM (
    SELECT category_id, COUNT(*) AS item_count
    FROM products
    GROUP BY category_id
) AS category_counts
WHERE item_count >= 5;
~~~

The outer query filters the grouped result.

## Solved coding challenge - Find learners who beat their course average

~~~sql
SELECT s.learner_id, s.course_id, s.score
FROM scores AS s
WHERE s.score > (
    SELECT AVG(s2.score)
    FROM scores AS s2
    WHERE s2.course_id = s.course_id
)
ORDER BY s.course_id, s.score DESC;
~~~

For each score row, the correlated subquery calculates that course's average, then the outer query keeps higher scores.

## Further practice

Write one scalar, one IN, one correlated, and one derived-table subquery for a small order database. Compare each result with a join-based alternative where appropriate.

| [Previous: Find Common and Different Query Rows](./076-find-common-and-different-query-rows.md) | [All chapters](./) | [Next: Organize Complex Queries with CTEs](./078-organize-complex-queries-with-ctes.md) |
| --- | :---: | ---: |

## References

- [Subquery expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
