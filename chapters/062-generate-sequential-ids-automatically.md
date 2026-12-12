| [Previous: Create an Index for Faster Lookups](./061-create-an-index-for-faster-lookups.md) | [All chapters](./) | [Next: Store and Compare Dates Correctly](./063-store-and-compare-dates-correctly.md) |
| --- | :---: | ---: |

# 062 - Generate Sequential IDs Automatically

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 061 - Create an Index for Faster Lookups  
**Core idea:** Identity or auto-increment features let the database generate numeric identifiers, with syntax specific to each product.

## Common dialect forms

MySQL:

~~~sql
CREATE TABLE members (
    member_id INT AUTO_INCREMENT PRIMARY KEY,
    member_name VARCHAR(120) NOT NULL
);
~~~

SQL Server:

~~~sql
CREATE TABLE members (
    member_id INT IDENTITY(1, 1) PRIMARY KEY,
    member_name VARCHAR(120) NOT NULL
);
~~~

PostgreSQL identity column:

~~~sql
CREATE TABLE members (
    member_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    member_name VARCHAR(120) NOT NULL
);
~~~

These declarations are not interchangeable. Use the syntax supported by the selected database and version.

## Insert without the generated value

~~~sql
INSERT INTO members (member_name)
VALUES ('Nila Rao');
~~~

The database generates member_id. Many systems let you retrieve the generated identifier with a product-specific function or RETURNING clause.

## IDs are identifiers, not counts

Generated values can have gaps after rollbacks, deletions, or failed inserts. Do not assume they form a gapless sequence or represent the number of rows.

## Common mistakes

- Using AUTO_INCREMENT in a database that expects IDENTITY or another syntax.
- Supplying generated IDs manually without an explicit reason.
- Assuming values never have gaps.
- Treating an ID as a measure of chronology or business meaning.

## Solved review questions

1. **What does an identity feature do?** Generates a value for a column when a row is inserted.
2. **Is syntax portable?** No.
3. **Are generated IDs guaranteed gapless?** No.
4. **Should IDs encode business meaning?** Usually not; keep identifiers stable and separate from business fields.

## Solved exercises

### Exercise 1 - MySQL generated key

~~~sql
CREATE TABLE books (
    book_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(200) NOT NULL
);
~~~

MySQL generates book_id when omitted.

### Exercise 2 - SQL Server generated key

~~~sql
CREATE TABLE books (
    book_id INT IDENTITY(1, 1) PRIMARY KEY,
    title VARCHAR(200) NOT NULL
);
~~~

The sequence starts at one and increments by one.

### Exercise 3 - Insert a row without an ID

~~~sql
INSERT INTO books (title)
VALUES ('A Practical SQL Journal');
~~~

The database supplies the key.

### Exercise 4 - Explain an ID gap

If row 4 was rolled back or deleted, seeing IDs 1, 2, 3, 5 does not imply corruption. Generated identifiers are not intended to be gapless.

## Solved coding challenge - Define an auto-keyed catalog

MySQL form:

~~~sql
CREATE TABLE catalog_items (
    item_id INT AUTO_INCREMENT PRIMARY KEY,
    item_name VARCHAR(150) NOT NULL,
    item_code VARCHAR(40) NOT NULL UNIQUE
);
~~~

Each item receives a generated identifier, while item_code remains a separate unique business value.

## Further practice

Create the same table using the identity syntax for your chosen database. Identify how your driver returns the generated key after an insert.

| [Previous: Create an Index for Faster Lookups](./061-create-an-index-for-faster-lookups.md) | [All chapters](./) | [Next: Store and Compare Dates Correctly](./063-store-and-compare-dates-correctly.md) |
| --- | :---: | ---: |

## References

- [Identity columns](https://www.postgresql.org/docs/current/ddl-identity-columns.html)
