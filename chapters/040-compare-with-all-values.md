| [Previous: Compare with ANY Value](039-compare-with-any-value.md) | [All chapters](./) | [Next: Create a Table from Query Results](./041-create-table-from-query-results.md) |
| --- | :---: | ---: |

# 040 - Compare with ALL Values

**Course section:** Subqueries and set comparisons  
**Prerequisites:** Chapter 039 - Compare with ANY Value  
**Core idea:** A comparison with ALL succeeds only when it is true for every value returned by a subquery.

## Require every comparison to pass

~~~sql
SELECT product_name, price
FROM products
WHERE price > ALL (
    SELECT price FROM products
    WHERE category_id = 4
      AND price IS NOT NULL
);
~~~

For non-null numbers, this requires the price to be greater than the largest returned price.

## Read ALL with its operator

- `> ALL (...)` means greater than every returned value.
- `< ALL (...)` means less than every returned value.
- `= ALL (...)` means equal to every returned value.
- `<> ALL (...)` means unequal to every returned value.

ANY needs one successful comparison. ALL needs every comparison to succeed.

## Empty sets and nulls

In standard SQL set logic, a condition with ALL over an empty set is true because there is no returned value that contradicts it. Check that the subquery returns the intended rows.

Null comparisons can produce an unknown result. Exclude nulls if they should not participate:

~~~sql
SELECT salary
FROM employees
WHERE salary > ALL (
    SELECT salary FROM employees
    WHERE department_id = 8
      AND salary IS NOT NULL
);
~~~

## Common mistakes

- Confusing > ALL with > ANY.
- Forgetting that one high value can make > ALL harder to satisfy.
- Treating null as a numeric value.
- Ignoring empty subquery results.

## Solved review questions

1. **When does ALL succeed?** When every comparison is true.
2. **What does > ALL mean for non-null numbers?** Greater than the largest returned value.
3. **How is ALL different from ANY?** ALL requires every comparison; ANY requires one.
4. **What is the standard empty-set behavior?** The ALL comparison is true, so confirm that an empty result is intended.

## Solved exercises

### Exercise 1 - Exceed every price in a category

~~~sql
SELECT item_name, price
FROM items
WHERE price > ALL (
    SELECT price FROM items
    WHERE category_id = 3 AND price IS NOT NULL
);
~~~

The item must cost more than every known price in category 3.

### Exercise 2 - Fall below every threshold

~~~sql
SELECT learner_id, score
FROM attempts
WHERE score < ALL (
    SELECT threshold FROM course_thresholds
    WHERE threshold IS NOT NULL
);
~~~

The score must be lower than each returned threshold.

### Exercise 3 - Understand equality with ALL

~~~sql
SELECT region_code
FROM shipments
WHERE region_code = ALL (
    SELECT required_region_code FROM shipment_rules
);
~~~

A region code can match every rule only if all returned rule values equal it.

### Exercise 4 - Evaluate a numeric set

For values 12, 18, and 25, the condition `amount > ALL (...)` requires an amount greater than 25. An amount of 26 passes; 25 fails.

## Solved coding challenge - Outlast every team estimate

~~~sql
SELECT project_name, estimated_days
FROM projects
WHERE estimated_days > ALL (
    SELECT estimated_days FROM projects
    WHERE team_id = 12
      AND estimated_days IS NOT NULL
)
ORDER BY estimated_days;
~~~

Each returned project exceeds every estimate from team 12.

## Further practice

Find the earliest arrival time that is earlier than every non-null arrival time recorded for a particular route.

| [Previous: Compare with ANY Value](039-compare-with-any-value.md) | [All chapters](./) | [Next: Create a Table from Query Results](./041-create-table-from-query-results.md) |
| --- | :---: | ---: |

## References

- [ALL subquery expression](https://www.postgresql.org/docs/current/functions-subquery.html)
