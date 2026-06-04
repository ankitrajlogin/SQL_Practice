# Complete Notes on Subqueries in SQL (MySQL)

A **Subquery** is a query written inside another query.

```sql
SELECT *
FROM Employee
WHERE salary >
(
    SELECT AVG(salary)
    FROM Employee
);
```

Inner Query:

```sql
SELECT AVG(salary)
FROM Employee
```

Output:

```text
65000
```

Outer Query becomes:

```sql
SELECT *
FROM Employee
WHERE salary > 65000;
```

---

# What is a Subquery?

A query inside another query.

```sql
Outer Query
(
    Inner Query
)
```

The inner query executes first.

Then its result is passed to the outer query.

---

# Execution Flow

Suppose:

Employee

| id | salary |
| -- | ------ |
| 1  | 50000  |
| 2  | 60000  |
| 3  | 70000  |
| 4  | 80000  |

Query:

```sql
SELECT *
FROM Employee
WHERE salary >
(
    SELECT AVG(salary)
    FROM Employee
);
```

### Step 1

Execute inner query

```sql
SELECT AVG(salary)
FROM Employee;
```

Result

```text
65000
```

### Step 2

Outer query becomes

```sql
SELECT *
FROM Employee
WHERE salary > 65000;
```

### Final Result

| id | salary |
| -- | ------ |
| 3  | 70000  |
| 4  | 80000  |

---

# Types of Subqueries

There are 5 major types:

1. Scalar Subquery
2. Column Subquery
3. Row Subquery
4. Table Subquery
5. Correlated Subquery

---

# 1. Scalar Subquery

Returns exactly one value.

```sql
SELECT MAX(salary)
FROM Employee;
```

Output:

```text
90000
```

Used as:

```sql
SELECT *
FROM Employee
WHERE salary =
(
    SELECT MAX(salary)
    FROM Employee
);
```

### Result

Highest salary employee.

---

# Where Scalar Subquery Can Be Used

### SELECT

```sql
SELECT
    name,
    (
        SELECT AVG(salary)
        FROM Employee
    ) AS avg_salary
FROM Employee;
```

---

### WHERE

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

### HAVING

```sql
SELECT departmentId,
       AVG(salary)
FROM Employee
GROUP BY departmentId
HAVING AVG(salary) >
(
    SELECT AVG(salary)
    FROM Employee
);
```

---

# 2. Column Subquery

Returns one column with multiple rows.

Example:

```sql
SELECT departmentId
FROM Department;
```

Output:

```text
1
2
3
```

Use with IN.

```sql
SELECT *
FROM Employee
WHERE departmentId IN
(
    SELECT departmentId
    FROM Department
);
```

---

# Why IN?

Wrong:

```sql
WHERE departmentId =
(
    SELECT departmentId
    FROM Department
)
```

Error:

```text
Subquery returns more than 1 row
```

Because subquery returns multiple rows.

Use:

```sql
IN
```

instead.

---

# 3. Row Subquery

Returns multiple columns but one row.

Example:

```sql
SELECT departmentId, MAX(salary)
FROM Employee;
```

Output:

```text
1   90000
```

Used as:

```sql
WHERE (departmentId,salary) =
(
    SELECT departmentId,
           MAX(salary)
    FROM Employee
)
```

Less commonly used.

---

# 4. Table Subquery (Derived Table)

Subquery behaves like a temporary table.

Very common in LeetCode.

---

Example

```sql
SELECT *
FROM
(
    SELECT departmentId,
           AVG(salary) AS avg_sal
    FROM Employee
    GROUP BY departmentId
) t;
```

### Result

| departmentId | avg_sal |
| ------------ | ------- |
| 1            | 50000   |
| 2            | 70000   |

---

The subquery becomes a temporary table:

```text
t
```

---

# Why Use It?

Because aggregate results cannot be filtered directly.

Wrong:

```sql
SELECT *
FROM Employee
WHERE AVG(salary) > 50000;
```

Invalid.

Need derived table.

---

# 5. Correlated Subquery

Most important for interviews.

The inner query depends on the outer query.

---

Example

```sql
SELECT *
FROM Employee e1
WHERE salary >
(
    SELECT AVG(salary)
    FROM Employee e2
    WHERE e1.departmentId = e2.departmentId
);
```

---

# How It Works

Employee

| id | dept | salary |
| -- | ---- | ------ |
| 1  | 1    | 50000  |
| 2  | 1    | 70000  |
| 3  | 2    | 60000  |
| 4  | 2    | 90000  |

For employee 1:

```sql
SELECT AVG(salary)
FROM Employee
WHERE dept = 1
```

Result:

```text
60000
```

Check:

```text
50000 > 60000
```

False

---

For employee 2:

```text
70000 > 60000
```

True

---

For employee 3:

```sql
AVG(dept 2)
=
75000
```

```text
60000 > 75000
```

False

---

For employee 4:

```text
90000 > 75000
```

True

---

Final Result:

