# SQL JOIN Complete Notes (SDE-2 Interview Level)

A **JOIN** in SQL is used to combine rows from two or more tables based on a related column between them.

In real applications, data is usually normalized and split into multiple tables.

Example:

### Employee Table

| emp_id | name  | dept_id |
| ------ | ----- | ------- |
| 1      | Ankit | 10      |
| 2      | Rahul | 20      |
| 3      | John  | 30      |
| 4      | Amit  | NULL    |

### Department Table

| dept_id | dept_name   |
| ------- | ----------- |
| 10      | Engineering |
| 20      | HR          |
| 40      | Finance     |

Suppose we need:

> Show employee name with department name

We need data from both tables → use JOIN.

---

# Basic JOIN Syntax

```sql
SELECT 
    table1.column,
    table2.column
FROM table1
JOIN table2
ON table1.common_column = table2.common_column;
```

Example:

```sql
SELECT 
    e.name,
    d.dept_name
FROM Employee e
JOIN Department d
ON e.dept_id = d.dept_id;
```

Result:

| name  | dept_name   |
| ----- | ----------- |
| Ankit | Engineering |
| Rahul | HR          |

---

# Types of SQL JOIN

Main types:

```
                SQL JOINS

                  JOIN

        ┌──────────┼───────────┐
        │          │           │
    INNER JOIN  OUTER JOIN  CROSS JOIN
                   |
          ┌────────┼────────┐
          │        │        │
       LEFT     RIGHT     FULL

Other:
- SELF JOIN
- NATURAL JOIN
```

---

# 1. INNER JOIN

## Definition

Returns only matching rows from both tables.

Think:

```
Table A        Table B

  ( A ∩ B )

Only intersection
```

---

## Query

```sql
SELECT *
FROM Employee e
INNER JOIN Department d
ON e.dept_id = d.dept_id;
```

## Working internally

Employee:

```
1 Ankit 10
2 Rahul 20
3 John 30
4 Amit NULL
```

Department:

```
10 Engineering
20 HR
40 Finance
```

Comparison:

```
10 == 10 ✓
20 == 20 ✓
30 no match ✗
NULL no match ✗
40 extra ignored
```

Output:

| name  | dept        |
| ----- | ----------- |
| Ankit | Engineering |
| Rahul | HR          |

---

# When to use INNER JOIN?

When you need only valid relationships.

Example:

* Orders having customers
* Employees assigned departments
* Products having categories

---

# 2. LEFT JOIN / LEFT OUTER JOIN

## Definition

Returns:

* All rows from LEFT table
* Matching rows from RIGHT table
* NULL if no match

```
Table A LEFT JOIN B


 A + matching B

```

---

## Query

```sql
SELECT *
FROM Employee e
LEFT JOIN Department d
ON e.dept_id = d.dept_id;
```

Employee is LEFT table.

Output:

| name  | dept        |
| ----- | ----------- |
| Ankit | Engineering |
| Rahul | HR          |
| John  | NULL        |
| Amit  | NULL        |

---

## Important Interview Pattern

Find employees without department.

```sql
SELECT e.*
FROM Employee e
LEFT JOIN Department d
ON e.dept_id=d.dept_id
WHERE d.dept_id IS NULL;
```

This is called:

```
ANTI JOIN
```

Very common.

---

# 3. RIGHT JOIN

Opposite of LEFT JOIN.

Returns:

* All rows from RIGHT table
* Matching rows from LEFT

---

Query:

```sql
SELECT *
FROM Employee e
RIGHT JOIN Department d
ON e.dept_id=d.dept_id;
```

Output:

| employee | department  |
| -------- | ----------- |
| Ankit    | Engineering |
| Rahul    | HR          |
| NULL     | Finance     |

---

Usually avoid RIGHT JOIN.

This:

```sql
A RIGHT JOIN B
```

can be rewritten:

```sql
B LEFT JOIN A
```

LEFT JOIN is preferred.

---

# 4. FULL OUTER JOIN

## Definition

Returns everything:

* Matching rows
* Left unmatched rows
* Right unmatched rows

```
LEFT + RIGHT
```

---

Query:

```sql
SELECT *
FROM Employee e
FULL OUTER JOIN Department d
ON e.dept_id=d.dept_id;
```

Output:

| employee | department  |
| -------- | ----------- |
| Ankit    | Engineering |
| Rahul    | HR          |
| John     | NULL        |
| Amit     | NULL        |
| NULL     | Finance     |

---

MySQL does not support FULL JOIN directly.

Implementation:

```sql
SELECT *
FROM Employee e
LEFT JOIN Department d
ON e.dept_id=d.dept_id

UNION

SELECT *
FROM Employee e
RIGHT JOIN Department d
ON e.dept_id=d.dept_id;
```

---

# 5. CROSS JOIN

## Definition

Creates every possible combination.

Also called:

```
Cartesian Product
```

---

Example:

Employee:

4 rows

Department:

3 rows

Result:

```
4 * 3 = 12 rows
```

---

Query:

```sql
SELECT *
FROM Employee
CROSS JOIN Department;
```

---

Use cases:

Generate combinations.

Example:

Shirt:

```
S M L
```

Colors:

```
Red Blue
```

Output:

```
S Red
S Blue
M Red
M Blue
L Red
L Blue
```

---

# 6. SELF JOIN

A table joins with itself.

Very common interview concept.

