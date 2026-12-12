| [Previous: Keep Every Result Row with UNION ALL](035-keep-duplicate-results-with-union-all.md) | [All chapters](./) | [Next: Filter Groups with HAVING](./037-filter-groups-with-having.md) |
| --- | :---: | ---: |

# 036 - Group Rows for Summary Reports

**Course section:** Summaries and grouped data  
**Prerequisites:** Chapter 035 - Keep Every Result Row with UNION ALL  
**Core idea:** GROUP BY forms groups of rows that share values, allowing aggregates to calculate one summary per group.

## Create one row per group

~~~sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department;
~~~

Each distinct department receives one result row. COUNT(*) counts rows in that group.

## Group by multiple columns

~~~sql
SELECT department, job_title, AVG(salary) AS average_salary
FROM employees
GROUP BY department, job_title;
~~~

This creates a group for each department and job-title pair. A selected column should be a grouping column or an aggregate expression.

## Common aggregate functions

~~~sql
SELECT department,
       COUNT(*) AS headcount,
       MIN(salary) AS lowest_salary,
       MAX(salary) AS highest_salary,
       AVG(salary) AS average_salary,
       SUM(salary) AS payroll
FROM employees
GROUP BY department;
~~~

COUNT(*) counts rows. COUNT(column) counts only non-null values. SUM and AVG typically ignore null inputs.

## Filter rows before grouping

~~~sql
SELECT department, SUM(amount) AS sales_total
FROM sales
WHERE sale_date >= '2026-01-01'
GROUP BY department;
~~~

WHERE chooses which individual rows enter groups. HAVING filters groups after aggregation.

## Sort summary rows

~~~sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
ORDER BY employee_count DESC, department;
~~~

Use ORDER BY when the report needs a defined order.

## Common mistakes

- Selecting a detail column that is neither grouped nor aggregated.
- Using WHERE for an aggregate condition.
- Assuming COUNT(column) includes null values.
- Expecting a particular row order without ORDER BY.

## Solved review questions

1. **What does GROUP BY create?** One result group per distinct grouping-key combination.
2. **COUNT(*) versus COUNT(column)?** The first counts rows; the second skips null values.
3. **When does WHERE run?** Before grouping.
4. **How do you sort by a total?** Give the aggregate an alias and order by it.

## Solved exercises

### Exercise 1 - Count books per genre

~~~sql
SELECT genre, COUNT(*) AS book_count
FROM books
GROUP BY genre;
~~~

The result contains one count per genre.

### Exercise 2 - Total orders per customer

~~~sql
SELECT customer_id, SUM(order_total) AS lifetime_total
FROM orders
GROUP BY customer_id;
~~~

Each customer receives one total.

### Exercise 3 - Average price per category

~~~sql
SELECT category, AVG(price) AS average_price
FROM products
GROUP BY category
ORDER BY average_price DESC;
~~~

Categories appear from highest average to lowest.

### Exercise 4 - Count active accounts per plan

~~~sql
SELECT plan_name, COUNT(*) AS active_accounts
FROM accounts
WHERE status = 'active'
GROUP BY plan_name;
~~~

Inactive accounts are excluded before counts are calculated.

## Solved coding challenge - Summarize completed work

~~~sql
SELECT department_id, task_month,
       COUNT(*) AS completed_tasks,
       SUM(effort_hours) AS total_effort
FROM tasks
WHERE status = 'completed'
GROUP BY department_id, task_month
ORDER BY task_month, department_id;
~~~

This reports task count and effort for each department-month pair.

## Further practice

Create a report that groups payments by payment method and month, showing count, total, and average amount.

| [Previous: Keep Every Result Row with UNION ALL](035-keep-duplicate-results-with-union-all.md) | [All chapters](./) | [Next: Filter Groups with HAVING](./037-filter-groups-with-having.md) |
| --- | :---: | ---: |

## References

- [GROUP BY](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP)
