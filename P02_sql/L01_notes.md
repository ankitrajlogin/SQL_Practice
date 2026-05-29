# Complete SQL Notes for SDE-2 Interview Preparation

SQL questions for SDE-2 interviews are usually not about basic syntax. Interviewers check:

1. **Can you model data properly?**
2. **Can you write optimized queries?**
3. **Do you understand execution internally?**
4. **Can you handle large-scale data?**
5. **Can you debug slow queries?**

Common companies: Google, Amazon, Microsoft, Uber, Atlassian, Salesforce, etc.

---

# 1. What is SQL?

SQL (**Structured Query Language**) is used to communicate with relational databases.

Examples:

* MySQL
* PostgreSQL
* Oracle
* SQL Server

Data is stored in **tables**.

Example:

Employee Table

| id | name | department | salary |
| -- | ---- | ---------- | ------ |
| 1  | Amit | IT         | 80000  |
| 2  | Raj  | HR         | 60000  |
| 3  | John | IT         | 90000  |

SQL helps us:

* Insert data
* Read data
* Update data
* Delete data
* Analyze data

---

# 2. SQL Command Categories

## 1. DDL (Data Definition Language)

Changes database structure.

Commands:

* CREATE
* ALTER
* DROP
* TRUNCATE

Example:

```sql
CREATE TABLE Employee(
    id INT PRIMARY KEY,
    name VARCHAR(50),
    salary INT
);
```

---

## 2. DML (Data Manipulation Language)

Changes table data.

Commands:

* INSERT
* UPDATE
* DELETE

Example:

```sql
INSERT INTO Employee
VALUES(1,'Amit',80000);


UPDATE Employee
SET salary = 90000
WHERE id = 1;


DELETE FROM Employee
WHERE id = 1;
```

---

## 3. DQL (Data Query Language)

Fetch data.

Command:

* SELECT

Example:

```sql
SELECT *
FROM Employee;
```

---

## 4. TCL (Transaction Control)

Transaction handling.

Commands:

* COMMIT
* ROLLBACK
* SAVEPOINT

---

# 3. SELECT Query Execution Order (Very Important)

SQL written order:

```sql
SELECT column
FROM table
WHERE condition
GROUP BY column
HAVING condition
ORDER BY column;
```

But execution order:

```
FROM

WHERE

GROUP BY

HAVING

SELECT

ORDER BY

LIMIT
```

Example:

```sql
SELECT department, COUNT(*)
FROM Employee
WHERE salary > 50000
GROUP BY department
HAVING COUNT(*) > 5;
```

Execution:

1. Load Employee table
2. Filter salary > 50000
3. Create department groups
4. Count employees
5. Filter groups >5
6. Return result

---

# 4. WHERE vs HAVING

Very common interview question.

## WHERE

Filters rows before grouping.

Example:

```sql
SELECT *
FROM Employee
WHERE salary > 50000;
```

## HAVING

Filters after GROUP BY.

Example:

```sql
SELECT department, COUNT(*)
FROM Employee
GROUP BY department
HAVING COUNT(*) > 10;
```

Difference:

| WHERE                | HAVING             |
| -------------------- | ------------------ |
| Before grouping      | After grouping     |
| Works on rows        | Works on aggregate |
| Cannot use COUNT/SUM | Can use COUNT/SUM  |

---

# 5. SQL Joins

Used to combine tables.

Employee

| id | name | dept_id |
| -- | ---- | ------- |
| 1  | A    | 10      |
| 2  | B    | 20      |

Department

| id | dept |
| -- | ---- |
| 10 | IT   |
| 30 | HR   |

## INNER JOIN

Only matching records.

```sql
SELECT *
FROM Employee e
INNER JOIN Department d
ON e.dept_id=d.id;
```

Output:

```
A IT
```

---

## LEFT JOIN

All left table rows.

```sql
SELECT *
FROM Employee e
LEFT JOIN Department d
ON e.dept_id=d.id;
```

Output:

```
A IT
B NULL
```

---

## RIGHT JOIN

All right table rows.

---

## FULL OUTER JOIN

Everything from both tables.

---

# 6. SELF JOIN

Joining table with itself.

Example:

Employee

| id | name | manager_id |
| -- | ---- | ---------- |
| 1  | CEO  | null       |
| 2  | John | 1          |

Find employee manager:

```sql
SELECT 
e.name Employee,
m.name Manager
FROM Employee e
LEFT JOIN Employee m
ON e.manager_id=m.id;
```

Output:

```
John CEO
```

---

# 7. Aggregation Functions

## COUNT

```sql
SELECT COUNT(*)
FROM Employee;
```

## SUM

```sql
SELECT SUM(salary)
FROM Employee;
```

## AVG

```sql
SELECT AVG(salary)
FROM Employee;
```

## MAX/MIN

```sql
SELECT MAX(salary)
FROM Employee;
```

---

# 8. GROUP BY

Example:

Find average salary department wise.

```sql
SELECT 
department,
AVG(salary)
FROM Employee
GROUP BY department;
```

Internal:

```
IT
  80k
  90k

HR
  60k
```

Then aggregate applied.

---

# 9. DISTINCT

Remove duplicate rows.

```sql
SELECT DISTINCT department
FROM Employee;
```

---

# 10. LIMIT / OFFSET

Top 5 employees:

```sql
SELECT *
FROM Employee
LIMIT 5;
```

Pagination:

```sql
SELECT *
FROM Employee
LIMIT 10 OFFSET 20;
```

Means:

skip first 20 records
return next 10

---

