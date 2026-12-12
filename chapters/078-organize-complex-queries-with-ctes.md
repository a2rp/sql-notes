| [Previous: Use Subqueries to Answer Layered Questions](./077-use-subqueries-to-answer-layered-questions.md) | [All chapters](./) | [Next: Analyze Rows with Window Functions](./079-analyze-rows-with-window-functions.md) |
| --- | :---: | ---: |

# 078 - Organize Complex Queries with CTEs

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 077 - Use Subqueries to Answer Layered Questions  
**Core idea:** A common table expression, or CTE, names a query result for use by the statement that follows it.

## Name a query result with WITH

~~~sql
WITH active_products AS (
    SELECT product_id, product_name, category_id, price
    FROM products
    WHERE is_active = 1
)
SELECT category_id, AVG(price) AS average_price
FROM active_products
GROUP BY category_id;
~~~

The CTE exists for this statement. It can make a long query easier to read by giving an intermediate result a meaningful name.

## Use more than one CTE

~~~sql
WITH category_totals AS (
    SELECT category_id, SUM(amount) AS total_sales
    FROM sales
    GROUP BY category_id
),
large_categories AS (
    SELECT category_id, total_sales
    FROM category_totals
    WHERE total_sales >= 10000
)
SELECT category_id, total_sales
FROM large_categories
ORDER BY total_sales DESC;
~~~

A later CTE can use an earlier one in the same WITH clause. Separate each definition with a comma.

## A CTE does not guarantee a temporary stored table

A regular CTE is a named query expression scoped to one statement. The optimizer decides how to execute it. It may inline or materialize the result depending on the engine and query. Do not assume it is automatically faster than a subquery.

## Recursive CTEs walk repeated relationships

A recursive CTE has an anchor query and a recursive query joined with UNION ALL:

~~~sql
WITH RECURSIVE employee_tree AS (
    SELECT employee_id, manager_id, employee_name, 0 AS level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.employee_id, e.manager_id, e.employee_name, t.level + 1
    FROM employees AS e
    JOIN employee_tree AS t
      ON e.manager_id = t.employee_id
)
SELECT employee_id, manager_id, employee_name, level
FROM employee_tree
ORDER BY level, employee_id;
~~~

The anchor provides starting rows. The recursive member finds the next level. SQL Server uses a recursive CTE without the RECURSIVE keyword. Syntax and recursion limits vary by database.

## Prevent runaway recursion

Ensure the recursive join moves toward a stopping condition. Cycles in the underlying data can cause excessive recursion. Use validated relationships and a database-specific recursion limit or cycle-detection strategy when needed.

## Common mistakes

- Forgetting the comma between CTE definitions.
- Expecting a CTE to persist beyond the single statement.
- Assuming a CTE always improves performance.
- Writing a recursive member that never stops.
- Copying RECURSIVE syntax into a database that uses a different form.

## Solved review questions

1. **What does CTE stand for?** Common table expression.
2. **How long does a regular CTE exist?** For the single statement immediately following its WITH clause.
3. **What are the two parts of a recursive CTE?** An anchor and a recursive member.
4. **Does a CTE guarantee materialization or speed?** No.
5. **Do all databases write recursive syntax the same way?** No.

## Solved exercises

### Exercise 1 - Filter before summarizing

~~~sql
WITH recent_orders AS (
    SELECT customer_id, total
    FROM orders
    WHERE order_date >= '2026-01-01'
)
SELECT customer_id, SUM(total) AS recent_total
FROM recent_orders
GROUP BY customer_id;
~~~

The CTE names the filtered source rows.

### Exercise 2 - Use two CTEs

~~~sql
WITH order_counts AS (
    SELECT customer_id, COUNT(*) AS order_count
    FROM orders
    GROUP BY customer_id
),
repeat_customers AS (
    SELECT customer_id, order_count
    FROM order_counts
    WHERE order_count >= 2
)
SELECT customer_id, order_count
FROM repeat_customers;
~~~

The second CTE filters the summary from the first.

### Exercise 3 - Generate a sequence

~~~sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM numbers WHERE n < 5
)
SELECT n FROM numbers;
~~~

The anchor begins at one and the recursive member stops after five. SQL Server uses the same idea without the RECURSIVE keyword.

### Exercise 4 - Build a category hierarchy

Start with rows whose parent_category_id is NULL, then recursively join each child where child.parent_category_id equals the current category ID. Return the category ID and a depth counter so the tree level is visible.

## Solved coding challenge - List each employee with their reporting depth

~~~sql
WITH RECURSIVE reporting_tree AS (
    SELECT employee_id, manager_id, employee_name, 0 AS depth
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT child.employee_id, child.manager_id, child.employee_name, parent.depth + 1
    FROM employees AS child
    JOIN reporting_tree AS parent
      ON child.manager_id = parent.employee_id
)
SELECT employee_id, manager_id, employee_name, depth
FROM reporting_tree
ORDER BY depth, employee_id;
~~~

The query starts at top-level employees and repeatedly finds their reports. Check for cycles and adapt the recursive keyword and depth limit to your database.

## Further practice

Rewrite a multi-level nested query as named CTEs. Compare both versions for readability, then inspect the execution plan if performance matters.

| [Previous: Use Subqueries to Answer Layered Questions](./077-use-subqueries-to-answer-layered-questions.md) | [All chapters](./) | [Next: Analyze Rows with Window Functions](./079-analyze-rows-with-window-functions.md) |
| --- | :---: | ---: |

## References

- [WITH queries (CTEs)](https://www.postgresql.org/docs/current/queries-with.html)
