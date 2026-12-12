| [Previous: Group Rows for Summary Reports](036-group-rows-for-summary-reports.md) | [All chapters](./) | [Next: Check Related Rows with EXISTS](./038-check-related-rows-with-exists.md) |
| --- | :---: | ---: |

# 037 - Filter Groups with HAVING

**Course section:** Summaries and grouped data  
**Prerequisites:** Chapter 036 - Group Rows for Summary Reports  
**Core idea:** HAVING filters grouped results, often by aggregate values.

## Keep groups that meet a condition

~~~sql
SELECT department, COUNT(*) AS team_size
FROM employees
GROUP BY department
HAVING COUNT(*) >= 5;
~~~

The database groups employees by department, counts each group, then keeps groups with at least five rows.

## WHERE and HAVING work at different stages

~~~sql
SELECT department, AVG(salary) AS average_salary
FROM employees
WHERE employment_status = 'active'
GROUP BY department
HAVING AVG(salary) > 60000;
~~~

WHERE removes individual source rows before grouping. HAVING removes completed groups after their summaries are calculated. A query can use both.

## Multiple group conditions

~~~sql
SELECT customer_id,
       COUNT(*) AS order_count,
       SUM(order_total) AS total_spent
FROM orders
GROUP BY customer_id
HAVING COUNT(*) >= 3
   AND SUM(order_total) > 500;
~~~

Both aggregate conditions must be true.

## Sort the remaining groups

~~~sql
SELECT category, SUM(quantity) AS units_sold
FROM order_items
GROUP BY category
HAVING SUM(quantity) > 100
ORDER BY units_sold DESC;
~~~

Only categories over the threshold remain, ordered by units sold.

## Common mistakes

- Putting an aggregate condition in WHERE.
- Forgetting GROUP BY when one result per category is expected.
- Assuming every database permits a SELECT alias inside HAVING. Repeating the aggregate expression is portable.
- Expecting HAVING to return original detail rows.

## Solved review questions

1. **What does HAVING filter?** Groups created by GROUP BY.
2. **Can HAVING use aggregate functions?** Yes.
3. **Which clause filters before grouping?** WHERE.
4. **Can both clauses appear together?** Yes, for row-level and group-level filtering.

## Solved exercises

### Exercise 1 - Find departments with more than 20 staff

~~~sql
SELECT department_id, COUNT(*) AS staff_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 20;
~~~

Only qualifying department groups are returned.

### Exercise 2 - Find customers spending at least 1,000

~~~sql
SELECT customer_id, SUM(order_total) AS total_spent
FROM orders
GROUP BY customer_id
HAVING SUM(order_total) >= 1000;
~~~

The threshold is tested against each customer's total.

### Exercise 3 - Exclude discontinued products first

~~~sql
SELECT category, AVG(price) AS average_price
FROM products
WHERE discontinued = 0
GROUP BY category
HAVING AVG(price) < 50;
~~~

The average uses only non-discontinued products.

### Exercise 4 - Find repeat buyers

~~~sql
SELECT customer_id, COUNT(*) AS purchase_count
FROM purchases
GROUP BY customer_id
HAVING COUNT(*) >= 2
ORDER BY purchase_count DESC;
~~~

Customers with at least two purchase rows appear first.

## Solved coding challenge - Find efficient service areas

~~~sql
SELECT service_area, COUNT(*) AS resolved_cases,
       AVG(resolution_hours) AS average_hours
FROM support_cases
WHERE status = 'resolved'
GROUP BY service_area
HAVING COUNT(*) >= 10
   AND AVG(resolution_hours) < 48
ORDER BY average_hours;
~~~

This keeps areas with at least ten resolved cases and an average under 48 hours.

## Further practice

Report product categories with at least five active products and an average price above 25.

| [Previous: Group Rows for Summary Reports](036-group-rows-for-summary-reports.md) | [All chapters](./) | [Next: Check Related Rows with EXISTS](./038-check-related-rows-with-exists.md) |
| --- | :---: | ---: |

## References

- [HAVING](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP)