# 11. ORDER BY

Ascending:

```sql
ORDER BY salary ASC;
```

Descending:

```sql
ORDER BY salary DESC;
```

---

# 12. CASE Statement

Similar to if-else.

Example:

```sql
SELECT name,
CASE
WHEN salary>80000 THEN 'High'
WHEN salary>50000 THEN 'Medium'
ELSE 'Low'
END AS category
FROM Employee;
```

---

# 13. NULL Handling

NULL means missing value.

Wrong:

```sql
WHERE name = NULL
```

Correct:

```sql
WHERE name IS NULL;
```

Replace NULL:

```sql
SELECT COALESCE(phone,'Not Available')
FROM User;
```

---

# 14. Subqueries

Query inside query.

Example:

Find employees earning more than average salary.

```sql
SELECT *
FROM Employee
WHERE salary >
(
SELECT AVG(salary)
FROM Employee
);
```

---

# 15. Correlated Subquery

Inner query depends on outer query.

Example:

Highest salary employee in each department.

```sql
SELECT *
FROM Employee e
WHERE salary =
(
 SELECT MAX(salary)
 FROM Employee
 WHERE department=e.department
);
```

Execution:

For every employee:

```
Run inner query
compare salary
```

Slower than normal subquery.

---

# 16. Window Functions (SDE-2 Favorite)

Window functions calculate without reducing rows.

Example table:

Employee:

| name | dept | salary |
| ---- | ---- | ------ |
| A    | IT   | 100    |
| B    | IT   | 200    |
| C    | HR   | 300    |

## ROW_NUMBER()

```sql
SELECT *,
ROW_NUMBER()
OVER(
PARTITION BY dept
ORDER BY salary DESC
)
FROM Employee;
```

Output:

IT:

```
B 1
A 2
```

HR:

```
C 1
```

---

# 17. RANK vs DENSE_RANK

Data:

```
100
200
200
300
```

RANK:

```
300 1
200 2
200 2
100 4
```

DENSE_RANK:

```
300 1
200 2
200 2
100 3
```

---

# 18. Find Nth Highest Salary

Very common.

Using dense_rank:

```sql
SELECT *
FROM
(
SELECT *,
DENSE_RANK()
OVER(
ORDER BY salary DESC
) rnk
FROM Employee
)x
WHERE rnk=3;
```

Finds 3rd highest salary.

---

# 19. Indexing (Very Important SDE2)

Without index:

```sql
SELECT *
FROM User
WHERE email='abc@gmail.com';
```

Database scans:

```
row1
row2
row3
...
1 million rows
```

Called:

Full Table Scan

Complexity:

O(N)

With index:

```sql
CREATE INDEX email_idx
ON User(email);
```

Database creates tree:

Usually:

B+ Tree

Search:

O(log N)

---

# 20. Clustered vs Non Clustered Index

## Clustered

Actual data stored sorted.

Example:

Primary Key

```
1
2
3
4
```

Only one clustered index.

## Non Clustered

Separate lookup structure.

Example:

email index

```
email
 |
pointer to row
```

Multiple allowed.

---

# 21. Transactions

Transaction means:

Group of operations executed together.

Example:

Money transfer.

Step 1:

A - 1000

Step 2:

B + 1000

Need both success.

```sql
BEGIN;

UPDATE account
SET balance=balance-1000
WHERE id=1;


UPDATE account
SET balance=balance+1000
WHERE id=2;


COMMIT;
```

---

# 22. ACID Properties

## Atomicity

All or nothing.

## Consistency

Valid state maintained.

## Isolation

Transactions don't disturb each other.

## Durability

Committed data survives crash.

---

# 23. Isolation Problems

## Dirty Read

Reading uncommitted data.

## Non-repeatable Read

Same query different result.

## Phantom Read

New rows appear during transaction.

---

# 24. Isolation Levels

Low → High

```
READ UNCOMMITTED

READ COMMITTED

REPEATABLE READ

SERIALIZABLE
```

More isolation:

* More correctness
* Less concurrency

---

# 25. Query Optimization Checklist (SDE2)

## Avoid SELECT *

Bad:

```sql
SELECT *
FROM Employee;
```

Good:

```sql
SELECT id,name
FROM Employee;
```

---

## Use Index Columns in WHERE

Good:

```sql
WHERE user_id=10
```

---

## Avoid function on indexed column

Bad:

```sql
WHERE YEAR(created_at)=2025
```

Index not used.

Good:

```sql
WHERE created_at 
BETWEEN '2025-01-01'
AND '2025-12-31';
```

---

# 26. EXPLAIN Query

Shows query execution plan.

Example:

```sql
EXPLAIN
SELECT *
FROM Employee
WHERE id=10;
```

Shows:

* Index usage
* Join strategy
* Rows scanned

---

# SDE-2 Must Practice Problems

## Easy

1. Second highest salary
2. Duplicate emails
3. Employees without department
4. Customers never ordered

---

## Medium

1. Department top 3 salaries
2. Consecutive login days
3. Running total
4. Monthly revenue
5. User retention

---

## Hard

1. Rolling average
2. Median salary
3. Sessionization
4. Churn calculation
5. Funnel analysis

---

# SDE-2 SQL Roadmap Order

Study in this sequence:

```
SELECT basics
        |
JOIN
        |
GROUP BY
        |
Subqueries
        |
Window Functions
        |
Indexes
        |
Transactions
        |
Query Optimization
        |
Database Internals
```

For SDE-2 interviews, **Window Functions + Joins + Indexing + Query Optimization** are the highest ROI topics.
