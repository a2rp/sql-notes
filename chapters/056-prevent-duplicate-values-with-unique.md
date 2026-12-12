| [Previous: Require Values with NOT NULL](./055-require-values-with-not-null.md) | [All chapters](./) | [Next: Identify Rows with a Primary Key](./057-identify-rows-with-a-primary-key.md) |
| --- | :---: | ---: |

# 056 - Prevent Duplicate Values with UNIQUE

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 055 - Require Values with NOT NULL  
**Core idea:** UNIQUE prevents duplicate values in a column or set of columns, with NULL handling that can vary by product.

## Make one column unique

~~~sql
CREATE TABLE accounts (
    account_id INTEGER PRIMARY KEY,
    username VARCHAR(80) NOT NULL UNIQUE
);
~~~

Two rows cannot use the same username. A unique constraint protects data even when different applications write to the table.

## Name the constraint

~~~sql
CREATE TABLE members (
    member_id INTEGER PRIMARY KEY,
    email VARCHAR(254) NOT NULL,
    CONSTRAINT uq_members_email UNIQUE (email)
);
~~~

A named constraint is easier to identify in schema maintenance and error reports.

## Use a composite unique constraint

~~~sql
CREATE TABLE course_signups (
    signup_id INTEGER PRIMARY KEY,
    learner_id INTEGER NOT NULL,
    course_id INTEGER NOT NULL,
    CONSTRAINT uq_signup_learner_course UNIQUE (learner_id, course_id)
);
~~~

This prevents the same learner-course pair from appearing twice. It still allows the same learner in different courses and different learners in one course.

## UNIQUE and NULL

Database products differ in how unique constraints treat NULL values. If the value must both exist and be unique, combine UNIQUE with NOT NULL. Verify behavior for your engine.

## Add uniqueness to an existing table

~~~sql
ALTER TABLE accounts
ADD CONSTRAINT uq_accounts_username UNIQUE (username);
~~~

Existing duplicate values need to be resolved before the constraint can be added. Syntax can differ.

## Common mistakes

- Assuming UNIQUE automatically means NOT NULL.
- Using separate unique constraints instead of one composite constraint.
- Expecting the same NULL behavior from every database.
- Relying on a prior SELECT check alone to prevent concurrent duplicate inserts.

## Solved review questions

1. **What does UNIQUE enforce?** No two constrained values or value combinations may duplicate under the database's rules.
2. **Can uniqueness cover multiple columns?** Yes, as a composite constraint.
3. **Does UNIQUE always reject NULL?** No; NULL handling varies.
4. **Why is a database constraint stronger than an application check?** It handles competing writes and all clients at the database boundary.

## Solved exercises

### Exercise 1 - Unique usernames

~~~sql
CREATE TABLE users (
    user_id INTEGER PRIMARY KEY,
    username VARCHAR(80) NOT NULL UNIQUE
);
~~~

Each username must be present and distinct.

### Exercise 2 - Unique pair

~~~sql
CREATE TABLE room_bookings (
    booking_id INTEGER PRIMARY KEY,
    room_id INTEGER NOT NULL,
    booking_date DATE NOT NULL,
    CONSTRAINT uq_room_day UNIQUE (room_id, booking_date)
);
~~~

A room can have at most one booking per date under this rule.

### Exercise 3 - Find duplicate emails before adding a constraint

~~~sql
SELECT email, COUNT(*) AS occurrences
FROM members
WHERE email IS NOT NULL
GROUP BY email
HAVING COUNT(*) > 1;
~~~

Resolve the duplicate groups before creating the unique constraint.

### Exercise 4 - Add uniqueness with ALTER TABLE

~~~sql
ALTER TABLE products
ADD CONSTRAINT uq_products_sku UNIQUE (sku);
~~~

This succeeds only if current data satisfies the rule.

## Solved coding challenge - Prevent duplicate enrollments

~~~sql
CREATE TABLE enrollments (
    enrollment_id INTEGER PRIMARY KEY,
    learner_id INTEGER NOT NULL,
    class_id INTEGER NOT NULL,
    enrolled_on DATE NOT NULL,
    CONSTRAINT uq_enrollment_pair UNIQUE (learner_id, class_id)
);
~~~

The composite constraint ensures one enrollment per learner and class while allowing multiple learners in the same class.

## Further practice

Choose a two-column unique key for a table that stores each player's result in each tournament. Explain why either column alone is not enough.

| [Previous: Require Values with NOT NULL](./055-require-values-with-not-null.md) | [All chapters](./) | [Next: Identify Rows with a Primary Key](./057-identify-rows-with-a-primary-key.md) |
| --- | :---: | ---: |

## References

- [UNIQUE constraint](https://www.postgresql.org/docs/current/ddl-constraints.html)
