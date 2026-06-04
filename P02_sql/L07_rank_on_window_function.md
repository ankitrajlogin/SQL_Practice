# Complete Notes on Ranking Window Functions in SQL

Ranking functions are among the most important window functions for SDE interviews.

They are used when you need:

* Top N records
* Highest salary
* Lowest salary
* Leaderboards
* Ranking within groups
* Duplicate handling
* Pagination
* Latest records

---

# Sample Data

Let's use this table throughout.

| Emp | Dept | Salary |
| --- | ---- | ------ |
| A   | IT   | 100    |
| B   | IT   | 90     |
| C   | IT   | 90     |
| D   | IT   | 80     |
| E   | IT   | 70     |

---

# 1. ROW_NUMBER()

Assigns a unique sequential number to every row.

```sql
SELECT *,
       ROW_NUMBER() OVER(
           ORDER BY salary DESC
       ) AS rn
FROM employee;
```

### Result

| Emp | Salary | rn |
| --- | ------ | -- |
| A   | 100    | 1  |
| B   | 90     | 2  |
| C   | 90     | 3  |
| D   | 80     | 4  |
| E   | 70     | 5  |

Notice:

Even though B and C have same salary,

they get different numbers.

---

## Characteristics

✅ No duplicate ranks

✅ Continuous numbering

❌ Does not handle ties

---

## When to Use

### Find Top 1 Employee

```sql
WITH cte AS
(
    SELECT *,
           ROW_NUMBER() OVER(
               ORDER BY salary DESC
           ) AS rn
    FROM employee
)
SELECT *
FROM cte
WHERE rn = 1;
```

---

### Latest Order per Customer

```sql
WITH cte AS
(
    SELECT *,
           ROW_NUMBER() OVER(
               PARTITION BY customer_id
               ORDER BY order_date DESC
           ) rn
    FROM orders
)
SELECT *
FROM cte
WHERE rn = 1;
```

Important Point

For rows having the same salary:
```
Ankit  10000
Rahul  10000
```

MySQL only knows:

ORDER BY salary

Both salaries are equal.

#### So MySQL is free to choose either row first.


---

# 2. RANK()

Provides same rank for duplicate values.

Skips rank numbers after duplicates.

```sql
SELECT *,
       RANK() OVER(
           ORDER BY salary DESC
       ) AS rank_no
FROM employee;
```

### Result

| Emp | Salary | Rank |
| --- | ------ | ---- |
| A   | 100    | 1    |
| B   | 90     | 2    |
| C   | 90     | 2    |
| D   | 80     | 4    |
| E   | 70     | 5    |

Notice:

```text
1
2
2
4
5
```

Rank 3 is skipped.

---

## Why?

Because two employees occupied rank 2.

---

## When to Use

### Competition Ranking

Example:

Olympics

```text
100m race

Gold  -> Rank 1
Silver -> Rank 2
Silver -> Rank 2
Next Athlete -> Rank 4
```

This is exactly how RANK works.

---

# 3. DENSE_RANK()

Provides same rank for duplicates.

Does NOT skip numbers.

```sql
SELECT *,
       DENSE_RANK() OVER(
           ORDER BY salary DESC
       ) AS dense_rank_no
FROM employee;
```

### Result

| Emp | Salary | Dense Rank |
| --- | ------ | ---------- |
| A   | 100    | 1          |
| B   | 90     | 2          |
| C   | 90     | 2          |
| D   | 80     | 3          |
| E   | 70     | 4          |

Notice:

```text
1
2
2
3
4
```

No gap.

---

## When to Use

### Top N Unique Values

Example:

Top 3 salaries

```sql
WITH cte AS
(
    SELECT *,
           DENSE_RANK() OVER(
               ORDER BY salary DESC
           ) dr
    FROM employee
)
SELECT *
FROM cte
WHERE dr <= 3;
```

Output

| Salary |
| ------ |
| 100    |
| 90     |
| 90     |
| 80     |

Top 3 unique salaries:

```text
100
90
80
```

---

# Difference Between ROW_NUMBER, RANK, DENSE_RANK

Input

| Salary |
| ------ |
| 100    |
| 90     |
| 90     |
| 80     |
| 70     |

### ROW_NUMBER

| Salary | Result |
| ------ | ------ |
| 100    | 1      |
| 90     | 2      |
| 90     | 3      |
| 80     | 4      |
| 70     | 5      |

