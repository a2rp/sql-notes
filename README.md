# SQL Notes

A beginner-friendly, chapter-by-chapter course for learning SQL fundamentals and applying them to practical data tasks. The notes use original explanations and examples, with solved review questions, exercises, and coding challenges in every chapter.

## What you will learn

- Read, filter, sort, insert, update, and delete data.
- Summarize information with aggregate functions and grouping.
- Combine related tables and query results.
- Create databases, tables, keys, constraints, indexes, and views.
- Work with dates, data types, and generated identifiers.
- Use stored procedures and understand database-specific syntax.
- Write parameterized queries and recognize SQL injection risks.
- Compare common syntax used by MySQL, SQL Server, and Microsoft Access.

SQL syntax varies between database products. Each chapter calls out differences where they matter. Check examples against the database and driver you use.

## How to use these notes

1. Start with Chapter 001 and follow the chapters in order.
2. Read the explanation and type the examples into a disposable practice database.
3. Try each review question, exercise, and coding challenge before reading its solution.
4. Change sample values and write a second version of each query to check your understanding.
5. Use the Previous and Next links at the top and bottom of each chapter.

Some chapters demonstrate destructive commands such as DROP DATABASE, DROP TABLE, UPDATE, and DELETE. Run those examples only in a practice environment with disposable data. Back up data you need and verify the selected database before making changes.

## Course map

### Section 1 - SQL foundations and query conditions

- [001 - Ask Questions of Data with SQL](chapters/001-ask-questions-of-data-with-sql.md)
- [002 - Understand How SQL Works](chapters/002-understand-how-sql-works.md)
- [003 - Write Clear SQL Statements](chapters/003-write-clear-sql-statements.md)
- [004 - Read Rows with SELECT](chapters/004-read-rows-with-select.md)
- [005 - Remove Repeated Values from Results](chapters/005-remove-repeated-values-from-results.md)
- [006 - Filter Rows with WHERE](chapters/006-filter-rows-with-where.md)
- [007 - Sort Query Results](chapters/007-sort-query-results.md)
- [008 - Combine Conditions with AND](chapters/008-combine-conditions-with-and.md)
- [009 - Match Either Condition with OR](chapters/009-match-either-condition-with-or.md)
- [010 - Exclude Matches with NOT](chapters/010-exclude-matches-with-not.md)

### Section 2 - Change and limit data

- [011 - Add Rows with INSERT](chapters/011-add-rows-with-insert.md)
- [012 - Understand Missing Values with NULL](chapters/012-understand-missing-values-with-null.md)
- [013 - Change Rows with UPDATE](chapters/013-change-rows-with-update.md)
- [014 - Remove Rows with DELETE](chapters/014-remove-rows-with-delete.md)
- [015 - Limit Query Results](chapters/015-limit-query-results.md)

### Section 3 - Summaries, search, and aliases

- [016 - Summarize Data with Aggregate Functions](chapters/016-summarize-data-with-aggregate-functions.md)
- [017 - Find Minimum and Maximum Values](chapters/017-find-minimum-and-maximum-values.md)
- [018 - Find the Largest Value with MAX](chapters/018-find-the-largest-value-with-max.md)
- [019 - Count Rows and Values](chapters/019-count-rows-and-values.md)
- [020 - Add Values with SUM](chapters/020-add-values-with-sum.md)
- [021 - Calculate Average Values with AVG](chapters/021-calculate-average-values-with-avg.md)
- [022 - Search Text with LIKE](chapters/022-search-text-with-like.md)
- [023 - Use Wildcards to Match Text](chapters/023-use-wildcards-to-match-text.md)
- [024 - Match a List of Values with IN](chapters/024-match-a-list-of-values-with-in.md)
- [025 - Filter an Inclusive Range with BETWEEN](chapters/025-filter-an-inclusive-range-with-between.md)
- [026 - Label Results with Aliases](chapters/026-label-results-with-aliases.md)
- [027 - Solve a Query Alias Challenge](chapters/027-solve-a-query-alias-challenge.md)

### Section 4 - Joins and combined results

- [028 - Combine Related Tables with Joins](chapters/028-combine-related-tables-with-joins.md)
- [029 - Keep Matching Rows with INNER JOIN](chapters/029-keep-matching-rows-with-inner-join.md)
- [030 - Keep Every Left Row with LEFT JOIN](chapters/030-keep-every-left-row-with-left-join.md)
- [031 - Keep Every Right Row with RIGHT JOIN](chapters/031-keep-every-right-row-with-right-join.md)
- [032 - Keep Matched and Unmatched Rows with FULL JOIN](chapters/032-keep-matched-and-unmatched-rows-with-full-join.md)
- [033 - Compare Rows with a SELF JOIN](chapters/033-compare-rows-with-a-self-join.md)
- [034 - Combine Query Results with UNION](chapters/034-combine-query-results-with-union.md)
- [035 - Keep Every Result Row with UNION ALL](chapters/035-keep-duplicate-results-with-union-all.md)

### Section 5 - Grouped queries, subqueries, and expressions

