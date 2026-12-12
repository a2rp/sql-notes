| [Previous: Generate Sequential IDs Automatically](./062-generate-sequential-ids-automatically.md) | [All chapters](./) | [Next: Create Reusable Read-Only Views](./064-create-reusable-read-only-views.md) |
| --- | :---: | ---: |

# 063 - Store and Compare Dates Correctly

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 062 - Generate Sequential IDs Automatically  
**Core idea:** Use date and time data types for dates, and use explicit ranges so comparisons remain predictable.

## Choose a suitable type

Common types include DATE for a calendar date, TIME for a time of day, and TIMESTAMP or DATETIME for a date and time. Names, supported ranges, precision, time-zone behavior, and storage rules vary across databases.

~~~sql
CREATE TABLE appointments (
    appointment_id INTEGER PRIMARY KEY,
    guest_name VARCHAR(120) NOT NULL,
    appointment_date DATE NOT NULL,
    starts_at TIME
);
~~~

Avoid storing dates as arbitrary text when date operations are needed.

## Insert date values

~~~sql
INSERT INTO appointments (appointment_id, guest_name, appointment_date, starts_at)
VALUES (1, 'Ari Sen', '2026-07-18', '14:30:00');
~~~

ISO-style year-month-day text is widely understood for date literals, but parameter binding is preferable in applications.

## Filter a date range

~~~sql
SELECT order_id, order_date
FROM orders
WHERE order_date >= '2026-01-01'
  AND order_date < '2026-02-01';
~~~

The inclusive start and exclusive end form handles timestamp values safely, including times on the final calendar day.

## Date functions vary

Current-date expressions, date arithmetic, extraction functions, and format operations are database-specific. Use the built-in functions for your engine and prefer typed parameters over formatted strings.

## Time zones matter

A timestamp may represent local time or an instant in UTC depending on the type and product. Decide how the application and database represent time zones, and convert consistently at system boundaries.

## Common mistakes

- Comparing formatted date strings instead of date values.
- Using BETWEEN with a date-time end that accidentally excludes late-day records.
- Mixing local timestamps and UTC without a clear policy.
- Assuming date arithmetic syntax is portable.
- Losing precision during conversion.

## Solved review questions

1. **Which type is suitable for a calendar day?** DATE.
2. **Why use an exclusive end boundary?** It includes all times before the next period without inventing a last timestamp.
3. **Is date arithmetic identical in all SQL products?** No.
4. **Why define a time-zone policy?** To avoid inconsistent interpretation of timestamps.

## Solved exercises

### Exercise 1 - Find orders in January

~~~sql
SELECT order_id
FROM orders
WHERE order_date >= '2026-01-01'
  AND order_date < '2026-02-01';
~~~

This includes every timestamp during January.

### Exercise 2 - Find records on one calendar date

For a DATE column:

~~~sql
SELECT appointment_id
FROM appointments
WHERE appointment_date = '2026-07-18';
~~~

For a timestamp column, use a day range instead.

### Exercise 3 - Store only a date

~~~sql
CREATE TABLE holidays (
    holiday_id INTEGER PRIMARY KEY,
    holiday_name VARCHAR(100) NOT NULL,
    holiday_date DATE NOT NULL
);
~~~

No time-of-day value is needed for this model.

### Exercise 4 - Avoid a partial final day

Instead of `order_date <= '2026-01-31'` on a timestamp, use `order_date < '2026-02-01'` with the desired lower bound.

## Solved coding challenge - Report a full month of shipments

~~~sql
SELECT shipment_id, shipped_at
FROM shipments
WHERE shipped_at >= '2026-05-01'
  AND shipped_at < '2026-06-01'
ORDER BY shipped_at;
~~~

The half-open interval captures every time in May while avoiding assumptions about timestamp precision.

## Further practice

Write start and end parameters for a quarterly report. Make the end exclusive and decide what time-zone convention the stored timestamp follows.

| [Previous: Generate Sequential IDs Automatically](./062-generate-sequential-ids-automatically.md) | [All chapters](./) | [Next: Create Reusable Read-Only Views](./064-create-reusable-read-only-views.md) |
| --- | :---: | ---: |

## References

- [Date and time types](https://www.postgresql.org/docs/current/datatype-datetime.html)
