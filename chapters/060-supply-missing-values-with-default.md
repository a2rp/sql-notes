| [Previous: Validate Rows with CHECK](./059-validate-rows-with-check.md) | [All chapters](./) | [Next: Create an Index for Faster Lookups](./061-create-an-index-for-faster-lookups.md) |
| --- | :---: | ---: |

# 060 - Supply Missing Values with DEFAULT

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 059 - Validate Rows with CHECK  
**Core idea:** A DEFAULT supplies a column value when an INSERT does not provide one.

## Define a default

~~~sql
CREATE TABLE tasks (
    task_id INTEGER PRIMARY KEY,
    title VARCHAR(160) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'new'
);
~~~

If an INSERT omits status, the database uses `new`.

~~~sql
INSERT INTO tasks (task_id, title)
VALUES (1, 'Review the lesson');
~~~

## Explicit values override the default

~~~sql
INSERT INTO tasks (task_id, title, status)
VALUES (2, 'Prepare the quiz', 'in_progress');
~~~

The provided status is used instead. A default usually does not replace an explicitly supplied NULL. Use NOT NULL if NULL must be rejected.

## Use defaults for dates or numbers

~~~sql
CREATE TABLE audit_events (
    event_id INTEGER PRIMARY KEY,
    event_name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
~~~

Current timestamp syntax and evaluation timing vary. Some systems support named or generated defaults with their own rules.

## Set or remove a default later

ALTER TABLE syntax for defaults varies significantly. Check the database product before changing an existing default. Do not assume the SQL Server, MySQL, and PostgreSQL forms are interchangeable.

## Common mistakes

- Believing a default makes a column required.
- Supplying NULL and expecting the default to run.
- Using a date function unsupported by the chosen database.
- Forgetting that defaults are applied to omitted columns, not necessarily every invalid value.

## Solved review questions

1. **When is a default used?** Usually when an INSERT omits the column.
2. **Does an explicit value override it?** Yes.
3. **Does DEFAULT alone reject NULL?** No, use NOT NULL if required.
4. **Is current timestamp syntax identical everywhere?** No.

## Solved exercises

### Exercise 1 - Default a task status

~~~sql
CREATE TABLE tasks (
    task_id INTEGER PRIMARY KEY,
    status VARCHAR(20) NOT NULL DEFAULT 'open'
);
~~~

An omitted status becomes open.

### Exercise 2 - Insert while using the default

~~~sql
INSERT INTO tasks (task_id)
VALUES (10);
~~~

The database supplies the status.

### Exercise 3 - Override the default

~~~sql
INSERT INTO tasks (task_id, status)
VALUES (11, 'closed');
~~~

The explicit status is used.

### Exercise 4 - Default a quantity

~~~sql
CREATE TABLE cart_items (
    item_id INTEGER PRIMARY KEY,
    quantity INTEGER NOT NULL DEFAULT 1 CHECK (quantity > 0)
);
~~~

An omitted quantity becomes one, and supplied quantities must be positive.

## Solved coding challenge - Create a notification queue

~~~sql
CREATE TABLE notifications (
    notification_id INTEGER PRIMARY KEY,
    recipient_id INTEGER NOT NULL,
    message VARCHAR(500) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'queued',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
~~~

New notifications receive a queued status and creation time where supported. Use the target database's timestamp default syntax and its preferred generated identifier type.

## Further practice

Create an orders table where currency defaults to USD, status defaults to pending, and the order total is required. Decide which values need NOT NULL in addition to DEFAULT.

| [Previous: Validate Rows with CHECK](./059-validate-rows-with-check.md) | [All chapters](./) | [Next: Create an Index for Faster Lookups](./061-create-an-index-for-faster-lookups.md) |
| --- | :---: | ---: |

## References

- [DEFAULT values](https://www.postgresql.org/docs/current/ddl-default.html)
