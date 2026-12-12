| [Previous: Combine Query Results with UNION](034-combine-query-results-with-union.md) | [All chapters](./) | [Next: Group Rows for Summary Reports](./036-group-rows-for-summary-reports.md) |
| --- | :---: | ---: |

# 035 - Keep Every Result Row with UNION ALL

**Course section:** Combining query results  
**Prerequisites:** Chapter 034 - Combine Query Results with UNION  
**Core idea:** UNION ALL stacks compatible SELECT results and preserves every row, including duplicates.

## Preserve every occurrence

~~~sql
SELECT product_name FROM warehouse_a
UNION ALL
SELECT product_name FROM warehouse_b;
~~~

A product listed in both warehouses appears twice. This is useful for transactions, attendance, event logs, and any report where repeated occurrences matter.

Both SELECT statements must return the same number of columns in the same logical order, with compatible data types. Output column names come from the first SELECT.

## Label each source

~~~sql
SELECT order_id, total, 'Online' AS channel FROM online_orders
UNION ALL
SELECT order_id, total, 'Store' FROM store_orders
ORDER BY order_id;
~~~

The label makes each row's origin clear. The final ORDER BY sorts the combined results. Without ORDER BY, row order is not guaranteed.

## UNION and UNION ALL

UNION removes duplicate complete rows. UNION ALL preserves them and often does less work because it does not need duplicate removal. Choose based on the desired result.

## Common mistakes

- Expecting UNION ALL to remove duplicate records.
- Returning mismatched column counts or data types.
- Putting values with different meanings in the same column position.
- Assuming input order will be preserved.

## Solved review questions

1. **What does UNION ALL preserve?** Every input row, including duplicates.
2. **What must match between branches?** Column count, order, and compatible types.
3. **How can source be identified?** Add a constant text label to each SELECT.
4. **How is final order specified?** With one ORDER BY after the last SELECT.

## Solved exercises

### Exercise 1 - Combine sales

~~~sql
SELECT sale_id, sale_date, amount FROM weekday_sales
UNION ALL
SELECT sale_id, sale_date, amount FROM weekend_sales;
~~~

Every sale remains in the result.

### Exercise 2 - Keep repeated skills

~~~sql
SELECT skill_name FROM team_one_skills
UNION ALL
SELECT skill_name FROM team_two_skills;
~~~

A shared skill appears for both source occurrences.

### Exercise 3 - Label support channels

~~~sql
SELECT ticket_id, 'Email' AS channel FROM email_tickets
UNION ALL
SELECT ticket_id, 'Chat' FROM chat_tickets;
~~~

Each ticket has its source channel.

### Exercise 4 - Sort across sources

~~~sql
SELECT item_name, created_at FROM source_a
UNION ALL
SELECT item_name, created_at FROM source_b
ORDER BY created_at, item_name;
~~~

The final ordering applies to both inputs.

## Solved coding challenge - Build an activity feed

~~~sql
SELECT user_id, event_time, 'Login' AS event_type FROM login_events
UNION ALL
SELECT user_id, event_time, 'Purchase' FROM purchase_events
ORDER BY event_time;
~~~

This combines both event types, keeps every event, and orders the feed chronologically.

## Further practice

Try combining two message tables by sender, timestamp, and message text. Keep repeated messages, add a source label, and order the combined result by timestamp.

| [Previous: Combine Query Results with UNION](034-combine-query-results-with-union.md) | [All chapters](./) | [Next: Group Rows for Summary Reports](./036-group-rows-for-summary-reports.md) |
| --- | :---: | ---: |

## References

- [UNION ALL](https://www.postgresql.org/docs/current/queries-union.html)
