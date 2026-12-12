| [Previous: Label Results with Aliases](026-label-results-with-aliases.md) | [All chapters](./) | [Next: Combine Related Tables with Joins](028-combine-related-tables-with-joins.md) |
| --- | :---: | ---: |

# 027 - Solve a Query Alias Challenge

**Course section:** Building readable queries  
**Prerequisites:** Chapter 026 - Label Results with Aliases  
**Core idea:** Use column and table aliases to make a query's result easy to read without changing stored schema.

## Challenge setup

Assume a `workshop_bookings` table has these columns:

| column | meaning |
| --- | --- |
| `booking_id` | unique booking number |
| `attendee_name` | person's name |
| `workshop_title` | selected session |
| `fee_amount` | fee recorded for the booking |
| `booking_status` | current status |

The report should show each attendee and workshop, rename the fee heading to `amount_due`, and include only confirmed bookings with a positive fee.

## Build the solution in steps

First select the required values:

~~~sql
SELECT attendee_name, workshop_title, fee_amount
FROM workshop_bookings;
~~~

Then label the output column and use a short table alias:

~~~sql
SELECT wb.attendee_name,
       wb.workshop_title,
       wb.fee_amount AS amount_due
FROM workshop_bookings AS wb;
~~~

Finally filter the rows and sort the report:

~~~sql
SELECT wb.attendee_name,
       wb.workshop_title,
       wb.fee_amount AS amount_due
FROM workshop_bookings AS wb
WHERE wb.booking_status = 'confirmed'
  AND wb.fee_amount > 0
ORDER BY wb.workshop_title, wb.attendee_name;
~~~

The aliases only affect names inside this query and the output heading. They do not alter table definitions or stored data.

## Common alias errors

### Forgetting a comma

Incorrect:

~~~sql
SELECT attendee_name workshop_title
FROM workshop_bookings;
~~~

Correct:

~~~sql
SELECT attendee_name, workshop_title
FROM workshop_bookings;
~~~

### Referring to a table by its old name after aliasing

When an alias is declared, use it consistently:

~~~sql
SELECT wb.attendee_name
FROM workshop_bookings AS wb;
~~~

## Solved review

1. **Does `amount_due` become a new stored column?** No. It is only a result label.
2. **What does `wb` represent?** The `workshop_bookings` table within this query.
3. **Which filters define the report?** The booking is confirmed and its fee is greater than zero.
4. **Why is a comma needed between selected expressions?** It separates result columns.

## Solved exercises

### Exercise 1: Rename a member name in the result

~~~sql
SELECT member_name AS reader_name
FROM members;
~~~

### Exercise 2: Use a table alias for books

~~~sql
SELECT b.title
FROM books AS b;
~~~

### Exercise 3: Give a count a clear label

~~~sql
SELECT COUNT(*) AS total_books
FROM books;
~~~

### Exercise 4: Correct a report query

~~~sql
SELECT b.title AS book_title, b.available_copies AS stock_count
FROM books AS b
WHERE b.available_copies > 0;
~~~

## Solved coding challenge

Write the full workshop report described in the challenge setup:

~~~sql
SELECT wb.attendee_name AS attendee,
       wb.workshop_title AS session,
       wb.fee_amount AS amount_due
FROM workshop_bookings AS wb
WHERE wb.booking_status = 'confirmed'
  AND wb.fee_amount > 0
ORDER BY wb.workshop_title, wb.attendee_name;
~~~

The query returns only the requested bookings, gives each result column a useful label, and sorts sessions before attendee names.

| [Previous: Label Results with Aliases](026-label-results-with-aliases.md) | [All chapters](./) | [Next: Combine Related Tables with Joins](028-combine-related-tables-with-joins.md) |
| --- | :---: | ---: |

## References

- [SELECT aliases](https://www.postgresql.org/docs/current/sql-select.html)
