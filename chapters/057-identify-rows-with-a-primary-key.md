| [Previous: Prevent Duplicate Values with UNIQUE](./056-prevent-duplicate-values-with-unique.md) | [All chapters](./) | [Next: Connect Tables with Foreign Keys](./058-connect-tables-with-foreign-keys.md) |
| --- | :---: | ---: |

# 057 - Identify Rows with a Primary Key

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 056 - Prevent Duplicate Values with UNIQUE  
**Core idea:** A primary key uniquely identifies each row and cannot contain NULL.

## Define a single-column key

~~~sql
CREATE TABLE departments (
    department_id INTEGER PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);
~~~

Each department row has a distinct, non-null identifier. A primary key may be a generated number or a meaningful natural key, depending on the data model.

## Name a primary key constraint

~~~sql
CREATE TABLE learners (
    learner_id INTEGER NOT NULL,
    learner_name VARCHAR(120) NOT NULL,
    CONSTRAINT pk_learners PRIMARY KEY (learner_id)
);
~~~

The table-level form is useful when defining composite keys and when you want a clear constraint name.

## Use a composite key when the pair identifies a row

~~~sql
CREATE TABLE course_registrations (
    learner_id INTEGER NOT NULL,
    course_id INTEGER NOT NULL,
    registered_on DATE NOT NULL,
    PRIMARY KEY (learner_id, course_id)
);
~~~

Neither column has to be unique alone. The pair must be unique. Some designs instead use a generated ID plus a separate UNIQUE constraint on the pair.

## A table has one primary key constraint

The key can contain one or multiple columns, but a table has one primary key definition. Other candidate identifiers can use UNIQUE constraints.

## Natural and generated keys

A natural key comes from meaningful data, such as an official code. A surrogate key is an identifier created for the database. Natural values may change or have privacy concerns, so choose keys based on stability and data rules.

## Common mistakes

- Allowing a key value to change casually.
- Using a personal or sensitive value as an exposed identifier.
- Forgetting a separate UNIQUE rule for another candidate key.
- Defining the wrong composite column order or combination.
- Assuming generated-key syntax is identical across products.

## Solved review questions

1. **What does a primary key guarantee?** Unique, non-null identification for each row.
2. **Can a primary key contain multiple columns?** Yes, it can be composite.
3. **Can one table have two primary key constraints?** No, but its one key can contain multiple columns.
4. **How can another candidate identifier be protected?** Add a UNIQUE constraint.

## Solved exercises

### Exercise 1 - Add a primary key

~~~sql
CREATE TABLE publishers (
    publisher_id INTEGER PRIMARY KEY,
    publisher_name VARCHAR(120) NOT NULL
);
~~~

publisher_id identifies each row.

### Exercise 2 - Define a composite key

~~~sql
CREATE TABLE team_memberships (
    team_id INTEGER NOT NULL,
    member_id INTEGER NOT NULL,
    PRIMARY KEY (team_id, member_id)
);
~~~

One member can join many teams, but the same membership pair cannot repeat.

### Exercise 3 - Add a primary key after table creation

~~~sql
ALTER TABLE reading_lists
ADD CONSTRAINT pk_reading_lists PRIMARY KEY (list_id);
~~~

This requires list_id values to be unique and non-null, and exact ALTER syntax varies.

### Exercise 4 - Choose a stable key

For a person table, use an internal generated member_id as the primary key and a separate unique rule for a verified email only if the business requires email uniqueness.

## Solved coding challenge - Model a library's books

~~~sql
CREATE TABLE library_books (
    book_id INTEGER PRIMARY KEY,
    isbn VARCHAR(20) UNIQUE,
    title VARCHAR(200) NOT NULL,
    published_year INTEGER
);
~~~

book_id is the row identifier. ISBN is separately unique when present, while title is required.

## Further practice

Choose a primary key for an order-item table. Explain whether order_id and product_id together are sufficient, or whether the model needs a line number.

| [Previous: Prevent Duplicate Values with UNIQUE](./056-prevent-duplicate-values-with-unique.md) | [All chapters](./) | [Next: Connect Tables with Foreign Keys](./058-connect-tables-with-foreign-keys.md) |
| --- | :---: | ---: |

## References

- [Primary keys](https://www.postgresql.org/docs/current/ddl-constraints.html)
