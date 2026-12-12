| [Previous: Connect Tables with Foreign Keys](./058-connect-tables-with-foreign-keys.md) | [All chapters](./) | [Next: Supply Missing Values with DEFAULT](./060-supply-missing-values-with-default.md) |
| --- | :---: | ---: |

# 059 - Validate Rows with CHECK

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 058 - Connect Tables with Foreign Keys  
**Core idea:** A CHECK constraint rejects inserted or updated rows when its condition is false.

## Check a numeric range

~~~sql
CREATE TABLE product_reviews (
    review_id INTEGER PRIMARY KEY,
    rating INTEGER NOT NULL CHECK (rating BETWEEN 1 AND 5)
);
~~~

Ratings from 1 through 5 are accepted. Values outside that range are rejected.

## Check a relationship between columns

~~~sql
CREATE TABLE date_ranges (
    range_id INTEGER PRIMARY KEY,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    CHECK (end_date >= start_date)
);
~~~

The row is valid only when the end is not earlier than the start.

## Name a CHECK constraint

~~~sql
CREATE TABLE inventory (
    item_id INTEGER PRIMARY KEY,
    quantity INTEGER NOT NULL,
    CONSTRAINT ck_inventory_quantity CHECK (quantity >= 0)
);
~~~

A name can help identify the rule during maintenance.

## NULL and CHECK behavior

In SQL's three-valued logic, a CHECK commonly rejects FALSE, while UNKNOWN caused by NULL may pass. If a value must be present, combine CHECK with NOT NULL.

~~~sql
CREATE TABLE ratings (
    rating INTEGER NOT NULL CHECK (rating BETWEEN 1 AND 5)
);
~~~

Constraint support and enforcement details can vary by database version, so verify behavior for your target.

## Keep rules maintainable

Use CHECK for row-level rules that belong in the database. Complex business rules involving other rows or tables may need a different design, such as a foreign key, trigger, or application transaction.

## Common mistakes

- Assuming CHECK also makes a column NOT NULL.
- Writing a condition with the wrong boundary.
- Expecting CHECK to compare against arbitrary rows in another table.
- Adding the rule before cleaning existing invalid data.
- Using a database feature unsupported by an older server version.

## Solved review questions

1. **What does CHECK enforce?** A condition on values in a row.
2. **Does CHECK alone reject NULL?** Not reliably; use NOT NULL when required.
3. **Can CHECK replace a foreign key?** No, a foreign key expresses a relationship to another table.
4. **What should be checked before adding a constraint?** Existing rows and database-version support.

## Solved exercises

### Exercise 1 - Reject negative stock

~~~sql
CREATE TABLE stock (
    product_id INTEGER PRIMARY KEY,
    quantity INTEGER NOT NULL CHECK (quantity >= 0)
);
~~~

Negative values and NULL are both rejected.

### Exercise 2 - Limit a discount percentage

~~~sql
CREATE TABLE promotions (
    promotion_id INTEGER PRIMARY KEY,
    discount_percent DECIMAL(5,2) NOT NULL
        CHECK (discount_percent BETWEEN 0 AND 100)
);
~~~

The allowed range includes zero and one hundred.

### Exercise 3 - Require an end after a start

~~~sql
CREATE TABLE reservations (
    reservation_id INTEGER PRIMARY KEY,
    starts_on DATE NOT NULL,
    ends_on DATE NOT NULL,
    CHECK (ends_on >= starts_on)
);
~~~

The constraint permits same-day ranges.

### Exercise 4 - Add a named rule

~~~sql
ALTER TABLE employees
ADD CONSTRAINT ck_employees_salary CHECK (salary >= 0);
~~~

This rejects negative salaries when the database enforces the constraint.

## Solved coding challenge - Create a valid event table

~~~sql
CREATE TABLE events (
    event_id INTEGER PRIMARY KEY,
    capacity INTEGER NOT NULL CHECK (capacity > 0),
    starts_at TIMESTAMP NOT NULL,
    ends_at TIMESTAMP NOT NULL,
    CHECK (ends_at > starts_at)
);
~~~

Every event needs positive capacity and an end time after its start time.

## Further practice

Write two separate constraints for an optional percentage discount: one to allow NULL, and one to restrict any supplied value to the range zero through one hundred. Check the target database's CHECK and NULL behavior.

| [Previous: Connect Tables with Foreign Keys](./058-connect-tables-with-foreign-keys.md) | [All chapters](./) | [Next: Supply Missing Values with DEFAULT](./060-supply-missing-values-with-default.md) |
| --- | :---: | ---: |

## References

- [CHECK constraint](https://www.postgresql.org/docs/current/ddl-constraints.html)
