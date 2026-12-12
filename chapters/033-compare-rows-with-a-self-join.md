| [Previous: Keep Matched and Unmatched Rows with FULL JOIN](032-keep-matched-and-unmatched-rows-with-full-join.md) | [All chapters](./) | [Next: Combine Query Results with UNION](034-combine-query-results-with-union.md) |
| --- | :---: | ---: |

# 033 - Compare Rows with a SELF JOIN

**Course section:** Combining data  
**Prerequisites:** Chapter 032 - Keep Matched and Unmatched Rows with FULL JOIN  
**Core idea:** A self join reads the same table twice, using different aliases to compare related rows.

## A table can relate to itself

Imagine an `employees` table where each employee row can store the identifier of their manager:

| employee_id | employee_name | manager_id |
| ---: | --- | ---: |
| 1 | Amara | `NULL` |
| 2 | Bilal | 1 |
| 3 | Chitra | 1 |
| 4 | Dev | 2 |

Both the employee and manager are stored in `employees`. The `manager_id` points to another row's `employee_id`.

## Give each table occurrence a different alias

~~~sql
SELECT worker.employee_name AS employee,
       manager.employee_name AS manager
FROM employees AS worker
INNER JOIN employees AS manager
  ON worker.manager_id = manager.employee_id;
~~~

`worker` and `manager` refer to two uses of the same table. The join condition connects an employee's manager identifier to another employee's identifier.

The inner join omits top-level employees with no manager. Use a left join to keep them:

~~~sql
SELECT worker.employee_name AS employee,
       manager.employee_name AS manager
FROM employees AS worker
LEFT JOIN employees AS manager
  ON worker.manager_id = manager.employee_id;
~~~

## Compare records in pairs

A self join can compare other relationships too. For example, two events can share the same venue:

~~~sql
SELECT first_event.event_name,
       second_event.event_name,
       first_event.venue_id
FROM events AS first_event
JOIN events AS second_event
  ON first_event.venue_id = second_event.venue_id
 AND first_event.event_id < second_event.event_id;
~~~

The final condition avoids pairing a row with itself and avoids returning both pair orders. This assumes event identifiers uniquely order the pairs.

## Avoid duplicate pair output

When joining rows from one table to itself, every pair can appear in both directions unless a condition chooses one direction. Use a key comparison such as `<` or `>` when the question is about unique pairs. Use `<>` if both directions are meaningful.

## Solved review

1. **What is a self join?** A join that uses the same table more than once.
2. **Why are aliases needed?** They distinguish the separate table roles in the query.
3. **Why use `LEFT JOIN` for the employee and manager example?** It keeps employees who have no manager.
4. **How can a comparison avoid pairing a row with itself?** Require the first key to be less than or greater than the second key.

## Solved exercises

### Exercise 1: Show each employee and manager

~~~sql
SELECT e.employee_name AS employee,
       m.employee_name AS manager
FROM employees AS e
JOIN employees AS m
  ON e.manager_id = m.employee_id;
~~~

### Exercise 2: Keep employees without a manager

~~~sql
SELECT e.employee_name AS employee,
       m.employee_name AS manager
FROM employees AS e
LEFT JOIN employees AS m
  ON e.manager_id = m.employee_id;
~~~

### Exercise 3: Find employees reporting to employee 2

~~~sql
SELECT e.employee_name
FROM employees AS e
JOIN employees AS m
  ON e.manager_id = m.employee_id
WHERE m.employee_id = 2;
~~~

### Exercise 4: Find distinct pairs of events at the same venue

~~~sql
SELECT a.event_name, b.event_name, a.venue_id
FROM events AS a
JOIN events AS b
  ON a.venue_id = b.venue_id
 AND a.event_id < b.event_id;
~~~

## Solved coding challenge

Create an organization chart showing employees and their manager names, including the highest-level employee who has no manager:

~~~sql
SELECT employee.employee_id,
       employee.employee_name AS employee,
       manager.employee_name AS manager
FROM employees AS employee
LEFT JOIN employees AS manager
  ON employee.manager_id = manager.employee_id
ORDER BY employee.employee_id;
~~~

The left join preserves every employee. A null manager name indicates that the employee has no matching manager row.

| [Previous: Keep Matched and Unmatched Rows with FULL JOIN](032-keep-matched-and-unmatched-rows-with-full-join.md) | [All chapters](./) | [Next: Combine Query Results with UNION](034-combine-query-results-with-union.md) |
| --- | :---: | ---: |

## References

- [Join tables to themselves](https://www.postgresql.org/docs/current/queries-table-expressions.html)
