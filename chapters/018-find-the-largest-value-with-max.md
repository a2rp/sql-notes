| [Previous: Find Minimum and Maximum Values](017-find-minimum-and-maximum-values.md) | [All chapters](./) | [Next: Count Rows and Values](019-count-rows-and-values.md) |
| --- | :---: | ---: |

# 018 - Find the Largest Value with MAX

**Course section:** Summarizing data  
**Prerequisites:** Chapter 017 - Find Minimum and Maximum Values  
**Core idea:** `MAX(expression)` returns the highest non-null value from the rows being summarized.

## Find the highest number

~~~sql
SELECT MAX(available_copies)
FROM books;
~~~

The query returns one number: the largest known stock count. It does not return the book row that has that count.

## Filter the input rows

~~~sql
SELECT MAX(available_copies)
FROM books
WHERE category = 'Science';
~~~

The `WHERE` clause limits the books first. `MAX` then finds the largest count among the matching rows.

## Find the row or rows with the maximum

To show the book details as well as the maximum, compare each count with a subquery that calculates the maximum:

~~~sql
SELECT title, available_copies
FROM books
WHERE available_copies = (
    SELECT MAX(available_copies)
    FROM books
);
~~~

This can return more than one book if several tie for the maximum.

## MAX also works with ordered values

For a date column, `MAX` gives the latest known date:

~~~sql
SELECT MAX(loan_date)
FROM loans;
~~~

For text, the result follows the database's collation rules. Prefer numeric and date examples when explaining real-world maximums.

## Empty input and NULL

`MAX` skips null values. If the filtered input has no non-null values, the result is `NULL`. A `WHERE` filter that matches no rows therefore produces no meaningful largest value.

## Solved review

1. **Does `MAX` return the full row with the highest value?** No, it returns the highest value itself.
2. **Can `WHERE` limit the values being considered?** Yes.
3. **How can a query return all books tied for the largest stock?** Compare each count with a subquery using `MAX`.
4. **What does `MAX` do with null values?** It ignores them.

## Solved exercises

### Exercise 1: Find the highest copy count

~~~sql
SELECT MAX(available_copies)
FROM books;
~~~

### Exercise 2: Find the most recent loan date

~~~sql
SELECT MAX(loan_date)
FROM loans;
~~~

### Exercise 3: Find the highest identifier for Bengaluru members

~~~sql
SELECT MAX(member_id)
FROM members
WHERE city = 'Bengaluru';
~~~

### Exercise 4: Return all books tied for the highest stock

~~~sql
SELECT book_id, title, available_copies
FROM books
WHERE available_copies = (
    SELECT MAX(available_copies)
    FROM books
);
~~~

## Solved coding challenge

Show the title and count for every book tied for the greatest number of available copies in the Science category:

~~~sql
SELECT title, available_copies
FROM books
WHERE category = 'Science'
  AND available_copies = (
      SELECT MAX(available_copies)
      FROM books
      WHERE category = 'Science'
  );
~~~

The same category condition appears in the outer query and the subquery, so the displayed book and computed maximum use the same set.

| [Previous: Find Minimum and Maximum Values](017-find-minimum-and-maximum-values.md) | [All chapters](./) | [Next: Count Rows and Values](019-count-rows-and-values.md) |
| --- | :---: | ---: |

## References

- [MAX aggregate](https://www.postgresql.org/docs/current/functions-aggregate.html)
