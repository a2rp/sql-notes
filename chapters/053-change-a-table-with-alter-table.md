| [Previous: Remove a Table Safely](./052-remove-a-table-safely.md) | [All chapters](./) | [Next: Protect Data with Constraints](./054-protect-data-with-constraints.md) |
| --- | :---: | ---: |

# 053 - Change a Table with ALTER TABLE

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 052 - Remove a Table Safely  
**Core idea:** ALTER TABLE changes an existing table's structure, with syntax that varies across database products.

## Add a column

~~~sql
ALTER TABLE books
ADD publication_year INTEGER;
~~~

The new column may be NULL for existing rows unless a default or other database rule applies.

## Change a column definition

Changing type, length, or nullability uses different syntax in each product. SQL Server commonly uses:

~~~sql
ALTER TABLE books
ALTER COLUMN title VARCHAR(250) NOT NULL;
~~~

MySQL commonly uses MODIFY or CHANGE:

~~~sql
ALTER TABLE books
MODIFY title VARCHAR(250) NOT NULL;
~~~

Check dialect documentation before running schema changes.

## Rename and remove columns

Some systems use a form like:

~~~sql
ALTER TABLE books
DROP COLUMN temporary_note;
~~~

Rename syntax differs considerably. A migration tool or documented ALTER TABLE form is usually safer than assuming a universal command.

## Add a constraint

~~~sql
ALTER TABLE books
ADD CONSTRAINT uq_books_isbn UNIQUE (isbn);
~~~

Before adding a constraint, inspect existing data. Duplicate or invalid rows can make the change fail.

## Plan changes carefully

Schema changes can lock tables, rewrite data, or affect applications. Test migrations on a safe copy, back up important data, and consider deployment order when application code also changes.

## Common mistakes

- Copying ALTER syntax from a different database.
- Making a column NOT NULL before filling existing missing values.
- Adding a unique constraint while duplicates exist.
- Dropping a column that application code still uses.
- Treating a schema change as a harmless display change.

## Solved review questions

1. **What does ALTER TABLE do?** Changes an existing table definition.
2. **Is column-alter syntax portable?** No, it differs among products.
3. **What should happen before adding a constraint?** Check and correct existing data.
4. **Why test migrations?** They can affect data, application behavior, availability, and locks.

## Solved exercises

### Exercise 1 - Add a description

~~~sql
ALTER TABLE products
ADD description VARCHAR(500);
~~~

This adds a nullable description column in systems using this syntax.

### Exercise 2 - Add a unique constraint

~~~sql
ALTER TABLE members
ADD CONSTRAINT uq_members_email UNIQUE (email);
~~~

Existing duplicate emails must be resolved first.

### Exercise 3 - Remove a no-longer-used column

~~~sql
ALTER TABLE products
DROP COLUMN legacy_code;
~~~

Run only after confirming no application or report depends on the column.

### Exercise 4 - Make a required column non-null

First fill missing values, then use the product-specific ALTER COLUMN or MODIFY syntax to apply NOT NULL.

## Solved coding challenge - Add a membership renewal date

~~~sql
ALTER TABLE memberships
ADD renewal_date DATE;
~~~

Then inspect the existing records and populate valid dates as needed before adding any NOT NULL requirement. The staged approach avoids a failed migration when old rows lack values.

## Further practice

Plan a migration that renames a column used by an application. Include a compatibility period so the database and application are not deployed in an unsafe order.

| [Previous: Remove a Table Safely](./052-remove-a-table-safely.md) | [All chapters](./) | [Next: Protect Data with Constraints](./054-protect-data-with-constraints.md) |
| --- | :---: | ---: |

## References

- [ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
