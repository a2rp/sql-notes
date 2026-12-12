| [Previous: Change a Table with ALTER TABLE](./053-change-a-table-with-alter-table.md) | [All chapters](./) | [Next: Require Values with NOT NULL](./055-require-values-with-not-null.md) |
| --- | :---: | ---: |

# 054 - Protect Data with Constraints

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 053 - Change a Table with ALTER TABLE  
**Core idea:** Constraints make the database reject data that violates important rules.

## Common constraint types

~~~sql
CREATE TABLE course_signups (
    signup_id INTEGER PRIMARY KEY,
    learner_email VARCHAR(254) NOT NULL UNIQUE,
    seats INTEGER NOT NULL CHECK (seats > 0),
    course_id INTEGER NOT NULL,
    signup_status VARCHAR(20) DEFAULT 'pending',
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
~~~

This table uses:
- PRIMARY KEY to identify each signup.
- NOT NULL to require selected values.
- UNIQUE to prevent duplicate email values.
- CHECK to enforce a condition.
- DEFAULT to supply a value when omitted.
- FOREIGN KEY to require a matching course.

## Column-level and table-level rules

A constraint can follow one column or be declared after all columns. A composite primary key, for example, uses a table-level declaration:

~~~sql
CREATE TABLE course_instructors (
    course_id INTEGER NOT NULL,
    instructor_id INTEGER NOT NULL,
    PRIMARY KEY (course_id, instructor_id)
);
~~~

The pair is unique even though each individual value may appear more than once.

## Name constraints

Naming a constraint helps later changes and clearer error messages:

~~~sql
CREATE TABLE inventory (
    product_id INTEGER PRIMARY KEY,
    quantity INTEGER CONSTRAINT ck_inventory_nonnegative CHECK (quantity >= 0)
);
~~~

Exact naming and placement options vary by database.

## Constraints protect all writers

Application validation helps users, but another script or application could bypass it. Database constraints provide a shared final rule for every writer. They do not replace useful application messages or authorization.

## Common mistakes

- Assuming a DEFAULT means NOT NULL.
- Forgetting that existing data must satisfy a newly added constraint.
- Using a CHECK condition that does not match the actual business rule.
- Expecting identical constraint support across all engines.
- Adding broad cascading behavior without understanding consequences.

## Solved review questions

1. **What is a constraint?** A database rule that limits permitted table data.
2. **Does DEFAULT make a column required?** No.
3. **Why add constraints at the database layer?** They protect data regardless of which application writes it.
4. **Why name a constraint?** It can make later maintenance easier.

## Solved exercises

### Exercise 1 - Require a task title

~~~sql
CREATE TABLE tasks (
    task_id INTEGER PRIMARY KEY,
    title VARCHAR(160) NOT NULL
);
~~~

A row cannot omit its title.

### Exercise 2 - Restrict a rating

~~~sql
CREATE TABLE reviews (
    review_id INTEGER PRIMARY KEY,
    rating INTEGER NOT NULL CHECK (rating BETWEEN 1 AND 5)
);
~~~

The check accepts ratings from 1 through 5.

### Exercise 3 - Prevent duplicate category labels

~~~sql
CREATE TABLE labels (
    label_id INTEGER PRIMARY KEY,
    label_name VARCHAR(60) NOT NULL UNIQUE
);
~~~

Each non-null label name must be unique according to database collation behavior.

### Exercise 4 - Require a valid parent row

~~~sql
CREATE TABLE comments (
    comment_id INTEGER PRIMARY KEY,
    article_id INTEGER NOT NULL,
    body VARCHAR(1000) NOT NULL,
    FOREIGN KEY (article_id) REFERENCES articles(article_id)
);
~~~

Every comment must refer to an existing article.

## Solved coding challenge - Define a safe stock table

~~~sql
CREATE TABLE stock_items (
    stock_id INTEGER PRIMARY KEY,
    sku VARCHAR(40) NOT NULL UNIQUE,
    item_name VARCHAR(160) NOT NULL,
    quantity INTEGER NOT NULL DEFAULT 0 CHECK (quantity >= 0)
);
~~~

The schema requires identity data, rejects duplicate SKU values, supplies an initial quantity when omitted, and forbids negative stock.

## Further practice

Design constraints for a booking table that requires a date, limits party size to a positive number, and refers to a valid venue.

| [Previous: Change a Table with ALTER TABLE](./053-change-a-table-with-alter-table.md) | [All chapters](./) | [Next: Require Values with NOT NULL](./055-require-values-with-not-null.md) |
| --- | :---: | ---: |

## References

- [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