Example:

Employee:

| id | name  | manager_id |
| -- | ----- | ---------- |
| 1  | CEO   | NULL       |
| 2  | Rahul | 1          |
| 3  | Ankit | 2          |

Find employee manager name.

---

Query:

```sql
SELECT
e.name AS Employee,
m.name AS Manager

FROM Employee e

LEFT JOIN Employee m

ON e.manager_id=m.id;
```

Result:

| Employee | Manager |
| -------- | ------- |
| CEO      | NULL    |
| Rahul    | CEO     |
| Ankit    | Rahul   |

---

# 7. NATURAL JOIN

Automatically joins columns with same name.

Example:

```sql
SELECT *
FROM Employee
NATURAL JOIN Department;
```

Avoid in production.

Why?

Because SQL automatically decides columns.

Schema changes can break queries.

---

# Multiple Table JOIN

Example:

Tables:

```
Users

Orders

Payments
```

Requirement:

User name + order + payment

Query:

```sql
SELECT
u.name,
o.order_id,
p.amount

FROM Users u

JOIN Orders o
ON u.id=o.user_id

JOIN Payments p
ON o.id=p.order_id;
```

Execution:

```
Users + Orders

        ↓

temporary result + Payments
```

---

# JOIN with Multiple Conditions

Example:

```sql
SELECT *
FROM Employee e
JOIN Salary s
ON 
e.id=s.emp_id
AND
e.location=s.location;
```

Multiple columns can participate.

---

# JOIN with WHERE Condition

Example:

```sql
SELECT *
FROM Employee e
JOIN Department d
ON e.dept_id=d.id

WHERE d.name='Engineering';
```

Execution:

1. Join happens
2. Filtering happens

---

# Important Difference: ON vs WHERE

Very common interview trap.

Example:

## Case 1

```sql
SELECT *
FROM Employee e
LEFT JOIN Department d
ON e.dept_id=d.id
AND d.name='HR';
```

Meaning:

```
Join only HR departments
Keep all employees
```

---

## Case 2

```sql
SELECT *
FROM Employee e
LEFT JOIN Department d
ON e.dept_id=d.id

WHERE d.name='HR';
```

Meaning:

```
Join first
Remove non HR rows
```

This converts LEFT JOIN into INNER JOIN.

---

# SQL Logical Execution Order with JOIN

Query:

```sql
SELECT
FROM
JOIN
ON
WHERE
GROUP BY
HAVING
SELECT
ORDER BY
LIMIT
```

Actual execution:

```
1. FROM

2. JOIN

3. ON

4. WHERE

5. GROUP BY

6. HAVING

7. SELECT

8. DISTINCT

9. ORDER BY

10. LIMIT
```

---

# How Database Implements JOIN Internally

Important SDE-2 topic.

Database mainly uses 3 algorithms:

# 1. Nested Loop Join

Logic:

```java
for(Employee e : employees){

   for(Department d : departments){

       if(e.dept_id == d.id)
          match;
   }
}
```

Complexity:

```
O(M*N)
```

Good when:

* One table is small

---

# 2. Hash Join

Most common.

Step 1:

Create HashMap from smaller table.

Example:

Department:

```
10 -> Engineering
20 -> HR
```

Step 2:

Scan Employee

```
Employee dept_id=10

Hash lookup O(1)
```

Complexity:

```
O(M+N)
```

Used for:

Large tables.

---

# 3. Sort Merge Join

Steps:

1. Sort both tables

```
Employees by dept_id
Department by dept_id
```

2. Merge like merge-sort

Complexity:

```
O(N log N)
```

Good for:

Already sorted/indexed data.

---

# Indexing and JOIN Performance

Without index:

```sql
Employee.dept_id
Department.id
```

Database scans everything.

Add:

```sql
CREATE INDEX idx_emp_dept
ON Employee(dept_id);
```

Now join lookup becomes faster.

---

# JOIN Interview Questions

## Q1. Find customers with no orders

```sql
SELECT c.*
FROM Customer c

LEFT JOIN Orders o
ON c.id=o.customer_id

WHERE o.id IS NULL;
```

---

## Q2. Find duplicate emails

```sql
SELECT e1.email

FROM Employee e1

JOIN Employee e2

ON e1.email=e2.email
AND e1.id<>e2.id;
```

---

## Q3. Highest salary employee per department

```sql
SELECT e.*

FROM Employee e

JOIN
(
 SELECT dept_id,
 MAX(salary) salary
 FROM Employee
 GROUP BY dept_id
)x

ON e.dept_id=x.dept_id
AND e.salary=x.salary;
```

---

# JOIN Cheat Sheet

| Join       | Returns                  |
| ---------- | ------------------------ |
| INNER JOIN | Only matching            |
| LEFT JOIN  | All left + matched right |
| RIGHT JOIN | All right + matched left |
| FULL JOIN  | Everything               |
| CROSS JOIN | All combinations         |
| SELF JOIN  | Same table relationship  |

---

# For SDE-2 interviews focus on:

Must know:

✅ INNER vs LEFT JOIN
✅ ON vs WHERE difference
✅ SELF JOIN
✅ Anti Join
✅ Multiple joins
✅ Join order execution
✅ Hash Join internally
✅ Index impact on JOIN
✅ Query optimization with EXPLAIN

These concepts cover almost all SQL JOIN rounds at SDE-2 level.
