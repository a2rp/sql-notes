| [Previous: Protect Multi-Step Changes with Transactions](./080-protect-multi-step-changes-with-transactions.md) | [All chapters](./) | [Next: Use SQL String, Number, and Date Functions](./082-use-sql-string-number-and-date-functions.md) |
| --- | :---: | ---: |

# 081 - Design Relational Schemas and Normalize Data

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 080 - Protect Multi-Step Changes with Transactions  
**Core idea:** Relational schema design models entities and relationships clearly. Normalization reduces repeated facts and helps prevent inconsistent updates.

## Start with entities and relationships

An entity is a kind of thing the system stores, such as a learner, course, or enrollment. Give each entity a table and choose a key that identifies its rows.

A one-to-many relationship uses a foreign key on the many side:

~~~sql
CREATE TABLE courses (
    course_id INTEGER PRIMARY KEY,
    title VARCHAR(160) NOT NULL
);

CREATE TABLE lessons (
    lesson_id INTEGER PRIMARY KEY,
    course_id INTEGER NOT NULL,
    lesson_title VARCHAR(160) NOT NULL,
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
~~~

One course can have many lessons. Each lesson points to one course.

A many-to-many relationship uses a linking table:

~~~sql
CREATE TABLE enrollments (
    learner_id INTEGER NOT NULL,
    course_id INTEGER NOT NULL,
    enrolled_on DATE NOT NULL,
    PRIMARY KEY (learner_id, course_id),
    FOREIGN KEY (learner_id) REFERENCES learners(learner_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
~~~

## Why repeated data causes anomalies

Imagine storing a learner's name, course title, and instructor in every enrollment row. Updating an instructor's name would require editing many records. Missing one creates inconsistent facts. Storing a course with no learner may also be impossible in that table design.

Normalization separates facts according to what they describe and connects tables with keys.

## First normal form

A practical first-normal-form rule is one value per cell and no repeating column groups. Instead of `phone_1`, `phone_2`, and `phone_3`, store phones as separate rows in a related table when multiple numbers are allowed.

## Second normal form

For a table with a composite key, each non-key column should depend on the whole key, not just part of it. In an enrollment table keyed by learner_id and course_id, learner_name depends only on learner_id, so it belongs in learners rather than enrollments.

## Third normal form

Non-key columns should describe the key, the whole key, and nothing but the key. If course_id determines instructor_id and instructor_name, keep instructor facts in an instructor table and reference that key from the course rather than repeating the instructor name in many course rows.

These are learning guides. Real design decisions depend on functional dependencies, business rules, and workload.

## Denormalization is deliberate

Some systems intentionally duplicate or precompute data for performance or reporting. Treat this as a measured tradeoff. Define which source is authoritative and how derived values stay consistent.

## Common mistakes

- Storing lists of values in one text field.
- Using a composite key without considering dependencies on only part of it.
- Repeating descriptive facts across many rows.
- Normalizing mechanically without understanding the domain.
- Denormalizing without a clear update strategy.

## Solved review questions

1. **What is an entity?** A kind of thing or concept whose data is stored.
2. **How is a many-to-many relationship modeled?** With a linking table referencing both sides.
3. **What does 1NF encourage?** One value per cell and no repeating groups.
4. **What does 2NF address?** Partial dependencies on part of a composite key.
5. **What does 3NF reduce?** Dependencies between non-key attributes.
6. **Is denormalization always wrong?** No, but it should be deliberate and maintainable.

## Solved exercises

### Exercise 1 - Replace a comma-separated list

A table containing `course_ids = '4,8,11'` is difficult to validate and join. Create one enrollment row per learner-course pair in a linking table.

### Exercise 2 - Remove repeated instructor data

Store instructor_id and instructor_name in an instructors table. Store instructor_id on the course row instead of copying the name into every lesson.

### Exercise 3 - Identify a partial dependency

If a table key is `(order_id, product_id)`, but product_name depends only on product_id, move product_name to products and retain product_id in order_items.

### Exercise 4 - Model multiple email addresses

Create an emails table with email_id, member_id, email_address, and a foreign key to members. Each address occupies its own row.

## Solved coding challenge - Normalize an order worksheet

A raw worksheet repeats customer name and address for every order line. A normalized design is:

~~~sql
CREATE TABLE customers (
    customer_id INTEGER PRIMARY KEY,
    customer_name VARCHAR(120) NOT NULL,
    address VARCHAR(250) NOT NULL
);

CREATE TABLE orders (
    order_id INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    ordered_on DATE NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    product_name VARCHAR(160) NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL
);

CREATE TABLE order_items (
    order_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    price_at_sale DECIMAL(10, 2) NOT NULL,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
~~~

Customer facts are stored once. Orders reference customers. Order lines connect orders to products. price_at_sale is retained because it describes the historical price for that line, even if the current product price later changes.

## Further practice

Draw an ER diagram for a clinic appointment system. Mark primary keys, foreign keys, relationship cardinality, and facts that belong to each entity before writing CREATE TABLE statements.

| [Previous: Protect Multi-Step Changes with Transactions](./080-protect-multi-step-changes-with-transactions.md) | [All chapters](./) | [Next: Use SQL String, Number, and Date Functions](./082-use-sql-string-number-and-date-functions.md) |
| --- | :---: | ---: |

## References

- [Database design](https://www.postgresql.org/docs/current/ddl.html)
