| [Previous: Protect Data with Constraints](./054-protect-data-with-constraints.md) | [All chapters](./) | [Next: Prevent Duplicate Values with UNIQUE](./056-prevent-duplicate-values-with-unique.md) |
| --- | :---: | ---: |

# 055 - Require Values with NOT NULL

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 054 - Protect Data with Constraints  
**Core idea:** NOT NULL prevents a column from storing a NULL value.

## Declare a required column

~~~sql
CREATE TABLE learners (
    learner_id INTEGER PRIMARY KEY,
    learner_name VARCHAR(120) NOT NULL,
    email VARCHAR(254) NOT NULL
);
~~~

An INSERT must provide a non-null value for both required columns unless a default supplies one. An empty string is not NULL; whether it is acceptable is a separate rule.

## NULL is different from an empty value

- NULL means the value is missing or unknown.
- An empty string is a text value with zero characters.
- Zero is a numeric value.
- A blank-looking date is not a valid substitute.

If a name must contain non-whitespace characters, NOT NULL alone may not enforce that rule. A CHECK constraint can help, with trimming functions varying by database.

## Change an existing column

Before applying NOT NULL, existing rows must have a non-null value. Fill or remove invalid records, then use your database's ALTER TABLE syntax.

~~~sql
UPDATE learners
SET email = 'unknown@example.invalid'
WHERE email IS NULL;
~~~

Use a truthful and appropriate value. Do not invent fake data for real customer records merely to make a migration pass.

## DEFAULT does not always mean required

A default can supply a value when the INSERT omits the column, but explicit NULL may still be accepted unless NOT NULL is present:

~~~sql
CREATE TABLE messages (
    message_id INTEGER PRIMARY KEY,
    status VARCHAR(20) NOT NULL DEFAULT 'queued'
);
~~~

## Common mistakes

- Assuming NOT NULL prevents empty strings or whitespace.
- Writing `= NULL` instead of `IS NULL`.
- Adding NOT NULL before handling existing nulls.
- Treating placeholder data as genuine.
- Assuming an omitted column and an explicit NULL behave identically.

## Solved review questions

1. **What does NOT NULL reject?** A SQL NULL value.
2. **Is an empty string NULL?** No.
3. **Can a default make a column non-null by itself?** Not necessarily. Add NOT NULL when required.
4. **What should precede a NOT NULL migration?** Inspect and correctly resolve existing null rows.

## Solved exercises

### Exercise 1 - Require a contact name

~~~sql
CREATE TABLE contacts (
    contact_id INTEGER PRIMARY KEY,
    full_name VARCHAR(150) NOT NULL
);
~~~

The database rejects a null full_name.

### Exercise 2 - Find rows that need cleanup

~~~sql
SELECT learner_id
FROM learners
WHERE email IS NULL;
~~~

This locates existing null email values.

### Exercise 3 - Distinguish null from blank

~~~sql
SELECT contact_id
FROM contacts
WHERE phone_number IS NULL;
~~~

This finds missing values, not empty strings. A separate condition is needed to check blank text.

### Exercise 4 - Require a defaulted status

~~~sql
CREATE TABLE jobs (
    job_id INTEGER PRIMARY KEY,
    status VARCHAR(20) NOT NULL DEFAULT 'waiting'
);
~~~

Omitting status supplies waiting; explicit NULL is rejected.

## Solved coding challenge - Require a valid product name

~~~sql
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    product_name VARCHAR(160) NOT NULL,
    sku VARCHAR(40) NOT NULL
);
~~~

This prevents null names and SKUs. If whitespace-only names are also invalid, add an appropriate CHECK using the functions supported by the chosen database.

## Further practice

Write a migration plan for making a profile's display name required. Include how you will review and resolve old rows before changing the schema.

| [Previous: Protect Data with Constraints](./054-protect-data-with-constraints.md) | [All chapters](./) | [Next: Prevent Duplicate Values with UNIQUE](./056-prevent-duplicate-values-with-unique.md) |
| --- | :---: | ---: |

## References

- [NOT NULL constraint](https://www.postgresql.org/docs/current/ddl-constraints.html)
