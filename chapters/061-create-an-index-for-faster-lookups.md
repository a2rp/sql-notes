| [Previous: Supply Missing Values with DEFAULT](./060-supply-missing-values-with-default.md) | [All chapters](./) | [Next: Generate Sequential IDs Automatically](./062-generate-sequential-ids-automatically.md) |
| --- | :---: | ---: |

# 061 - Create an Index for Faster Lookups

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 060 - Supply Missing Values with DEFAULT  
**Core idea:** An index can help a database find rows efficiently, but it uses storage and adds work to data changes.

## Create a single-column index

~~~sql
CREATE INDEX idx_orders_customer
ON orders (customer_id);
~~~

This creates an index that may help queries filtering or joining by customer_id. The optimizer decides whether using it is beneficial.

## Create a composite index

~~~sql
CREATE INDEX idx_orders_customer_date
ON orders (customer_id, order_date);
~~~

Column order matters. This index is often more useful for filtering by customer_id, or by customer_id together with order_date, than for a query filtering only by order_date. Exact optimizer behavior depends on the database.

## Unique index

~~~sql
CREATE UNIQUE INDEX idx_users_email
ON users (email);
~~~

A unique index enforces uniqueness as well as supporting lookups. A UNIQUE constraint may be clearer when expressing a data rule. Database systems often implement constraints using indexes internally.

## Remove an index

Drop-index syntax differs by product. Examples include `DROP INDEX index_name` in PostgreSQL and `DROP INDEX index_name ON table_name` in MySQL. Check the selected engine before removing one.

## Index decisions

Indexes can speed up reads and joins, but they consume disk and can slow INSERT, UPDATE, and DELETE operations because the index must be maintained. Avoid indexing every column. Use query plans and real workload measurements.

## Common mistakes

- Assuming an index guarantees a faster query.
- Creating a composite index with unconsidered column order.
- Duplicating an index already supplied by a key or constraint.
- Forgetting that indexes add write and storage costs.
- Adding an index without measuring the target query.

## Solved review questions

1. **What can an index improve?** Some lookups, joins, and ordering operations.
2. **Does every query use an index?** No, the optimizer chooses a plan.
3. **What is an index's cost?** Storage and extra work for data changes.
4. **Why does composite column order matter?** It affects which search patterns can use the index efficiently.

## Solved exercises

### Exercise 1 - Index order lookup

~~~sql
CREATE INDEX idx_orders_order_date
ON orders (order_date);
~~~

This may help queries filtering or sorting by order_date.

### Exercise 2 - Add a customer and date index

~~~sql
CREATE INDEX idx_orders_customer_date
ON orders (customer_id, order_date);
~~~

This order favors customer-based lookups followed by date filtering.

### Exercise 3 - Enforce a unique username

~~~sql
CREATE UNIQUE INDEX idx_users_username
ON users (username);
~~~

Duplicate usernames are rejected where the engine enforces unique indexes.

### Exercise 4 - Decide whether to index a boolean

A low-selectivity boolean column may not benefit from a standalone index. Measure query plans and consider a composite or filtered index only if supported and justified.

## Solved coding challenge - Support a shipment tracking query

For a query that finds a customer's shipments in date order:

~~~sql
CREATE INDEX idx_shipments_customer_shipped
ON shipments (customer_id, shipped_at);
~~~

This index aligns with a customer filter followed by a shipped_at ordering or range. Confirm with the database's query plan and representative data.

## Further practice

Inspect a slow query, identify its filter and join columns, and propose one index. Compare the execution plan before and after rather than guessing.

| [Previous: Supply Missing Values with DEFAULT](./060-supply-missing-values-with-default.md) | [All chapters](./) | [Next: Generate Sequential IDs Automatically](./062-generate-sequential-ids-automatically.md) |
| --- | :---: | ---: |

## References

- [Indexes](https://www.postgresql.org/docs/current/indexes.html)
