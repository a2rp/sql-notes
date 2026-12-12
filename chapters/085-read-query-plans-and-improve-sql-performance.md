| [Previous: Control Database Access with Roles and Permissions](./084-control-database-access-with-roles-and-permissions.md) | [All chapters](./) | [Next: Create Stored Functions, Triggers, and Error Handling](./086-create-stored-functions-triggers-and-error-handling.md) |
| --- | :---: | ---: |

# 085 - Read Query Plans and Improve SQL Performance

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 084 - Control Database Access with Roles and Permissions  
**Core idea:** A query plan describes how a database expects to find and combine rows. Measure a representative query, inspect its plan, and change one cause at a time.

## Begin with a useful measurement

First identify the slow operation, its typical input size, and the expected result. A query that is fast for ten rows may be slow for ten million. Avoid optimizing based only on intuition.

~~~sql
SELECT order_id, order_date, total_amount
FROM orders
WHERE customer_id = 42
ORDER BY order_date DESC;
~~~

Record its runtime and the number of returned rows using your database's tools. Test with representative data and realistic parameters.

## Ask the database for a plan

Many databases provide `EXPLAIN` or an equivalent command. It can show scans, joins, sorting, estimated row counts, and index use.

~~~sql
EXPLAIN
SELECT order_id, order_date, total_amount
FROM orders
WHERE customer_id = 42
ORDER BY order_date DESC;
~~~

Some products provide an actual execution plan or an `EXPLAIN ANALYZE` form. Actual-plan commands may execute the query. Do not casually run an analyze form on a destructive statement or a query with side effects.

## Understand scans and indexes

A sequential scan reads rows from a table. It can be appropriate for a small table or when the query needs a large fraction of its rows. An index can help find a smaller matching set, but it uses storage and adds work to inserts, updates, and deletes.

For a frequent query filtering by customer and sorting by date, a composite index may help:

~~~sql
CREATE INDEX idx_orders_customer_date
ON orders (customer_id, order_date);
~~~

Index design depends on query patterns, data distribution, selectivity, and database behavior. An index is not automatically beneficial, and the database may correctly choose not to use one.

## Keep filter expressions searchable

Applying a function to an indexed column can make some indexes less useful:

~~~sql
SELECT order_id
FROM orders
WHERE EXTRACT(YEAR FROM order_date) = 2026;
~~~

A range condition may be easier to optimize and avoids applying a function to every candidate row:

~~~sql
SELECT order_id
FROM orders
WHERE order_date >= DATE '2026-01-01'
  AND order_date < DATE '2027-01-01';
~~~

Date literal and date function syntax varies. Always check the plan rather than assuming the rewrite helps.

## Return only the needed data

Avoid retrieving unused columns or rows:

~~~sql
SELECT order_id, total_amount
FROM orders
WHERE order_date >= DATE '2026-01-01'
  AND order_date < DATE '2026-02-01';
~~~

For application pages, use a deliberate page size and stable ordering. Pagination syntax differs by product. A stable unique tie-breaker helps prevent ambiguous ordering:

~~~sql
SELECT order_id, order_date
FROM orders
ORDER BY order_date DESC, order_id DESC;
~~~

## Investigate joins and estimates

Check whether join keys have compatible types and whether each side has appropriate constraints or indexes. Compare estimated row counts with actual counts when your database exposes them. Large differences may indicate stale statistics or data patterns the optimizer did not estimate well.

Do not add indexes to every join column by habit. Consider write volume, table size, existing indexes, and observed plans.

## A safe tuning loop

1. Save the original query and baseline measurement.
2. Inspect its plan and identify a specific expensive operation.
3. Make one change, such as a narrower projection or a candidate index.
4. Run the same representative workload again.
5. Keep the change only if measured behavior improves without unacceptable write or storage cost.

## Solved review questions

1. **What does EXPLAIN show?** It shows the database's query execution strategy, including operations such as scans, joins, and sorts.
2. **Is a sequential scan always bad?** No. It may be fastest for small tables or queries that need much of a table.
3. **Why not index every column?** Indexes consume storage and slow writes and maintenance.
4. **What should you do before tuning?** Measure a representative query and inspect its plan.

## Solved exercises

1. **A query returns every column but uses only two. What is a good first edit?** Select only the two required columns, then measure again.
2. **A query filters by `EXTRACT(YEAR FROM order_date)`. What alternative can be tested?** Use a half-open date range for the year, then compare plans and runtime.
3. **A new index improves reads but slows bulk inserts. Is it automatically a good change?** No. Compare the read improvement with write cost and workload priorities.

## Solved coding challenge

Write a query for one customer's latest five orders and provide a plan command to inspect it.

~~~sql
SELECT order_id, order_date, total_amount
FROM orders
WHERE customer_id = 42
ORDER BY order_date DESC, order_id DESC
FETCH FIRST 5 ROWS ONLY;

EXPLAIN
SELECT order_id, order_date, total_amount
FROM orders
WHERE customer_id = 42
ORDER BY order_date DESC, order_id DESC
FETCH FIRST 5 ROWS ONLY;
~~~

`FETCH FIRST` is supported by several systems, but row-limit syntax differs. Use the equivalent syntax for your database and inspect the plan with representative data.

| [Previous: Control Database Access with Roles and Permissions](./084-control-database-access-with-roles-and-permissions.md) | [All chapters](./) | [Next: Create Stored Functions, Triggers, and Error Handling](./086-create-stored-functions-triggers-and-error-handling.md) |
| --- | :---: | ---: |

## References

- [EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
