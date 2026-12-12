| [Previous: Check Related Rows with EXISTS](038-check-related-rows-with-exists.md) | [All chapters](./) | [Next: Compare with ALL Values](./040-compare-with-all-values.md) |
| --- | :---: | ---: |

# 039 - Compare with ANY Value

**Course section:** Subqueries and set comparisons  
**Prerequisites:** Chapter 038 - Check Related Rows with EXISTS  
**Core idea:** A comparison with ANY succeeds if it is true for at least one value returned by a subquery.

## Compare against a set

~~~sql
SELECT product_name, price
FROM products
WHERE price > ANY (
    SELECT price
    FROM products
    WHERE category_id = 4
);
~~~

A product qualifies if its price is greater than at least one price in category 4. It does not need to exceed every price.

## Understand the operator

- `= ANY (...)` matches at least one value and is similar to IN.
- `> ANY (...)` means greater than at least one value.
- `< ANY (...)` means less than at least one value.

The operator determines what “match” means.

## Filter null values when appropriate

Null is not an ordinary number. If null values are irrelevant, exclude them in the subquery:

~~~sql
SELECT item_name
FROM items
WHERE price > ANY (
    SELECT price FROM items
    WHERE category_id = 4
      AND price IS NOT NULL
);
~~~

## Common mistakes

- Reading > ANY as greater than every value. That is > ALL.
- Comparing values with incompatible types.
- Treating null as zero.
- Forgetting that ANY compares with the subquery's returned values.

## Solved review questions

1. **When does ANY succeed?** When at least one comparison is true.
2. **What is = ANY similar to?** IN.
3. **Does > ANY require beating the maximum?** No, exceeding one value is enough.
4. **How can irrelevant nulls be excluded?** Add IS NOT NULL inside the subquery.

## Solved exercises

### Exercise 1 - Exceed at least one budget

~~~sql
SELECT item_name, price
FROM items
WHERE price > ANY (
    SELECT budget FROM team_budgets
    WHERE budget IS NOT NULL
);
~~~

The price must exceed at least one known budget.

### Exercise 2 - Match any target score

~~~sql
SELECT learner_id, score
FROM attempts
WHERE score = ANY (
    SELECT target_score FROM assessment_targets
);
~~~

A score qualifies when it equals at least one target.

### Exercise 3 - Beat at least one regional delivery time

~~~sql
SELECT route_id, delivery_hours
FROM routes
WHERE delivery_hours < ANY (
    SELECT delivery_hours FROM routes
    WHERE region = 'North'
);
~~~

The route must be faster than at least one returned North-region route.

### Exercise 4 - Match a featured category

~~~sql
SELECT product_id, product_name
FROM products
WHERE category_id = ANY (
    SELECT category_id FROM featured_categories
);
~~~

This selects products whose category matches a returned featured category.

## Solved coding challenge - Compare project estimates

~~~sql
SELECT project_name, estimated_days
FROM projects
WHERE estimated_days > ANY (
    SELECT estimated_days
    FROM projects
    WHERE team_id = 12
      AND estimated_days IS NOT NULL
)
ORDER BY estimated_days;
~~~

Each selected project is longer than at least one estimate belonging to team 12.

## Further practice

Find books priced lower than at least one book in a selected genre. Handle null prices explicitly.

| [Previous: Check Related Rows with EXISTS](038-check-related-rows-with-exists.md) | [All chapters](./) | [Next: Compare with ALL Values](./040-compare-with-all-values.md) |
| --- | :---: | ---: |

## References

- [ANY and SOME subquery expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