- [036 - Group Rows for Summary Reports](chapters/036-group-rows-for-summary-reports.md)
- [037 - Filter Groups with HAVING](chapters/037-filter-groups-with-having.md)
- [038 - Check Related Rows with EXISTS](chapters/038-check-related-rows-with-exists.md)
- [039 - Compare with ANY Value](chapters/039-compare-with-any-value.md)
- [040 - Compare with ALL Values](chapters/040-compare-with-all-values.md)
- [041 - Create a Table from Query Results](chapters/041-create-table-from-query-results.md)
- [042 - Insert Query Results into an Existing Table](chapters/042-insert-query-results-into-table.md)
- [043 - Return Categories with CASE](chapters/043-return-categories-with-case.md)
- [044 - Replace NULL Results with Defaults](chapters/044-replace-null-results-with-defaults.md)
- [045 - Create Reusable Queries with Stored Procedures](chapters/045-create-reusable-queries-with-stored-procedures.md)
- [046 - Write Clear SQL Comments](chapters/046-write-clear-sql-comments.md)
- [047 - Use SQL Operators Correctly](chapters/047-use-sql-operators-correctly.md)

### Section 6 - Databases, tables, and integrity rules

- [048 - Create a Database for a Learning Project](chapters/048-create-a-database.md)
- [049 - Remove a Database Safely](chapters/049-remove-a-database-safely.md)
- [050 - Back Up a Database](chapters/050-back-up-a-database.md)
- [051 - Create a Table with a Clear Schema](chapters/051-create-a-table-with-a-clear-schema.md)
- [052 - Remove a Table Safely](chapters/052-remove-a-table-safely.md)
- [053 - Change a Table with ALTER TABLE](chapters/053-change-a-table-with-alter-table.md)
- [054 - Protect Data with Constraints](chapters/054-protect-data-with-constraints.md)
- [055 - Require Values with NOT NULL](chapters/055-require-values-with-not-null.md)
- [056 - Prevent Duplicate Values with UNIQUE](chapters/056-prevent-duplicate-values-with-unique.md)
- [057 - Identify Rows with a Primary Key](chapters/057-identify-rows-with-a-primary-key.md)
- [058 - Connect Tables with Foreign Keys](chapters/058-connect-tables-with-foreign-keys.md)
- [059 - Validate Rows with CHECK](chapters/059-validate-rows-with-check.md)
- [060 - Supply Missing Values with DEFAULT](chapters/060-supply-missing-values-with-default.md)

### Section 7 - Indexes, dates, views, and database security

- [061 - Create an Index for Faster Lookups](chapters/061-create-an-index-for-faster-lookups.md)
- [062 - Generate Sequential IDs Automatically](chapters/062-generate-sequential-ids-automatically.md)
- [063 - Store and Compare Dates Correctly](chapters/063-store-and-compare-dates-correctly.md)
- [064 - Create Reusable Read-Only Views](chapters/064-create-reusable-read-only-views.md)
- [065 - Understand SQL Injection Risks](chapters/065-understand-sql-injection-risks.md)
- [066 - Use Parameters Instead of SQL String Building](chapters/066-use-parameters-instead-of-sql-string-building.md)
- [067 - Prepare Statements for Repeated Queries](chapters/067-prepare-statements-for-repeated-queries.md)
- [068 - Connect to a Hosted Database](chapters/068-connect-to-a-hosted-database.md)

### Section 8 - Types, dialects, and practice

- [069 - Choose SQL Data Types with Care](chapters/069-choose-sql-data-types-with-care.md)
- [070 - Recognize SQL Keywords and Their Roles](chapters/070-recognize-sql-keywords-and-their-roles.md)
- [071 - Read MySQL Syntax Examples](chapters/071-read-mysql-syntax-examples.md)
- [072 - Read SQL Server Syntax Examples](chapters/072-read-sql-server-syntax-examples.md)
- [073 - Read Microsoft Access SQL Examples](chapters/073-read-microsoft-access-sql-examples.md)
- [074 - Use the SQL Learning Quick Reference](chapters/074-use-the-sql-learning-quick-reference.md)
- [075 - Practice SQL with Complete Examples](chapters/075-practice-sql-with-complete-examples.md)

### Section 9 - Extended SQL querying and practical database engineering

- [076 - Find Common and Different Query Rows](chapters/076-find-common-and-different-query-rows.md)

- [077 - Use Subqueries to Answer Layered Questions](chapters/077-use-subqueries-to-answer-layered-questions.md)

- [078 - Organize Complex Queries with CTEs](chapters/078-organize-complex-queries-with-ctes.md)

- [079 - Analyze Rows with Window Functions](chapters/079-analyze-rows-with-window-functions.md)

- [080 - Protect Multi-Step Changes with Transactions](chapters/080-protect-multi-step-changes-with-transactions.md)

- [081 - Design Relational Schemas and Normalize Data](chapters/081-design-relational-schemas-and-normalize-data.md)

- [082 - Use SQL String, Number, and Date Functions](chapters/082-use-sql-string-number-and-date-functions.md)

- [083 - Use TRUNCATE, Temporary Tables, and Upserts](chapters/083-use-truncate-temporary-tables-and-upserts.md)

- [084 - Control Database Access with Roles and Permissions](chapters/084-control-database-access-with-roles-and-permissions.md)

- [085 - Read Query Plans and Improve SQL Performance](chapters/085-read-query-plans-and-improve-sql-performance.md)

- [086 - Create Stored Functions, Triggers, and Error Handling](chapters/086-create-stored-functions-triggers-and-error-handling.md)

- [087 - Manage Schema Changes, Migrations, and Backups](chapters/087-manage-schema-changes-migrations-and-backups.md)

- [088 - Compare SQL Dialects and Choose Portable Patterns](chapters/088-compare-sql-dialects-and-choose-portable-patterns.md)

- [089 - Build a SQL Capstone and Complete the Final Review](chapters/089-build-a-sql-capstone-and-complete-the-final-review.md)

## Repository contents

- `chapters/` contains the numbered learning notes.
- `LICENSE` contains the MIT License.


