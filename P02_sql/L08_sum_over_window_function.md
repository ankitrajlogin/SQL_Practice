# Complete Notes on `SUM() OVER()` in SQL

`SUM() OVER()` is one of the most important window functions for SQL interviews and real-world analytics.

---

# 1. What is `SUM() OVER()`?

A window function performs a calculation across a set of rows related to the current row **without collapsing rows**.

Normal aggregate:

```sql
SELECT SUM(salary)
FROM Employees;
```

Output:

| SUM(salary) |
| ----------- |
| 1000        |

Only one row remains.

---

Window function:

```sql
SELECT employee_id,
       salary,
       SUM(salary) OVER()
FROM Employees;
```

Output:

| employee_id | salary | total_salary |
| ----------- | ------ | ------------ |
| 1           | 100    | 1000         |
| 2           | 200    | 1000         |
| 3           | 300    | 1000         |
| 4           | 400    | 1000         |

Rows are preserved.

---

# 2. General Syntax

```sql
SUM(column_name)
OVER(
    PARTITION BY ...
    ORDER BY ...
    ROWS BETWEEN ...
)
```

All three clauses are optional.

---

# 3. Mental Model

For every row:

```text
1. Build a window
2. Apply SUM()
3. Return result
```

Think:

```text
Current Row
     ↓

+----------------+
| Window Rows    |
+----------------+

Apply SUM()
```

---

# 4. SUM() OVER()

## Example

Table:

| day | sales |
| --- | ----- |
| 1   | 100   |
| 2   | 200   |
| 3   | 300   |

Query:

```sql
SELECT day,
       sales,
       SUM(sales) OVER() AS total_sales
FROM Sales;
```

Output:

| day | sales | total_sales |
| --- | ----- | ----------- |
| 1   | 100   | 600         |
| 2   | 200   | 600         |
| 3   | 300   | 600         |

---

## What's Happening?

Every row sees:

```text
100
200
300
```

Window:

```text
Entire table
```

SUM:

```text
600
```

returned for each row.

---

# 5. PARTITION BY

Creates separate groups.

Table:

| emp | dept | salary |
| --- | ---- | ------ |
| A   | IT   | 100    |
| B   | IT   | 200    |
| C   | IT   | 300    |
| D   | HR   | 150    |
| E   | HR   | 250    |

Query:

```sql
SELECT emp,
       dept,
       salary,
       SUM(salary)
       OVER(
           PARTITION BY dept
       ) AS dept_total
FROM Employees;
```

---

Output

| emp | dept | salary | dept_total |
| --- | ---- | ------ | ---------- |
| A   | IT   | 100    | 600        |
| B   | IT   | 200    | 600        |
| C   | IT   | 300    | 600        |
| D   | HR   | 150    | 400        |
| E   | HR   | 250    | 400        |

---

## Internal View

IT Window:

```text
100
200
300

SUM = 600
```

HR Window:

```text
150
250

SUM = 400
```

---

# 6. ORDER BY

Creates a running window.

Query:

```sql
SELECT day,
       sales,
       SUM(sales)
       OVER(
           ORDER BY day
       ) AS running_total
FROM Sales;
```

---

Output

| day | sales | running_total |
| --- | ----- | ------------- |
| 1   | 100   | 100           |
| 2   | 200   | 300           |
| 3   | 300   | 600           |

---

## Internal Execution

### Row 1

Window:

```text
100
```

Sum:

```text
100
```

---

### Row 2

Window:

```text
100
200
```

Sum:

```text
300
```

---

### Row 3

Window:

```text
100
200
300
```

Sum:

```text
600
```

---

# 7. PARTITION BY + ORDER BY

Most common interview pattern.

Query:

```sql
SELECT emp,
       dept,
       salary,
       SUM(salary)
       OVER(
            PARTITION BY dept
            ORDER BY salary
       ) AS running_salary
FROM Employees;
```

---

Output

| emp | dept | salary | running_salary |
| --- | ---- | ------ | -------------- |
| A   | IT   | 100    | 100            |
| B   | IT   | 200    | 300            |
| C   | IT   | 300    | 600            |
| D   | HR   | 150    | 150            |
| E   | HR   | 250    | 400            |

