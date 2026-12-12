| [Previous: Connect to a Hosted Database](./068-connect-to-a-hosted-database.md) | [All chapters](./) | [Next: Recognize SQL Keywords and Their Roles](./070-recognize-sql-keywords-and-their-roles.md) |
| --- | :---: | ---: |

# 069 - Choose SQL Data Types with Care

**Course section:** SQL types and reference  
**Prerequisites:** Chapter 068 - Connect to a Hosted Database  
**Core idea:** A data type controls which values a column can store and which operations make sense for it.

## Whole and decimal numbers

Common numeric categories include:
- Integer types for whole numbers.
- Exact decimal types for values where fixed precision matters, such as currency.
- Approximate floating-point types for scientific measurements where small rounding differences are acceptable.

~~~sql
CREATE TABLE invoices (
    invoice_id INTEGER PRIMARY KEY,
    quantity INTEGER NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL
);
~~~

The DECIMAL precision and scale here allow up to ten digits total, with two after the decimal point, subject to product rules.

## Text types

CHAR stores fixed-length text in many systems. VARCHAR stores variable-length text up to a configured limit. Large text types have product-specific names and behavior.

~~~sql
CREATE TABLE contacts (
    contact_id INTEGER PRIMARY KEY,
    country_code CHAR(2) NOT NULL,
    email VARCHAR(254) NOT NULL
);
~~~

Choose a limit based on the domain, not an arbitrary tiny value.

## Date and time types

DATE stores a date. TIME stores a time of day. DATETIME or TIMESTAMP store a date-time value, with differences in time-zone and range behavior across systems.

## Binary and boolean types

Binary types store bytes. Boolean-like values may use BOOLEAN, BIT, or another product-specific representation. Verify how the driver maps these values.

## Type names differ

Types such as TEXT, NUMBER, NVARCHAR, SERIAL, and DATETIME have different availability and meanings by engine. Check your database's type reference and migration behavior.

## Common mistakes

- Storing dates or numbers as text.
- Using approximate floating-point for exact currency arithmetic.
- Choosing a length that truncates legitimate values.
- Assuming type names or ranges are identical across products.
- Ignoring character encoding and collation for text.

## Solved review questions

1. **Which type suits currency?** An exact decimal type with an appropriate precision and scale.
2. **Should a date be stored as text?** Usually no, use a date type for reliable date operations.
3. **Is VARCHAR identical everywhere?** No, size limits and storage rules vary.
4. **What should guide type selection?** Valid domain values, needed operations, precision, and target database behavior.

## Solved exercises

### Exercise 1 - Model a score

~~~sql
CREATE TABLE quiz_scores (
    score_id INTEGER PRIMARY KEY,
    score DECIMAL(5, 2) NOT NULL
);
~~~

A decimal type preserves fractional score values.

### Exercise 2 - Store a calendar day

~~~sql
CREATE TABLE holidays (
    holiday_id INTEGER PRIMARY KEY,
    holiday_date DATE NOT NULL
);
~~~

A date type supports date comparisons.

### Exercise 3 - Choose fixed and variable text

A two-character country code can use CHAR(2); a variable email address can use VARCHAR with a suitable length.

### Exercise 4 - Avoid float for money

Use DECIMAL or the database's appropriate exact numeric type for invoice amounts. Floating-point can produce rounding artifacts.

## Solved coding challenge - Design a product table

~~~sql
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    sku VARCHAR(40) NOT NULL,
    product_name VARCHAR(180) NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL,
    quantity INTEGER NOT NULL,
    available_from DATE
);
~~~

The schema separates text, exact money, whole count, and optional date. Add uniqueness and nonnegative checks according to the business rules.

## Further practice

For each field in a small event registration form, choose a type and explain its allowed values, precision, and nullability.

| [Previous: Connect to a Hosted Database](./068-connect-to-a-hosted-database.md) | [All chapters](./) | [Next: Recognize SQL Keywords and Their Roles](./070-recognize-sql-keywords-and-their-roles.md) |
| --- | :---: | ---: |

## References

- [Data types](https://www.postgresql.org/docs/current/datatype.html)
