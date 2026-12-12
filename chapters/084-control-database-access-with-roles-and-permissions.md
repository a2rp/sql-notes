| [Previous: Use TRUNCATE, Temporary Tables, and Upserts](./083-use-truncate-temporary-tables-and-upserts.md) | [All chapters](./) | [Next: Read Query Plans and Improve SQL Performance](./085-read-query-plans-and-improve-sql-performance.md) |
| --- | :---: | ---: |

# 084 - Control Database Access with Roles and Permissions

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 083 - Use TRUNCATE, Temporary Tables, and Upserts  
**Core idea:** Database privileges decide who can connect and what they can read or change. Give each account only the access needed for its job.

## Users, roles, and privileges

A user or login identifies an account. A role groups permissions so that access can be managed consistently. A privilege is an allowed action, such as SELECT, INSERT, UPDATE, or DELETE.

Typical access design:

| Role | Example permissions | Typical purpose |
| --- | --- | --- |
| report_reader | SELECT on reporting views | Read dashboards |
| order_writer | SELECT and INSERT on orders | Submit new orders |
| catalog_editor | SELECT and UPDATE on products | Maintain catalog data |
| database_admin | Broad administrative privileges | Manage the database platform |

An application should not connect as a database administrator for routine work.

## Create a role and grant narrow access

PostgreSQL-style example:

~~~sql
CREATE ROLE report_reader;
GRANT SELECT ON TABLE monthly_sales TO report_reader;
~~~

Then assign the role to an account. Exact account creation and membership syntax depends on the product. In PostgreSQL, for example:

~~~sql
CREATE ROLE analyst_login LOGIN PASSWORD 'use-a-secret-from-a-secret-store';
GRANT report_reader TO analyst_login;
~~~

Never put a real password in source code, a public repository, or a learning example used in production.

## Grant only the needed actions

An order submission service may need to read products and insert orders, but it might not need to delete customers:

~~~sql
GRANT SELECT ON TABLE products TO order_writer;
GRANT INSERT ON TABLE orders TO order_writer;
~~~

Avoid broad grants such as all privileges on every table unless the role truly needs them. A new table should not silently grant application access unless that behavior is intentional.

## Revoke access

Remove a permission when a role no longer needs it:

~~~sql
REVOKE INSERT ON TABLE orders FROM order_writer;
~~~

Revoking a role from an account and revoking a table privilege are related but separate tasks. Review both direct grants and inherited role membership.

## Protect sensitive data with views

A reporting role can receive access to a view that omits private fields:

~~~sql
CREATE VIEW public_customer_directory AS
SELECT customer_id, display_name, city
FROM customers;

GRANT SELECT ON public_customer_directory TO report_reader;
~~~

The role should not also receive direct SELECT access to the underlying table if that would expose fields such as private email addresses.

## Permission syntax varies

The concepts are broadly shared, but account creation, role membership, schema permissions, ownership, and default privileges differ across PostgreSQL, MySQL, SQL Server, and Access. MySQL commonly distinguishes accounts by both user name and host. SQL Server separates server logins from database users. Access commonly relies on file and application security rather than the same server-role model.

Check the commands for your specific database version before applying them. Use a test database to learn the syntax.

## Review your access design

For every account, ask:

1. Which tables or views must it read?
2. Which rows or columns are sensitive?
3. Which write actions are necessary?
4. Does it need schema changes or administrative actions?
5. How will access be removed when the job or account ends?

## Solved review questions

1. **Why use roles?** Roles group permissions so that access can be granted and reviewed consistently.
2. **What does least privilege mean?** Give an account only the minimum access needed for its task.
3. **Why might a view be safer than direct table access?** The view can expose only approved rows or columns.
4. **Does REVOKE always remove inherited access?** No. Access may come from another role or a separate grant, so inspect memberships and grants.

## Solved exercises

1. **A dashboard only displays monthly totals. What access should it receive?** Grant SELECT on a reporting view containing the approved totals, not broad access to every source table.
2. **A worker inserts orders and reads product prices. What actions are needed?** Grant SELECT on the product data it needs and INSERT on orders. Do not grant UPDATE or DELETE unless the workflow requires them.
3. **An employee changes teams. What should an administrator review?** Remove old role memberships, grant the new role, and check direct privileges that bypass the role model.

## Solved coding challenge

Create a read-only reporting role for a view of order identifiers, dates, and totals, then grant the role access only to that view.

~~~sql
CREATE VIEW order_summary AS
SELECT order_id, order_date, total_amount
FROM orders;

CREATE ROLE order_report_reader;
GRANT SELECT ON TABLE order_summary TO order_report_reader;
~~~

This is PostgreSQL-style SQL. Account membership and view ownership rules depend on the database. The solution grants no direct access to the full `orders` table.

| [Previous: Use TRUNCATE, Temporary Tables, and Upserts](./083-use-truncate-temporary-tables-and-upserts.md) | [All chapters](./) | [Next: Read Query Plans and Improve SQL Performance](./085-read-query-plans-and-improve-sql-performance.md) |
| --- | :---: | ---: |

## References

- [Database roles](https://www.postgresql.org/docs/current/user-manag.html)
