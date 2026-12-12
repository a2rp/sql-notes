| [Previous: Compare Rows with a SELF JOIN](033-compare-rows-with-a-self-join.md) | [All chapters](./) | [Next: Keep Duplicate Rows with UNION ALL](035-keep-duplicate-results-with-union-all.md) |
| --- | :---: | ---: |

# 034 - Combine Query Results with UNION

**Course section:** Combining query results  
**Prerequisites:** Chapter 033 - Compare Rows with a SELF JOIN  
**Core idea:** `UNION` stacks rows from separate SELECT queries and removes duplicate result rows.

## When to combine result sets

Use `UNION` when two queries describe the same kind of information from different sources. For example, current and former members may live in separate tables, but both results can be displayed as one list.

A union stacks rows vertically. It does not match columns between tables like a join does.

## The basic shape

~~~sql
SELECT display_name, email
FROM current_members
UNION
SELECT display_name, email
FROM former_members;
~~~

Each SELECT must return the same number of columns. Corresponding columns need compatible data types, and they must appear in the same order. The output column names come from the first SELECT.

## Duplicate rows are removed

Suppose both tables contain the same name and email. `UNION` returns that identical pair once.

~~~sql
SELECT city, country
FROM current_offices
UNION
SELECT city, country
FROM planned_offices;
~~~

Duplicate checking applies to the complete selected row. These are different rows if either selected value differs:

~~~sql
SELECT city, country FROM current_offices
UNION
SELECT city, country FROM planned_offices;
~~~

A repeated city with a different country is retained because the whole pair is not a duplicate.

## Choose columns deliberately

Use matching aliases to make the two halves easy to compare. Aliases from the first SELECT label the final result.

~~~sql
SELECT item_name AS label, unit_price AS amount
FROM products
UNION
SELECT service_name, hourly_rate
FROM services;
~~~

The second SELECT does not need to repeat the aliases, but its columns must have compatible meanings and types. A text label should align with text, and a numeric amount with numeric values.

## Sort the combined result

Put one `ORDER BY` after the final SELECT to sort the complete union:

~~~sql
SELECT city AS place FROM current_offices
UNION
SELECT city FROM planned_offices
ORDER BY place;
~~~

An `ORDER BY` inside a union branch is generally not useful for sorting the combined output. Use the final ordering clause.

## Add a source label

A constant column can show where each row came from. Keep the label type compatible across both SELECT statements:

~~~sql
SELECT member_name, 'Current' AS membership_status
FROM current_members
UNION
SELECT member_name, 'Former'
FROM former_members
ORDER BY membership_status, member_name;
~~~

Because the status is part of each result row, a current and former row with the same name are no longer duplicates.

## UNION compared with JOIN

- `UNION` adds rows from compatible result sets.
- `JOIN` adds columns by matching related rows.
- Use `UNION` for similar records from separate sources.
- Use `JOIN` when you need details from related tables on the same row.

## Common mistakes

- Returning a different number of columns in one branch.
- Reversing the meaning or order of corresponding columns.
- Combining incompatible types without an intentional conversion.
- Expecting duplicate rows to remain. Use `UNION ALL` when every row should be preserved.
- Sorting each branch and expecting that to sort the final result.

## Solved review questions

1. **What does UNION do?** It stacks compatible query results and removes duplicate complete rows.
2. **Do the SELECT statements need identical column names?** No. They need equal column counts and compatible corresponding types. The first SELECT supplies output labels.
3. **Does UNION compare only the first column for duplicates?** No. It compares the complete selected row.
4. **How do you sort the final result?** Add one `ORDER BY` after the last SELECT.

## Solved exercises

### Exercise 1 - Combine two reading lists

~~~sql
SELECT title, author
FROM available_books
UNION
SELECT title, author
FROM donated_books;
~~~

This returns each distinct title-author pair once.

### Exercise 2 - Include a source label

~~~sql
SELECT email, 'Subscriber' AS source
FROM subscribers
UNION
SELECT email, 'Customer'
FROM customers;
~~~

The source column explains each email's origin. If one email appears in both sources, the two labeled rows remain distinct.

### Exercise 3 - Return one column with a stable label

~~~sql
SELECT neighborhood AS area
FROM active_routes
UNION
SELECT neighborhood
FROM proposed_routes
ORDER BY area;
~~~

The first SELECT defines the output label, and the final clause sorts all areas.

### Exercise 4 - Explain why the results differ

~~~sql
SELECT product_name FROM store_a
UNION
SELECT product_name FROM store_b;
~~~

This removes repeated product names. Replacing `UNION` with `UNION ALL` preserves repeated names.

## Solved coding challenge - Build a combined event list

Return a distinct list of event names and dates from in-person and online events, with a source label, sorted by date and name.

~~~sql
SELECT event_name, event_date, 'In person' AS event_type
FROM in_person_events
UNION
SELECT event_name, event_date, 'Online'
FROM online_events
ORDER BY event_date, event_name;
~~~

Each branch returns three compatible columns in the same order. The source label makes otherwise identical events distinguishable, and the final ordering applies to the combined result.

| [Previous: Compare Rows with a SELF JOIN](033-compare-rows-with-a-self-join.md) | [All chapters](./) | [Next: Keep Duplicate Rows with UNION ALL](035-keep-duplicate-results-with-union-all.md) |
| --- | :---: | ---: |

## References

- [UNION](https://www.postgresql.org/docs/current/queries-union.html)
