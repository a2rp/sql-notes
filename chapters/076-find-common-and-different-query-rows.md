| [Previous: Practice SQL with Complete Examples](./075-practice-sql-with-complete-examples.md) | [All chapters](./) | [Next: Use Subqueries to Answer Layered Questions](./077-use-subqueries-to-answer-layered-questions.md) |
| --- | :---: | ---: |

# 076 - Find Common and Different Query Rows

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 075 - Practice SQL with Complete Examples  
**Core idea:** Set operators compare compatible query results. INTERSECT returns rows present in both results, while EXCEPT returns rows from the first result that are absent from the second.

## INTERSECT finds shared rows

~~~sql
SELECT email FROM newsletter_signups
INTERSECT
SELECT email FROM event_registrations;
~~~

This returns email values found in both query results. Like UNION, both SELECT statements need the same number of columns in corresponding positions, with compatible data types.

## EXCEPT finds rows missing from the second result

~~~sql
SELECT email FROM newsletter_signups
EXCEPT
SELECT email FROM event_registrations;
~~~

This returns signups absent from the event registrations result. The left query defines the starting set, so switching the SELECT statements changes the result.

## Compare complete rows

~~~sql
SELECT city, country FROM current_offices
INTERSECT
SELECT city, country FROM planned_offices;
~~~

Both values are compared as a row pair. A matching city with a different country does not make the complete row equal.

## Duplicates and ordering

INTERSECT and EXCEPT commonly return distinct rows. Support for ALL variants varies by database. Add ORDER BY after the complete set expression:

~~~sql
SELECT product_id FROM store_a
EXCEPT
SELECT product_id FROM store_b
ORDER BY product_id;
~~~

Do not rely on an order unless you specify one.

## Database syntax differences

PostgreSQL and SQL Server support INTERSECT and EXCEPT. Oracle uses MINUS for the difference operation. MySQL supports INTERSECT and EXCEPT in newer versions, beginning with MySQL 8.0.31. Microsoft Access does not provide these operators in its Access SQL dialect. Check your database and version. A NOT EXISTS or JOIN pattern can express similar logic when an operator is unavailable.

## Common mistakes

- Reversing the EXCEPT inputs and changing which side is kept.
- Returning a different number of columns from the two queries.
- Comparing values with incompatible types or meanings.
- Expecting duplicates to remain.
- Assuming every database supports the same operator names.

## Solved review questions

1. **What does INTERSECT return?** Distinct rows present in both query results.
2. **What does EXCEPT return?** Rows from the first result that are absent from the second.
3. **Does changing EXCEPT order matter?** Yes, the left query is the starting set.
4. **Can every SQL database use these operators?** No. Support and names vary by product and version.
5. **How do you sort the result?** Put ORDER BY after the final query.

## Solved exercises

### Exercise 1 - Find learners in both activities

~~~sql
SELECT learner_id FROM course_attendance
INTERSECT
SELECT learner_id FROM quiz_attempts;
~~~

This returns learners with both an attendance row and a quiz attempt.

### Exercise 2 - Find products absent from a sale

~~~sql
SELECT product_id FROM catalog_products
EXCEPT
SELECT product_id FROM sale_products;
~~~

The result contains catalog products not listed among sale products.

### Exercise 3 - Compare compound values

~~~sql
SELECT city, country FROM registered_addresses
INTERSECT
SELECT city, country FROM delivery_addresses;
~~~

Only identical city-country pairs appear in both results.

### Exercise 4 - Rewrite EXCEPT when unavailable

~~~sql
SELECT a.product_id
FROM catalog_products AS a
WHERE NOT EXISTS (
    SELECT 1
    FROM sale_products AS b
    WHERE b.product_id = a.product_id
);
~~~

This returns catalog products with no matching sale row.

## Solved coding challenge - Find members who have not borrowed a book

~~~sql
SELECT member_id FROM members
EXCEPT
SELECT member_id FROM loans
ORDER BY member_id;
~~~

The first query supplies all member IDs. The second supplies IDs with loans. EXCEPT leaves members who have never borrowed a book.

## Further practice

Find customers present in both an email list and a purchase table, then find customers in the email list but missing from the purchase table. Verify the set operators supported by your database.

| [Previous: Practice SQL with Complete Examples](./075-practice-sql-with-complete-examples.md) | [All chapters](./) | [Next: Use Subqueries to Answer Layered Questions](./077-use-subqueries-to-answer-layered-questions.md) |
| --- | :---: | ---: |

## References

- [Combining queries with UNION, INTERSECT, EXCEPT](https://www.postgresql.org/docs/current/queries-union.html)