---

## Internal View

IT:

```text
100
100+200
100+200+300
```

Result:

```text
100
300
600
```

---

HR:

```text
150
150+250
```

Result:

```text
150
400
```

---

# 8. Hidden Window Frame

Most people don't know this.

When you write:

```sql
SUM(salary)
OVER(
    ORDER BY id
)
```

SQL internally converts it to:

```sql
SUM(salary)
OVER(
    ORDER BY id
    ROWS BETWEEN
    UNBOUNDED PRECEDING
    AND CURRENT ROW
)
```

---

Meaning:

```text
First Row
     ↓
Current Row
```

Take everything in between.

---

# 9. Explicit Window Frames

## Running Total

```sql
SUM(amount)
OVER(
    ORDER BY id
    ROWS BETWEEN
    UNBOUNDED PRECEDING
    AND CURRENT ROW
)
```

---

## Moving Sum

Current row + previous 2 rows.

```sql
SUM(amount)
OVER(
    ORDER BY id
    ROWS BETWEEN
    2 PRECEDING
    AND CURRENT ROW
)
```

---

Example

| id | amount |
| -- | ------ |
| 1  | 100    |
| 2  | 200    |
| 3  | 300    |
| 4  | 400    |

---

For row 4:

Window:

```text
200
300
400
```

Sum:

```text
900
```

---

# 10. Real Interview Patterns

---

## Running Revenue

```sql
SELECT order_date,
       revenue,
       SUM(revenue)
       OVER(
           ORDER BY order_date
       )
FROM Orders;
```

---

## Running Account Balance

```sql
SELECT transaction_date,
       amount,
       SUM(amount)
       OVER(
           ORDER BY transaction_date
       ) AS balance
FROM Transactions;
```

---

## Cumulative Users

```sql
SELECT signup_date,
       COUNT(*) AS users,
       SUM(COUNT(*))
       OVER(
           ORDER BY signup_date
       ) AS cumulative_users
FROM Users
GROUP BY signup_date;
```

---

## LeetCode 1204

```sql
SELECT person_name
FROM
(
    SELECT *,
           SUM(weight)
           OVER(
               ORDER BY turn
           ) AS total_weight
    FROM Queue
) t
WHERE total_weight <= 1000
ORDER BY turn DESC
LIMIT 1;
```

---

# SUM() OVER() vs GROUP BY

| Feature           | GROUP BY | SUM() OVER() |
| ----------------- | -------- | ------------ |
| Rows preserved    | ❌        | ✅            |
| Aggregation       | ✅        | ✅            |
| Running total     | ❌        | ✅            |
| Ranking support   | ❌        | ✅            |
| Partition support | Limited  | Powerful     |

---

# SQL Execution Order

```text
FROM

JOIN

WHERE

GROUP BY

HAVING

WINDOW FUNCTIONS

SELECT

ORDER BY

LIMIT
```

Window functions execute **after GROUP BY**.

---

# SDE-2 Interview Cheat Sheet

### Total Sum

```sql
SUM(col) OVER()
```

---

### Sum Per Group

```sql
SUM(col)
OVER(
    PARTITION BY dept
)
```

---

### Running Total

```sql
SUM(col)
OVER(
    ORDER BY date
)
```

---

### Running Total Per Group

```sql
SUM(col)
OVER(
    PARTITION BY dept
    ORDER BY date
)
```

---

### Moving Sum

```sql
SUM(col)
OVER(
    ORDER BY date
    ROWS BETWEEN
    2 PRECEDING
    AND CURRENT ROW
)
```

---

# Key Interview Rule

When you hear:

```text
Running Total
Cumulative Sum
Balance
Revenue Till Date
Inventory Used
Passengers Entering
Budget Consumed
```

Immediately think:

```sql
SUM(column)
OVER(
    ORDER BY something
)
```

This is one of the most frequently tested SQL window function patterns in SDE-2 interviews and LeetCode SQL problems.
