| [Previous: Organize Complex Queries with CTEs](./078-organize-complex-queries-with-ctes.md) | [All chapters](./) | [Next: Protect Multi-Step Changes with Transactions](./080-protect-multi-step-changes-with-transactions.md) |
| --- | :---: | ---: |

# 079 - Analyze Rows with Window Functions

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 078 - Organize Complex Queries with CTEs  
**Core idea:** A window function calculates across related rows while keeping each input row in the result.

## Add a rank without collapsing rows

~~~sql
SELECT employee_id, department_id, salary,
       ROW_NUMBER() OVER (
           PARTITION BY department_id
           ORDER BY salary DESC, employee_id
       ) AS salary_position
FROM employees;
~~~

PARTITION BY starts a separate ranking in each department. ORDER BY defines row order inside that partition. The employee ID breaks salary ties deterministically.

## Compare ranking functions

- ROW_NUMBER assigns a unique sequence number to each row.
- RANK gives ties the same rank and leaves gaps after ties.
- DENSE_RANK gives ties the same rank without leaving gaps.

~~~sql
SELECT product_id, category_id, price,
       RANK() OVER (PARTITION BY category_id ORDER BY price DESC) AS price_rank,
       DENSE_RANK() OVER (PARTITION BY category_id ORDER BY price DESC) AS dense_price_rank
FROM products;
~~~

## Keep detail rows and calculate totals

~~~sql
SELECT order_id, customer_id, order_date, total,
       SUM(total) OVER (
           PARTITION BY customer_id
       ) AS customer_total
FROM orders;
~~~

Unlike GROUP BY, the window calculation adds a total to each order row instead of returning one row per customer.

## Calculate a running total

~~~sql
SELECT account_id, posted_at, amount,
       SUM(amount) OVER (
           PARTITION BY account_id
           ORDER BY posted_at, transaction_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_balance_change
FROM account_entries;
~~~

The explicit frame starts at the first row for each account and ends at the current row. Include a stable tie-breaker in ORDER BY when multiple rows share a timestamp.

## Look at neighboring rows

~~~sql
SELECT product_id, month, sales,
       LAG(sales) OVER (PARTITION BY product_id ORDER BY month) AS prior_month_sales,
       LEAD(sales) OVER (PARTITION BY product_id ORDER BY month) AS next_month_sales
FROM monthly_sales;
~~~

LAG and LEAD access values from preceding or following rows in the window order.

## Filter after the calculation

Window functions are commonly evaluated after WHERE and GROUP BY, so filtering on a window alias usually requires an outer query or CTE:

~~~sql
WITH ranked_products AS (
    SELECT product_id, category_id, price,
           ROW_NUMBER() OVER (
               PARTITION BY category_id
               ORDER BY price DESC, product_id
           ) AS position
    FROM products
)
SELECT product_id, category_id, price
FROM ranked_products
WHERE position <= 3;
~~~

## Common mistakes

- Using GROUP BY when every detail row should remain.
- Forgetting PARTITION BY and ranking all rows together.
- Omitting tie-breakers when deterministic row order matters.
- Filtering a window result in the same query's WHERE clause.
- Relying on a default window frame without understanding it.

## Solved review questions

1. **What does a window function preserve?** The input rows, while adding a calculation.
2. **How does it differ from GROUP BY?** GROUP BY collapses rows into groups; a window calculation keeps detail rows.
3. **What does PARTITION BY do?** Resets the calculation for each partition.
4. **How do RANK and DENSE_RANK differ?** RANK leaves gaps after ties; DENSE_RANK does not.
5. **How can a window result be filtered?** Put the calculation in a CTE or derived table, then filter outside.

## Solved exercises

### Exercise 1 - Number employees within departments

~~~sql
SELECT employee_id, department_id,
       ROW_NUMBER() OVER (
           PARTITION BY department_id
           ORDER BY employee_id
       ) AS row_position
FROM employees;
~~~

Each department has its own sequence.

### Exercise 2 - Rank products by price

~~~sql
SELECT product_id, price,
       RANK() OVER (ORDER BY price DESC) AS price_rank
FROM products;
~~~

Equal prices receive equal ranks.

### Exercise 3 - Show each order with a customer average

~~~sql
SELECT order_id, customer_id, total,
       AVG(total) OVER (PARTITION BY customer_id) AS customer_average
FROM orders;
~~~

Every order stays in the result with its customer's average.

### Exercise 4 - Compare month-to-month sales

~~~sql
SELECT product_id, sales_month, amount,
       amount - LAG(amount) OVER (
           PARTITION BY product_id
           ORDER BY sales_month
       ) AS change_from_previous_month
FROM monthly_sales;
~~~

The first month for each product has no preceding value, so the difference is NULL.

## Solved coding challenge - Return the top two scores per class

~~~sql
WITH ranked_scores AS (
    SELECT learner_id, class_id, score,
           ROW_NUMBER() OVER (
               PARTITION BY class_id
               ORDER BY score DESC, learner_id
           ) AS position
    FROM exam_scores
)
SELECT learner_id, class_id, score
FROM ranked_scores
WHERE position <= 2
ORDER BY class_id, position;
~~~

The CTE calculates a deterministic per-class row number. The outer query keeps the first two rows in every class.

## Further practice

Create a running monthly sales total by store and use LAG to calculate the change from the previous month. Decide how ties and missing months should be handled.

| [Previous: Organize Complex Queries with CTEs](./078-organize-complex-queries-with-ctes.md) | [All chapters](./) | [Next: Protect Multi-Step Changes with Transactions](./080-protect-multi-step-changes-with-transactions.md) |
| --- | :---: | ---: |

## References

- [Window functions](https://www.postgresql.org/docs/current/tutorial-window.html)
