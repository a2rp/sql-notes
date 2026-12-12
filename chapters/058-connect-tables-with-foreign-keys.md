| [Previous: Identify Rows with a Primary Key](./057-identify-rows-with-a-primary-key.md) | [All chapters](./) | [Next: Validate Rows with CHECK](./059-validate-rows-with-check.md) |
| --- | :---: | ---: |

# 058 - Connect Tables with Foreign Keys

**Course section:** Database structure and setup  
**Prerequisites:** Chapter 057 - Identify Rows with a Primary Key  
**Core idea:** A foreign key requires a child value to match a candidate key in a referenced table, helping preserve referential integrity.

## Reference a parent key

~~~sql
CREATE TABLE departments (
    department_id INTEGER PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    employee_name VARCHAR(120) NOT NULL,
    department_id INTEGER,
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
);
~~~

A non-null employee department ID must match an existing department. Because department_id is nullable in this example, an employee can have no assigned department.

## Name a foreign key

~~~sql
CREATE TABLE orders (
    order_id INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    CONSTRAINT fk_orders_customer
        FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id)
);
~~~

The referenced column usually needs a primary key or unique constraint. Referenced and referencing types must be compatible.

## Choose delete and update behavior carefully

Some databases support actions such as RESTRICT, CASCADE, SET NULL, or SET DEFAULT. These define what happens to child rows when a parent changes or is deleted. For example, cascading delete can remove many child records; use it only when that matches the data lifecycle.

~~~sql
FOREIGN KEY (customer_id)
REFERENCES customers(customer_id)
ON DELETE RESTRICT
~~~

Syntax and supported actions vary. A foreign key does not automatically mean cascade.

## Add a key after table creation

~~~sql
ALTER TABLE employees
ADD CONSTRAINT fk_employees_department
FOREIGN KEY (department_id)
REFERENCES departments(department_id);
~~~

Existing child values must already match parent rows or be NULL if allowed.

## Common mistakes

- Referencing a column without a primary or unique key.
- Mismatching column types.
- Adding the constraint while orphaned child values exist.
- Assuming deleting a parent automatically deletes children.
- Using CASCADE without understanding its scope.

## Solved review questions

1. **What does a foreign key protect?** Relationships between child values and parent rows.
2. **Can the child column be NULL?** Yes, unless it is also NOT NULL.
3. **Does a foreign key imply cascade delete?** No.
4. **What must be true before adding a foreign key?** Existing child values must satisfy the relationship rule.

## Solved exercises

### Exercise 1 - Link orders to customers

~~~sql
CREATE TABLE orders (
    order_id INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
~~~

Every order must reference a customer.

### Exercise 2 - Allow an optional category

~~~sql
CREATE TABLE articles (
    article_id INTEGER PRIMARY KEY,
    category_id INTEGER,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);
~~~

A null category means the article is currently uncategorized.

### Exercise 3 - Find orphaned order rows before adding a key

~~~sql
SELECT o.order_id, o.customer_id
FROM orders AS o
LEFT JOIN customers AS c
  ON c.customer_id = o.customer_id
WHERE c.customer_id IS NULL;
~~~

Resolve these unmatched references before adding the foreign key.

### Exercise 4 - Enforce one-to-many membership

~~~sql
CREATE TABLE comments (
    comment_id INTEGER PRIMARY KEY,
    article_id INTEGER NOT NULL,
    body VARCHAR(1000) NOT NULL,
    FOREIGN KEY (article_id) REFERENCES articles(article_id)
);
~~~

One article can have many comments; each comment points to one existing article.

## Solved coding challenge - Model course enrollment

~~~sql
CREATE TABLE courses (
    course_id INTEGER PRIMARY KEY,
    title VARCHAR(160) NOT NULL
);

CREATE TABLE enrollments (
    enrollment_id INTEGER PRIMARY KEY,
    learner_id INTEGER NOT NULL,
    course_id INTEGER NOT NULL,
    FOREIGN KEY (learner_id) REFERENCES learners(learner_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
~~~

Each enrollment requires existing learner and course rows. Add a composite UNIQUE rule if a learner should enroll only once per course.

## Further practice

Decide whether deleting a course should be blocked, cascade to enrollments, or mark the course inactive. Explain the implications before choosing a foreign-key action.

| [Previous: Identify Rows with a Primary Key](./057-identify-rows-with-a-primary-key.md) | [All chapters](./) | [Next: Validate Rows with CHECK](./059-validate-rows-with-check.md) |
| --- | :---: | ---: |

## References

- [Foreign keys](https://www.postgresql.org/docs/current/ddl-constraints.html)
