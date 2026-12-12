| [Previous: Analyze Rows with Window Functions](./079-analyze-rows-with-window-functions.md) | [All chapters](./) | [Next: Design Relational Schemas and Normalize Data](./081-design-relational-schemas-and-normalize-data.md) |
| --- | :---: | ---: |

# 080 - Protect Multi-Step Changes with Transactions

**Course section:** Extended SQL querying and practical database engineering  
**Prerequisites:** Chapter 079 - Analyze Rows with Window Functions  
**Core idea:** A transaction groups database operations so they can be committed together or rolled back when the work cannot safely finish.

## Start, commit, or roll back

~~~sql
BEGIN;

UPDATE accounts
SET balance = balance - 50
WHERE account_id = 10;

UPDATE accounts
SET balance = balance + 50
WHERE account_id = 22;

COMMIT;
~~~

The changes become permanent together when COMMIT succeeds. If a required step fails before commit, use ROLLBACK:

~~~sql
ROLLBACK;
~~~

Transaction-start syntax varies. MySQL also uses START TRANSACTION; SQL Server commonly uses BEGIN TRANSACTION; PostgreSQL accepts BEGIN or START TRANSACTION.

## Why transactions matter

A bank transfer has two related changes. If only the withdrawal succeeds, the data becomes inconsistent. A transaction makes the pair one unit of work, subject to the database's transaction and storage-engine behavior.

## ACID as a guide

- Atomicity: all transaction work succeeds or is rolled back as a unit.
- Consistency: constraints and rules remain satisfied.
- Isolation: concurrent transactions are controlled according to an isolation level.
- Durability: committed changes survive failures according to the database's guarantees and configuration.

ACID behavior depends on the database product, storage engine, settings, and transaction type.

## Savepoints

A savepoint marks a point inside a transaction:

~~~sql
BEGIN;
UPDATE orders SET status = 'reviewing' WHERE order_id = 42;
SAVEPOINT before_note;
UPDATE orders SET internal_note = 'Checked' WHERE order_id = 42;
ROLLBACK TO SAVEPOINT before_note;
COMMIT;
~~~

The status change remains, while the note change is undone. Savepoint syntax and behavior differ across systems.

## Isolation and concurrent work

Isolation levels control what one transaction can observe while other transactions change data. Common names include READ COMMITTED, REPEATABLE READ, and SERIALIZABLE. Availability and exact behavior vary. Higher isolation can reduce anomalies but may increase blocking or retries.

## Autocommit and database differences

Many drivers or databases commit each standalone statement automatically unless a transaction is opened. Some DDL statements implicitly commit in certain products. Storage engines may differ in transactional support. Confirm behavior before assuming rollback can undo a command.

## Common mistakes

- Forgetting COMMIT or ROLLBACK and leaving a transaction open.
- Committing after an intermediate step failed.
- Assuming all DDL can be rolled back in every database.
- Holding locks longer than needed.
- Assuming the same isolation-level name has identical behavior everywhere.

## Solved review questions

1. **What does COMMIT do?** Makes the transaction's changes permanent.
2. **What does ROLLBACK do?** Cancels uncommitted changes in the transaction.
3. **What is a savepoint?** A named point to which part of an open transaction can be rolled back.
4. **What does isolation control?** How concurrent transactions observe one another's work.
5. **Can every database roll back DDL?** No, behavior varies and some DDL can cause implicit commits.

## Solved exercises

### Exercise 1 - Safely update two related rows

~~~sql
BEGIN;
UPDATE inventory SET quantity = quantity - 1 WHERE product_id = 7;
INSERT INTO shipment_items (shipment_id, product_id) VALUES (501, 7);
COMMIT;
~~~

Commit only if both statements succeed. Otherwise roll back. Use the transaction syntax and error handling supported by the application driver.

### Exercise 2 - Undo a mistaken uncommitted change

~~~sql
BEGIN;
UPDATE products SET price = 0 WHERE product_id = 8;
ROLLBACK;
~~~

The uncommitted update is cancelled in a transactional table and session.

### Exercise 3 - Use a savepoint

~~~sql
BEGIN;
UPDATE tasks SET status = 'started' WHERE task_id = 20;
SAVEPOINT after_status;
UPDATE tasks SET estimate_hours = -1 WHERE task_id = 20;
ROLLBACK TO SAVEPOINT after_status;
COMMIT;
~~~

The second update is undone while the status update remains.

### Exercise 4 - Explain an open transaction risk

A long-running transaction may retain locks or old row versions and interfere with other work. Keep transaction scope short and close it on both success and failure.

## Solved coding challenge - Transfer credits atomically

~~~sql
BEGIN;

UPDATE wallets
SET credits = credits - 25
WHERE wallet_id = 3
  AND credits >= 25;

UPDATE wallets
SET credits = credits + 25
WHERE wallet_id = 9;

COMMIT;
~~~

A production implementation must verify that exactly one source wallet row was updated before crediting the destination. If validation fails, roll back instead of committing. Use the transaction API and error handling of the target driver.

## Further practice

Design a transaction for reserving the final seat in a class. Decide how your query prevents two concurrent users from claiming the same seat and what the application does if the update affects zero rows.

| [Previous: Analyze Rows with Window Functions](./079-analyze-rows-with-window-functions.md) | [All chapters](./) | [Next: Design Relational Schemas and Normalize Data](./081-design-relational-schemas-and-normalize-data.md) |
| --- | :---: | ---: |

## References

- [Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
