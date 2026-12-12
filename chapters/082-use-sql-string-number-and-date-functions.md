| [Previous: Design Relational Schemas and Normalize Data](./081-design-relational-schemas-and-normalize-data.md) | [All chapters](./) | [Next: Use Truncate, Temporary Tables, and Upserts](./083-use-truncate-temporary-tables-and-upserts.md) |
| --- | :---: | ---: |

# 082 - Use SQL String, Number, and Date Functions

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 081 - Design Relational Schemas and Normalize Data  
**Core idea:** Built-in functions transform text, numbers, and date values. Function names and exact behavior can differ between database products.

## Transform text

Common string operations include changing letter case, trimming surrounding spaces, finding text length, and taking part of a string. Examples below use common names; verify support and syntax for your database.

~~~sql
SELECT UPPER(first_name) AS name_upper,
       LOWER(email) AS email_lower,
       TRIM(display_name) AS clean_name,
       CHAR_LENGTH(display_name) AS name_length
FROM members;
~~~

SUBSTRING syntax differs. A common form is:

~~~sql
SELECT SUBSTRING(product_code, 1, 3) AS code_prefix
FROM products;
~~~

Concatenation also varies: use CONCAT in many products, `||` in PostgreSQL and standard-style SQL, and often `+` in SQL Server. Watch how NULL operands behave.

## Calculate numeric values

~~~sql
SELECT product_name,
       ROUND(price, 2) AS rounded_price,
       ABS(price_change) AS change_magnitude
FROM products;
~~~

Other common numeric functions include CEILING or CEIL, FLOOR, MOD, and POWER. Names, return types, and rounding rules vary.

For currency calculations, use an exact decimal type and a deliberate rounding rule. Do not assume ROUND handles every accounting policy automatically.

## Work with dates and times

~~~sql
SELECT order_id,
       EXTRACT(YEAR FROM ordered_at) AS order_year
FROM orders;
~~~

EXTRACT is supported by many systems, but date-part functions and interval arithmetic differ. SQL Server commonly uses DATEPART and DATEADD. MySQL provides functions such as YEAR and DATE_ADD. Prefer typed date parameters and half-open date ranges for reports.

## Convert types explicitly

CAST is widely used:

~~~sql
SELECT CAST(quantity AS DECIMAL(10, 2)) AS quantity_decimal
FROM inventory;
~~~

Conversion may fail or lose precision if the source cannot be represented. TRY_CAST and SAFE_CAST are product-specific options for handling invalid conversions.

## Combine with NULL handling

~~~sql
SELECT COALESCE(NULLIF(TRIM(phone_number), ''), 'Not provided') AS phone_display
FROM contacts;
~~~

NULLIF returns NULL when its two arguments compare equal. COALESCE chooses the first non-null value. This example treats blank or whitespace-only input as missing.

## Common mistakes

- Copying a function name from another SQL dialect.
- Treating text numbers as numeric values without checking conversion errors.
- Rounding approximate floating-point amounts for financial records.
- Ignoring NULL behavior in concatenation or calculations.
- Formatting a date as text and then trying to sort it chronologically.

## Solved review questions

1. **Why use CHAR_LENGTH or similar functions?** To measure text length according to the database's character rules.
2. **Why prefer DECIMAL for exact amounts?** It represents fixed decimal precision more predictably than approximate floating point.
3. **Is date-part syntax universal?** No.
4. **What does CAST do?** Converts an expression to a requested type when conversion is valid.
5. **How can blank text be treated as missing?** Normalize it with trimming and NULLIF, then apply COALESCE if appropriate.

## Solved exercises

### Exercise 1 - Normalize email case

~~~sql
SELECT LOWER(TRIM(email)) AS normalized_email
FROM members;
~~~

The result removes surrounding whitespace and converts letters to lower case. Whether to store normalized values is a separate design decision.

### Exercise 2 - Round a reported amount

~~~sql
SELECT ROUND(total_amount, 2) AS displayed_total
FROM invoices;
~~~

This rounds the displayed result to two decimal places. Preserve the original exact amount and apply the correct accounting policy.

### Exercise 3 - Extract a year

~~~sql
SELECT EXTRACT(YEAR FROM paid_at) AS paid_year
FROM payments;
~~~

Use the date-part syntax supported by your database.

### Exercise 4 - Convert text to a number

~~~sql
SELECT CAST(quantity_text AS INTEGER) AS quantity
FROM import_rows;
~~~

This works only for values valid as integers. Validate or use a safe conversion feature if invalid text is possible.

## Solved coding challenge - Create a cleaned contact report

~~~sql
SELECT contact_id,
       UPPER(TRIM(first_name)) AS first_name,
       LOWER(TRIM(email)) AS email,
       COALESCE(NULLIF(TRIM(phone), ''), 'Not provided') AS phone_display
FROM contacts
ORDER BY LOWER(TRIM(first_name));
~~~

The query cleans presentation values, replaces blank phone values, and sorts by normalized first name. String functions and collation rules should be checked in the target database.

## Further practice

Choose five functions from your database's reference, test them with ordinary, empty, and NULL values, and record the results and dialect-specific behavior.

| [Previous: Design Relational Schemas and Normalize Data](./081-design-relational-schemas-and-normalize-data.md) | [All chapters](./) | [Next: Use Truncate, Temporary Tables, and Upserts](./083-use-truncate-temporary-tables-and-upserts.md) |
| --- | :---: | ---: |

## References

- [Functions and operators](https://www.postgresql.org/docs/current/functions.html)
