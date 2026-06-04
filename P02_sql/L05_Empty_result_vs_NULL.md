# SQL Notes: Empty Result Set vs NULL

This is one of the most important SQL concepts for interviews, LeetCode, and real-world query writing.

---

# 1. Empty Result Set

An **Empty Result Set** means:

> SQL could not find any rows that satisfy the condition.

### Example

Table:

| salary |
| ------ |
| 100    |
| 200    |
| 300    |

Query:

```sql
SELECT salary
FROM Employee
WHERE salary > 1000;
```

Result:

```text
Empty Set
```

No rows matched the condition.

### Visualization

```text
[]
```

There are:

* 0 rows
* 0 values

---

# 2. NULL Value

A **NULL** means:

> A row exists, but its value is unknown, missing, or cannot be computed.

### Example

```sql
SELECT MAX(salary)
FROM Employee
WHERE salary > 1000;
```

Step 1:

```sql
SELECT salary
FROM Employee
WHERE salary > 1000;
```

Result:

```text
[]
```

Step 2:

SQL calculates:

```sql
MAX([])
```

Since there is no maximum value, SQL returns:

| MAX(salary) |
| ----------- |
| NULL        |

### Visualization

```text
[
   {NULL}
]
```

There is:

* 1 row
* Value = NULL

---

# Empty Set vs NULL

| Feature        | Empty Set     | NULL              |
| -------------- | ------------- | ----------------- |
| Rows Returned  | 0             | 1                 |
| Value Exists   | No            | Yes (NULL)        |
| Meaning        | No data found | Value unavailable |
| Representation | `[]`          | `[NULL]`          |

---

# How to Identify Which One Will Occur?

Ask:

### Is SQL returning rows?

If yes:

```sql
SELECT salary
FROM Employee
WHERE condition;
```

No matching rows ⇒ Empty Set

---

### Is SQL calculating a value?

If yes:

```sql
SELECT MAX(salary)
SELECT MIN(salary)
SELECT AVG(salary)
SELECT SUM(salary)
```

No matching rows ⇒ NULL

---

# Aggregate Functions and Empty Sets

## MAX()

```sql
SELECT MAX(salary)
FROM Employee
WHERE salary > 1000;
```

Result:

```text
NULL
```

---

## MIN()

```sql
SELECT MIN(salary)
FROM Employee
WHERE salary > 1000;
```

Result:

```text
NULL
```

---

## AVG()

```sql
SELECT AVG(salary)
FROM Employee
WHERE salary > 1000;
```

Result:

```text
NULL
```

---

## SUM()

```sql
SELECT SUM(salary)
FROM Employee
WHERE salary > 1000;
```

Result:

```text
NULL
```

---

# COUNT() is Special

Unlike other aggregate functions:

```sql
SELECT COUNT(*)
FROM Employee
WHERE salary > 1000;
```

Result:

```text
0
```

NOT NULL.

Because SQL can confidently say:

> There are exactly 0 rows.

---

# Aggregate Function Behavior Summary

| Function | Empty Input Result |
| -------- | ------------------ |
| MAX()    | NULL               |
| MIN()    | NULL               |
| AVG()    | NULL               |
| SUM()    | NULL               |
| COUNT()  | 0                  |

---

# Scalar Subqueries

A scalar subquery returns:

* One value
* One row

Syntax:

```sql
SELECT (
    subquery
);
```

---

## Example 1

```sql
SELECT (
    SELECT salary
    FROM Employee
    LIMIT 1
);
```

Result:

```text
100
```

---

## Example 2

```sql
SELECT (
    SELECT salary
    FROM Employee
    WHERE salary > 1000
);
```

Inner query:

```text
Empty Set
```

Outer query:

```text
NULL
```

Result:

| value |
| ----- |
| NULL  |

---

# Why LeetCode 176 Works

Problem:

Find Second Highest Salary.

Solution:

```sql
SELECT (
    SELECT DISTINCT salary
    FROM Employee
    ORDER BY salary DESC
    LIMIT 1 OFFSET 1
) AS SecondHighestSalary;
```

---

Input:

| salary |
| ------ |
| 100    |

Subquery:

```sql
SELECT DISTINCT salary
FROM Employee
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

Result:

```text
Empty Set
```

Since it is a scalar subquery:

```text
NULL
```

Final Output:

| SecondHighestSalary |
| ------------------- |
| NULL                |

---

# EXISTS()

EXISTS behaves differently.

Example:

```sql
SELECT EXISTS(
    SELECT *
    FROM Employee
    WHERE salary > 1000
);
```

Result:

```text
0 (FALSE)
```

Because no rows exist.

---

# Common Interview Trap

## Query 1

```sql
SELECT salary
FROM Employee
WHERE salary > 1000;
```

Result:

```text
Empty Set
```

---

## Query 2

```sql
SELECT MAX(salary)
FROM Employee
WHERE salary > 1000;
```

Result:

```text
NULL
```

---

Many candidates incorrectly think both produce NULL.

They don't.

The first returns **no rows**.

The second returns **one row with NULL**.

---

# Mental Model

Think of SQL in two categories:

## Category 1: Row Returning Queries

```sql
SELECT *
SELECT salary
SELECT name
```

Output:

```text
Rows
```

No match:

```text
Empty Set
```

---

## Category 2: Value Producing Queries

```sql
MAX()
MIN()
AVG()
SUM()
COUNT()
Scalar Subquery
```

Output:

```text
Single Value
```

No match:

```text
NULL
```

Except:

```sql
COUNT()
```

which returns:

```text
0
```

---

# Interview Rules to Remember

### Rule 1

```sql
SELECT column
```

No matching rows → **Empty Set**

---

### Rule 2

```sql
MAX()
MIN()
AVG()
SUM()
```

Empty input → **NULL**

---

### Rule 3

```sql
COUNT()
```

Empty input → **0**

---

### Rule 4

```sql
SELECT (
    subquery
)
```

Subquery returns no row → **NULL**

---

### Rule 5

```sql
EXISTS(subquery)
```

No row exists → **FALSE (0)**

---

# Quick Revision Table

| Query Type      | Empty Condition Output |
| --------------- | ---------------------- |
| `SELECT column` | Empty Set              |
| `SELECT *`      | Empty Set              |
| `MAX()`         | NULL                   |
| `MIN()`         | NULL                   |
| `AVG()`         | NULL                   |
| `SUM()`         | NULL                   |
| `COUNT(*)`      | 0                      |
| Scalar Subquery | NULL                   |
| EXISTS()        | FALSE (0)              |

### Golden Rule

**If SQL is trying to return rows and finds none → Empty Set.**

**If SQL is trying to compute a value and has no data to compute → NULL (except COUNT, which returns 0).**
