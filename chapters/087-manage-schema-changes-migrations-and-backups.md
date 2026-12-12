| [Previous: Create Stored Functions, Triggers, and Error Handling](./086-create-stored-functions-triggers-and-error-handling.md) | [All chapters](./) | [Next: Compare SQL Dialects and Choose Portable Patterns](./088-compare-sql-dialects-and-choose-portable-patterns.md) |
| --- | :---: | ---: |

# 087 - Manage Schema Changes, Migrations, and Backups

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 086 - Create Stored Functions, Triggers, and Error Handling  
**Core idea:** Migrations describe intentional database changes over time. Backups are useful only when they can be restored and verified.

## What a migration records

A migration is a versioned change to a database schema or data. It may create a table, add a column, backfill values, or add a constraint. A migration history lets a team determine which changes have already been applied.

Example migration to add a status with a safe rollout:

~~~sql
ALTER TABLE orders
ADD COLUMN status VARCHAR(20);

UPDATE orders
SET status = 'pending'
WHERE status IS NULL;

ALTER TABLE orders
ALTER COLUMN status SET NOT NULL;
~~~

The final command is PostgreSQL-style syntax. Other systems use different syntax for altering constraints and columns. On a large live table, backfills and constraint validation may need separate staged changes.

## Make each migration deliberate

Before applying a migration:

1. Review the target database and current schema version.
2. Identify its effect on existing rows and application code.
3. Estimate locks, runtime, storage, and deployment order.
4. Test on a copy with representative data.
5. Capture a backup or recovery point appropriate to the system.
6. Apply once and verify the resulting schema and data.

Keep migrations in source control. Do not edit an already-applied migration as though it had never run. Add a new migration to correct or extend it.

## Plan application compatibility

For changes used by a deployed application, a staged rollout can reduce failures:

1. Add a nullable column or compatible schema feature.
2. Deploy code that can work with both old and new representations.
3. Backfill existing data in manageable batches if needed.
4. Verify completeness and add stricter constraints.
5. Remove the old representation only after no deployed code depends on it.

The exact sequence depends on the system and deployment process. Coordinate schema changes with code that reads and writes the affected fields.

## Rollback is not always a reverse command

Some migrations can be reversed structurally. Data removed by a migration cannot necessarily be reconstructed. Before a destructive change, plan whether recovery means a reverse migration, a restore, or a forward fix. A tested restore is often safer than assuming a down migration can recover lost data.

## Backups and restore tests

A backup is a copy of data and, depending on the method, schema and transaction state. Backup tools and commands differ by database and hosting setup. Store backups separately from the database they protect, restrict access, and follow retention rules.

A recovery plan should answer:

- What data and schema are included?
- How frequently are backups taken?
- How long are they retained?
- Who can restore them?
- How long does a restore take?
- How much recent data could be lost after an incident?

Practice restoring into a separate test environment. Check that tables, constraints, indexes, and representative records are present, and that the application can connect. A backup that has never been restored is unverified.

## Solved review questions

1. **What is a migration?** A versioned, repeatable record of a schema or data change.
2. **Why should an applied migration not be silently rewritten?** Different environments may have already applied the original version, causing them to diverge.
3. **Can every migration be safely reversed?** No. Some data changes destroy information that a reverse schema change cannot recreate.
4. **How do you know a backup works?** Restore it into a separate environment and verify its contents and usability.

## Solved exercises

1. **A new required field must be added to a table with existing rows. What is a safer sequence?** Add it compatibly, populate existing rows, verify the backfill, and only then enforce a required constraint using the database's supported syntax.
2. **A migration deletes old records. What should be planned first?** Confirm retention requirements, take a suitable recovery point, test the migration, and decide how deleted records could be recovered.
3. **A backup job reports success, but no restore has been attempted. Is recovery confirmed?** No. Perform a test restore and validate the result.

## Solved coding challenge

Write a PostgreSQL-style migration that adds a nullable `tracking_code` to shipments and a unique index for non-null tracking codes.

~~~sql
ALTER TABLE shipments
ADD COLUMN tracking_code VARCHAR(80);

CREATE UNIQUE INDEX idx_shipments_tracking_code
ON shipments (tracking_code)
WHERE tracking_code IS NOT NULL;
~~~

The partial index allows multiple shipments without a tracking code while keeping supplied codes unique. Partial index support and migration locking differ across products; validate this migration on a database copy first.

| [Previous: Create Stored Functions, Triggers, and Error Handling](./086-create-stored-functions-triggers-and-error-handling.md) | [All chapters](./) | [Next: Compare SQL Dialects and Choose Portable Patterns](./088-compare-sql-dialects-and-choose-portable-patterns.md) |
| --- | :---: | ---: |

## References

- [Backup and restore](https://www.postgresql.org/docs/current/backup.html)