---

### RANK

| Salary | Result |
| ------ | ------ |
| 100    | 1      |
| 90     | 2      |
| 90     | 2      |
| 80     | 4      |
| 70     | 5      |

---

### DENSE_RANK

| Salary | Result |
| ------ | ------ |
| 100    | 1      |
| 90     | 2      |
| 90     | 2      |
| 80     | 3      |
| 70     | 4      |

---

# PARTITION BY

Ranking usually becomes powerful with PARTITION BY.

Example:

| Emp | Dept | Salary |
| --- | ---- | ------ |
| A   | IT   | 100    |
| B   | IT   | 90     |
| C   | HR   | 120    |
| D   | HR   | 100    |

---

```sql
SELECT *,
       DENSE_RANK() OVER(
           PARTITION BY dept
           ORDER BY salary DESC
       ) dr
FROM employee;
```

### Result

| Emp | Dept | Salary | Rank |
| --- | ---- | ------ | ---- |
| A   | IT   | 100    | 1    |
| B   | IT   | 90     | 2    |
| C   | HR   | 120    | 1    |
| D   | HR   | 100    | 2    |

Ranking restarts for every department.

---

# NTILE()

Divides rows into buckets.

Example:

```sql
SELECT *,
       NTILE(4) OVER(
           ORDER BY salary DESC
       ) quartile
FROM employee;
```

Suppose 20 rows exist.

Result:

```text
Bucket 1 -> Top 25%
Bucket 2 -> Next 25%
Bucket 3 -> Next 25%
Bucket 4 -> Bottom 25%
```

---

## When to Use

* Percentile analysis
* Top 10%
* Top 25%
* Customer segmentation

---

# PERCENT_RANK()

Returns relative rank.

Formula:

```text
(rank - 1)
------------
(total rows - 1)
```

Example

| Salary | Percent Rank |
| ------ | ------------ |
| 100    | 0.00         |
| 90     | 0.25         |
| 90     | 0.25         |
| 80     | 0.75         |
| 70     | 1.00         |

---

## Use Cases

* Analytics
* Reporting
* Data Science

Rare in interviews.

---

# CUME_DIST()

Cumulative distribution.

Formula:

```text
Rows <= Current Row
-------------------
Total Rows
```

Example

| Salary | CUME_DIST |
| ------ | --------- |
| 100    | 0.20      |
| 90     | 0.60      |
| 90     | 0.60      |
| 80     | 0.80      |
| 70     | 1.00      |

---

# Most Important Interview Patterns

---

## Pattern 1: Top N Employees

```sql
ROW_NUMBER()
```

Example:

Top 3 employees.

---

## Pattern 2: Highest Salary Per Department

```sql
ROW_NUMBER()
```

or

```sql
DENSE_RANK()
```

---

## Pattern 3: Top N Salaries Per Department

```sql
DENSE_RANK()
```

Example:

LeetCode 185.

---

## Pattern 4: Latest Record Per User

```sql
ROW_NUMBER()
```

Example:

Latest order.

Latest login.

Latest transaction.

---

## Pattern 5: Leaderboard

```sql
RANK()
```

Example:

Game scores.

Sports ranking.

Competition ranking.

---

# Interview Decision Tree

### Need unique numbering?

Use:

```sql
ROW_NUMBER()
```

---

### Need same rank for duplicates?

Use:

```sql
RANK()
```

---

### Need same rank for duplicates but no gaps?

Use:

```sql
DENSE_RANK()
```

---

### Need percentile groups?

Use:

```sql
NTILE()
```

---

### Need percentage ranking?

Use:

```sql
PERCENT_RANK()
```

---

### Need cumulative percentage?

Use:

```sql
CUME_DIST()
```

---

# The 90% Interview Rule

For SQL interviews and LeetCode SQL 50:

| Function       | Frequency |
| -------------- | --------- |
| ROW_NUMBER()   | ⭐⭐⭐⭐⭐     |
| DENSE_RANK()   | ⭐⭐⭐⭐⭐     |
| RANK()         | ⭐⭐⭐⭐      |
| NTILE()        | ⭐         |
| PERCENT_RANK() | Rare      |
| CUME_DIST()    | Rare      |

If you master:

```sql
ROW_NUMBER()
RANK()
DENSE_RANK()
```

along with

```sql
PARTITION BY
ORDER BY
```

you can solve the majority of ranking-based SQL interview questions.