| id |
| -- |
| 2  |
| 4  |

---

# Subquery with EXISTS

Very common.

---

Customers

| id |
| -- |
| 1  |
| 2  |
| 3  |

Orders

| customer_id |
| ----------- |
| 1           |
| 3           |

---

Query

```sql
SELECT *
FROM Customers c
WHERE EXISTS
(
    SELECT 1
    FROM Orders o
    WHERE c.id = o.customer_id
);
```

---

Execution

Customer 1

```sql
SELECT 1
FROM Orders
WHERE customer_id = 1
```

Returns row.

EXISTS = TRUE

---

Customer 2

Returns no row.

EXISTS = FALSE

---

Customer 3

Returns row.

EXISTS = TRUE

---

Final Result

| id |
| -- |
| 1  |
| 3  |

---

# EXISTS vs IN

## IN

```sql
SELECT *
FROM Employee
WHERE departmentId IN
(
    SELECT departmentId
    FROM Department
);
```

Subquery runs first.

Then comparison happens.

---

## EXISTS

```sql
SELECT *
FROM Employee e
WHERE EXISTS
(
    SELECT 1
    FROM Department d
    WHERE d.id = e.departmentId
);
```

Checks row by row.

---

### Interview Rule

For large tables:

```text
EXISTS is usually faster
```

because it stops after finding the first match.

---

# Subquery with ANY

```sql
SELECT *
FROM Employee
WHERE salary > ANY
(
    SELECT salary
    FROM Manager
);
```

Meaning

```text
salary > at least one manager salary
```

---

Example

Manager Salaries

```text
50000
70000
90000
```

Employee Salary

```text
60000
```

Check

```text
60000 > 50000
```

True

Final:

```text
Included
```

---

# Subquery with ALL

```sql
SELECT *
FROM Employee
WHERE salary > ALL
(
    SELECT salary
    FROM Manager
);
```

Meaning

```text
salary > every manager salary
```

Manager salaries

```text
50000
70000
90000
```

Employee

```text
85000
```

Check

```text
85000 > 90000
```

False

Excluded.

---

# Most Common LeetCode Patterns

---

## Pattern 1

Find Maximum

```sql
SELECT *
FROM Employee
WHERE salary =
(
    SELECT MAX(salary)
    FROM Employee
);
```

---

## Pattern 2

Above Average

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

## Pattern 3

IN Subquery

```sql
SELECT *
FROM Employee
WHERE departmentId IN
(
    SELECT id
    FROM Department
);
```

---

## Pattern 4

NOT IN

```sql
SELECT *
FROM Employee
WHERE departmentId NOT IN
(
    SELECT id
    FROM Department
);
```

---

## Pattern 5

EXISTS

```sql
SELECT *
FROM Customers c
WHERE EXISTS
(
    SELECT 1
    FROM Orders o
    WHERE c.id = o.customer_id
);
```

---

## Pattern 6

NOT EXISTS

```sql
SELECT *
FROM Customers c
WHERE NOT EXISTS
(
    SELECT 1
    FROM Orders o
    WHERE c.id = o.customer_id
);
```

---

## Pattern 7

Derived Table

```sql
SELECT *
FROM
(
    SELECT departmentId,
           AVG(salary) avg_sal
    FROM Employee
    GROUP BY departmentId
) t;
```

---

# Subquery vs JOIN

### Subquery

```sql
SELECT *
FROM Employee
WHERE departmentId IN
(
    SELECT id
    FROM Department
);
```

---

### JOIN

```sql
SELECT e.*
FROM Employee e
JOIN Department d
ON e.departmentId = d.id;
```

---

### Which One To Use?

| Situation                  | Better Choice |
| -------------------------- | ------------- |
| Need data from both tables | JOIN          |
| Need filtering only        | Subquery      |
| Existence checking         | EXISTS        |
| Aggregation comparison     | Subquery      |
| Large datasets             | Usually JOIN  |

---

# Interview Cheat Sheet

```text
Single Value
    =
    > < >= <=

Multiple Values
    IN

Existence Check
    EXISTS

No Existence
    NOT EXISTS

At Least One Match
    ANY / SOME

Every Match
    ALL

Temporary Table
    Derived Table

Row-by-Row Evaluation
    Correlated Subquery

Most Used in Interviews:
    AVG()
    MAX()
    EXISTS
    NOT EXISTS
    IN
    Derived Table
    Correlated Subquery
```

# How to Think During Interviews

```text
Need one value?
    → Scalar Subquery

Need many values?
    → IN

Need existence check?
    → EXISTS

Need no matching row?
    → NOT EXISTS

Need aggregate comparison?
    → Subquery with AVG/MAX/MIN

Need temporary aggregated table?
    → Derived Table

Need row-by-row comparison?
    → Correlated Subquery

Need data from multiple tables?
    → Prefer JOIN
```

These subquery patterns alone cover roughly 70–80% of SQL interview and LeetCode subquery questions.
