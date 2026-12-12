| [Previous: Read Query Plans and Improve SQL Performance](./085-read-query-plans-and-improve-sql-performance.md) | [All chapters](./) | [Next: Manage Schema Changes, Migrations, and Backups](./087-manage-schema-changes-migrations-and-backups.md) |
| --- | :---: | ---: |

# 086 - Create Stored Functions, Triggers, and Error Handling

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 085 - Read Query Plans and Improve SQL Performance  
**Core idea:** Stored routines keep reusable work near the data, triggers respond to table events, and error handling makes failures visible. Their syntax and behavior are database-specific.

## Stored functions and procedures

A stored function typically returns a value or table and can often be used in an expression. A stored procedure is usually invoked as a command and may perform a sequence of operations. The exact distinction varies by database.

PostgreSQL-style scalar function:

~~~sql
CREATE FUNCTION add_tax(subtotal NUMERIC, rate NUMERIC)
RETURNS NUMERIC
LANGUAGE SQL
AS $$
    SELECT subtotal * (1 + rate);
$$;

SELECT add_tax(100.00, 0.08) AS total;
~~~

This example returns `108.00`. Function declaration, language, parameter modes, and invocation syntax differ among products.

Use a routine when it makes a repeated database operation clearer or supports a deliberate API boundary. Avoid hiding surprising side effects in a function that looks like a simple calculation.

## Triggers respond to table changes

A trigger runs in response to an event such as INSERT, UPDATE, or DELETE. A common use is recording an audit event. Trigger timing and row-level syntax vary.

Illustrative PostgreSQL-style trigger function:

~~~sql
CREATE FUNCTION record_product_price_change()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO product_price_audit
        (product_id, old_price, new_price, changed_at)
    VALUES
        (OLD.product_id, OLD.price, NEW.price, CURRENT_TIMESTAMP);
    RETURN NEW;
END;
$$;
~~~

~~~sql
CREATE TRIGGER products_price_audit
AFTER UPDATE OF price ON products
FOR EACH ROW
WHEN (OLD.price IS DISTINCT FROM NEW.price)
EXECUTE FUNCTION record_product_price_change();
~~~

The trigger records a row only when the price changes. Audit requirements may need additional information such as the acting database user or request identity. Do not assume a database login always represents the human who initiated the request.

Triggers can make writes harder to understand because extra work happens implicitly. Document them, keep them focused, and test all affected write paths.

## Handle errors in a controlled way

A database error should not be silently converted into success. Applications should report safe, useful messages while preserving diagnostic details in protected logs. Stored routine exception syntax is vendor-specific.

Conceptual pseudocode:

~~~text
BEGIN TRANSACTION
    perform the related database changes
    COMMIT
ON ERROR
    ROLLBACK
    record safe diagnostic details
    return or raise an error to the caller
~~~

For a database that supports block exception handling, use its documented `EXCEPTION`, handler, or `TRY/CATCH` form. Avoid returning success after a partial write.

## Prefer constraints for data rules

Use a `NOT NULL`, `CHECK`, `UNIQUE`, or foreign-key constraint when it can express a data invariant. Constraints are visible to the database and apply to writes from different clients. Triggers are useful for behavior that cannot be represented clearly by a constraint, not as a default replacement for constraints.

## Test routine behavior

Test ordinary inputs, boundary values, missing related rows, duplicate requests, and failure paths. For triggers, verify inserts, updates that change a value, updates that keep a value, and deletes if the trigger handles them. Verify that a failed operation leaves data in a known state.

## Solved review questions

1. **How does a function commonly differ from a procedure?** A function commonly returns a value and may be usable in an expression; a procedure is commonly called as a command. Details vary by system.
2. **What starts a trigger?** A configured database event, often an INSERT, UPDATE, or DELETE on a table.
3. **Why can triggers make debugging harder?** They perform work implicitly when a table event occurs.
4. **Should an error handler hide a failed write and return success?** No. The caller must be able to distinguish success from failure.

## Solved exercises

1. **A calculation is repeated in many reports. What database feature could centralize it?** A clearly named function may centralize the calculation, provided its data and side-effect behavior are understood.
2. **A product price change needs an audit record. What feature can capture every database update path?** An update trigger can record the old and new values, with appropriate actor identity and tests.
3. **A rule says quantity must never be negative. Should it be checked only in application code?** No. A database CHECK constraint is a stronger shared invariant when supported by the chosen schema.

## Solved coding challenge

Create a PostgreSQL-style function that returns an item's price including a supplied tax rate, then call it for a price of 50 and a rate of 10 percent.

~~~sql
CREATE FUNCTION price_with_tax(item_price NUMERIC, tax_rate NUMERIC)
RETURNS NUMERIC
LANGUAGE SQL
AS $$
    SELECT item_price * (1 + tax_rate);
$$;

SELECT price_with_tax(50.00, 0.10) AS total_price;
~~~

The result is `55.00`. This routine has no side effects; other databases use different syntax for creating and invoking functions.

| [Previous: Read Query Plans and Improve SQL Performance](./085-read-query-plans-and-improve-sql-performance.md) | [All chapters](./) | [Next: Manage Schema Changes, Migrations, and Backups](./087-manage-schema-changes-migrations-and-backups.md) |
| --- | :---: | ---: |

## References

- [PL/pgSQL functions and triggers](https://www.postgresql.org/docs/current/plpgsql.html)
