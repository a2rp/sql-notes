| [Previous: Back Up a Database](./050-back-up-a-database.md) | [All chapters](./) | [Next: Remove a Table Safely](./052-remove-a-table-safely.md) |
| --- | :---: | ---: |

# 051 - Create a Table with a Clear Schema

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 050 - Back Up a Database  
**Core idea:** CREATE TABLE defines a table's columns, data types, and optional constraints.

## Define columns and types

~~~sql
CREATE TABLE books (
    book_id INTEGER,
    title VARCHAR(200),
    published_year INTEGER
);
~~~

Each column has a name and a type. Exact type names and size rules vary by database.

## Add a primary key and required values

~~~sql
CREATE TABLE members (
    member_id INTEGER PRIMARY KEY,
    member_name VARCHAR(120) NOT NULL,
    email VARCHAR(254) UNIQUE
);
~~~

A primary key identifies each row. NOT NULL requires a value. UNIQUE prevents duplicate non-null values according to the database's behavior.

## Define relationships

~~~sql
CREATE TABLE loans (
    loan_id INTEGER PRIMARY KEY,
    member_id INTEGER NOT NULL,
    book_id INTEGER NOT NULL,
    loaned_on DATE NOT NULL,
    FOREIGN KEY (member_id) REFERENCES members(member_id),
    FOREIGN KEY (book_id) REFERENCES books(book_id)
);
~~~

The referenced tables and candidate key columns must exist and use compatible types. Some systems require a referenced key to be indexed or unique.

## Add a default

~~~sql
CREATE TABLE tasks (
    task_id INTEGER PRIMARY KEY,
    task_name VARCHAR(160) NOT NULL,
    status VARCHAR(20) DEFAULT 'new'
);
~~~

The default is used when an INSERT omits that column. It does not replace an explicitly supplied NULL unless the database or constraint rejects it.

## Database-specific identity columns

Auto-generated key syntax differs: common systems use IDENTITY, AUTO_INCREMENT, SERIAL, or identity columns. Choose the syntax for your database and do not assume INTEGER PRIMARY KEY auto-generates in every product.

## Common mistakes

- Choosing a data type too small or incompatible with real values.
- Forgetting a primary key.
- Declaring a relationship before the referenced key exists.
- Assuming auto-increment syntax is portable.
- Relying on a default instead of understanding nullability.

## Solved review questions

1. **What does CREATE TABLE define?** A table's columns, types, and optional constraints.
2. **What is a primary key for?** Uniquely identifying each row.
3. **When is a DEFAULT used?** When an INSERT omits the column, subject to database behavior.
4. **Is identity syntax identical everywhere?** No.

## Solved exercises

### Exercise 1 - Create a categories table

~~~sql
CREATE TABLE categories (
    category_id INTEGER PRIMARY KEY,
    category_name VARCHAR(80) NOT NULL UNIQUE
);
~~~

The key identifies each category; names are required and unique.

### Exercise 2 - Create a table with a date

~~~sql
CREATE TABLE appointments (
    appointment_id INTEGER PRIMARY KEY,
    guest_name VARCHAR(100) NOT NULL,
    appointment_date DATE NOT NULL
);
~~~

The date has a date type rather than being stored as arbitrary text.

### Exercise 3 - Add a foreign key

~~~sql
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    product_name VARCHAR(120) NOT NULL,
    category_id INTEGER,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);
~~~

A non-null category_id must match an existing category. NULL is allowed here because the column was not declared NOT NULL.

### Exercise 4 - Add a default status

~~~sql
CREATE TABLE messages (
    message_id INTEGER PRIMARY KEY,
    body VARCHAR(500) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'queued'
);
~~~

An omitted status receives `queued`.

## Solved coding challenge - Create a course registration schema

~~~sql
CREATE TABLE courses (
    course_id INTEGER PRIMARY KEY,
    course_title VARCHAR(160) NOT NULL UNIQUE
);

CREATE TABLE registrations (
    registration_id INTEGER PRIMARY KEY,
    learner_name VARCHAR(120) NOT NULL,
    course_id INTEGER NOT NULL,
    registered_on DATE NOT NULL,
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
~~~

The course must be created before registrations because registrations reference it. Use the database-specific generated-key syntax if IDs should be assigned automatically.

## Further practice

Add a CHECK constraint to reject negative capacity and a DEFAULT for a new course's publication status.

| [Previous: Back Up a Database](./050-back-up-a-database.md) | [All chapters](./) | [Next: Remove a Table Safely](./052-remove-a-table-safely.md) |
| --- | :---: | ---: |

## References

- [CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
