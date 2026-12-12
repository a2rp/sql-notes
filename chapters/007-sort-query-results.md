| [Previous: Filter Rows with WHERE](006-filter-rows-with-where.md) | [All chapters](./) | [Next: Combine Conditions with AND](008-combine-conditions-with-and.md) |
| --- | :---: | ---: |

# 007 - Sort Query Results

**Course section:** Reading data  
**Prerequisites:** Chapter 006 - Filter Rows with WHERE  
**Core idea:** `ORDER BY` requests a predictable order for returned rows.

## Sort in ascending order

Add `ORDER BY` after `FROM` or `WHERE`. Ascending order is the default:

~~~sql
SELECT title, author
FROM books
ORDER BY title;
~~~

Text is sorted according to the database's collation. Numbers are sorted numerically, and dates chronologically.

~~~sql
SELECT title, available_copies
FROM books
ORDER BY available_copies;
~~~

## Choose descending order

Use `DESC` to reverse the order. `ASC` can be written to make the default explicit:

~~~sql
SELECT title, available_copies
FROM books
ORDER BY available_copies DESC;
~~~

~~~sql
SELECT title
FROM books
ORDER BY title ASC;
~~~

## Sort by more than one column

List sort keys in priority order. SQL uses the next key to order rows tied on the earlier key:

~~~sql
SELECT category, title
FROM books
ORDER BY category ASC, title ASC;
~~~

This groups categories alphabetically and then sorts titles within each category.

## Filter first, then order the result

`ORDER BY` follows `WHERE` in a query:

~~~sql
SELECT title, available_copies
FROM books
WHERE available_copies > 0
ORDER BY available_copies DESC, title ASC;
~~~

This asks for books with available copies, arranged from the largest count to the smallest, with titles used to break ties.

## A result has no guaranteed order without ORDER BY

Rows can appear in different orders after changes to data, indexes, or query plans. If order matters to a person or application, state it explicitly.

## Solved review

1. **What does `ORDER BY title` mean?** Arrange the result by title in ascending order.
2. **Which keyword reverses the order?** `DESC`.
3. **How are ties handled in a multi-column order?** The next listed sort key is considered.
4. **Is a table's physical row order guaranteed?** No. Request order in the query.

## Solved exercises

### Exercise 1: List titles alphabetically

~~~sql
SELECT title
FROM books
ORDER BY title ASC;
~~~

### Exercise 2: List branches by city, reverse alphabetically

~~~sql
SELECT branch_name, city
FROM branches
ORDER BY city DESC;
~~~

### Exercise 3: Show the fewest available copies first

~~~sql
SELECT title, available_copies
FROM books
ORDER BY available_copies ASC;
~~~

### Exercise 4: Sort loans by newest date, then identifier

~~~sql
SELECT loan_id, loan_date
FROM loans
ORDER BY loan_date DESC, loan_id ASC;
~~~

## Solved coding challenge

Prepare a branch directory that sorts first by city and then by branch name:

~~~sql
SELECT branch_name, city
FROM branches
ORDER BY city ASC, branch_name ASC;
~~~

The second sort key gives a stable readable order for branches in the same city.

| [Previous: Filter Rows with WHERE](006-filter-rows-with-where.md) | [All chapters](./) | [Next: Combine Conditions with AND](008-combine-conditions-with-and.md) |
| --- | :---: | ---: |

## References

- [ORDER BY](https://www.postgresql.org/docs/current/queries-order.html)
