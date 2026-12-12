| [Previous: Filter Groups with HAVING](037-filter-groups-with-having.md) | [All chapters](./) | [Next: Compare with ANY Value](./039-compare-with-any-value.md) |
| --- | :---: | ---: |

# 038 - Check Related Rows with EXISTS

**Course section:** Subqueries and set comparisons  
**Prerequisites:** Chapter 037 - Filter Groups with HAVING  
**Core idea:** EXISTS tests whether a subquery returns at least one row.

## Find a related record

~~~sql
SELECT c.customer_id, c.customer_name
FROM customers AS c
WHERE EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.customer_id = c.customer_id
);
~~~

The inner query is correlated because it refers to the current customer. A customer is returned when at least one order matches. The expression selected inside the subquery is not displayed; SELECT 1 makes the existence test clear.

## Find rows with no match

~~~sql
SELECT c.customer_id, c.customer_name
FROM customers AS c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.customer_id = c.customer_id
);
~~~

This returns customers who have no matching order. NOT EXISTS is often safer than NOT IN if the subquery might return null values.

## Add conditions inside the check

~~~sql
SELECT p.product_id, p.product_name
FROM products AS p
WHERE EXISTS (
    SELECT 1
    FROM order_items AS oi
    JOIN orders AS o ON o.order_id = oi.order_id
    WHERE oi.product_id = p.product_id
      AND o.order_date >= '2026-01-01'
);
~~~

A product qualifies if it appears in at least one order on or after the date.

## EXISTS compared with JOIN

A join returns matching row combinations and can repeat an outer row when multiple matches exist. EXISTS only answers whether a match is present, so it is useful when you need to filter the outer table without adding related columns.

## Common mistakes

- Forgetting the correlation predicate.
- Expecting EXISTS to return inner query columns.
- Using NOT IN without considering nulls.
- Assuming an EXISTS filter adds details from the related table.

## Solved review questions

1. **What does EXISTS test?** Whether its subquery returns any row.
2. **Is the value 1 displayed?** No, it is just a selected expression inside the test.
3. **How do you find unmatched records?** Use a correlated NOT EXISTS query.
4. **Why might EXISTS avoid repeated outer rows?** It tests for a match rather than returning every matching pair.

## Solved exercises

### Exercise 1 - Authors with books

~~~sql
SELECT a.author_id, a.author_name
FROM authors AS a
WHERE EXISTS (
    SELECT 1 FROM books AS b
    WHERE b.author_id = a.author_id
);
~~~

Each author with at least one book is returned once per outer author row.

### Exercise 2 - Products never ordered

~~~sql
SELECT p.product_id, p.product_name
FROM products AS p
WHERE NOT EXISTS (
    SELECT 1 FROM order_items AS oi
    WHERE oi.product_id = p.product_id
);
~~~

Only products without an order-item match remain.

### Exercise 3 - Learners with a passing score

~~~sql
SELECT l.learner_id, l.name
FROM learners AS l
WHERE EXISTS (
    SELECT 1 FROM quiz_attempts AS q
    WHERE q.learner_id = l.learner_id
      AND q.score >= 70
);
~~~

The related attempt must meet the score requirement.

### Exercise 4 - Empty departments

~~~sql
SELECT d.department_id, d.department_name
FROM departments AS d
WHERE NOT EXISTS (
    SELECT 1 FROM employees AS e
    WHERE e.department_id = d.department_id
);
~~~

The result contains departments without employees.

## Solved coding challenge - Find customers with a recent shipment

~~~sql
SELECT c.customer_id, c.customer_name
FROM customers AS c
WHERE EXISTS (
    SELECT 1
    FROM orders AS o
    JOIN shipments AS s ON s.order_id = o.order_id
    WHERE o.customer_id = c.customer_id
      AND s.delivered_at >= '2026-01-01'
      AND s.delivered_at < '2027-01-01'
);
~~~

The customer appears if a connected order has at least one delivery in the reporting period.

## Further practice

Find learners who have no attempt for a required assessment. Use NOT EXISTS and correlate both learner and assessment identifiers.

| [Previous: Filter Groups with HAVING](037-filter-groups-with-having.md) | [All chapters](./) | [Next: Compare with ANY Value](./039-compare-with-any-value.md) |
| --- | :---: | ---: |

## References

- [EXISTS subquery](https://www.postgresql.org/docs/current/functions-subquery.html)
