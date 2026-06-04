# Complete Window Functions Notes for SQL Interviews (SDE-1 / SDE-2)

Window Functions are one of the most important SQL concepts for interviews.

Questions from:

* Amazon
* Google
* Microsoft
* Uber
* Walmart
* Atlassian
* Goldman Sachs
* LeetCode SQL 50

frequently use window functions.

---

# What is a Window Function?

A Window Function performs calculations across a set of rows related to the current row **without collapsing rows**.

Unlike `GROUP BY`, window functions keep all rows.

Example:

| Employee | Salary |
| -------- | ------ |
| A        | 100    |
| B        | 90     |
| C        | 80     |

```sql
SELECT *,
       AVG(salary) OVER() AS avg_salary
FROM employee;
```

Output:

| Employee | Salary | Avg Salary |
| -------- | ------ | ---------- |
| A        | 100    | 90         |
| B        | 90     | 90         |
| C        | 80     | 90         |

Rows remain intact.

---

# Window Function Syntax

```sql
function_name() OVER(
    PARTITION BY column
    ORDER BY column
    ROWS/RANGE frame_clause
)
```

Components:

```text
OVER()
│
├── PARTITION BY
├── ORDER BY
└── FRAME CLAUSE
```

Not every component is required.

---

# Execution Order

SQL execution:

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

Window functions execute after:

```sql
GROUP BY
HAVING
```

but before final ordering.

---

# Types of Window Functions

There are 4 major categories.

---

# 1. Ranking Functions

Used for:

* Top N records
* Leaderboards
* Highest salary
* Ranking employees

Functions:

```sql
ROW_NUMBER()
RANK()
DENSE_RANK()
NTILE()
```

---

# ROW_NUMBER()

Assigns unique sequential numbers.

Input:

| Salary |
| ------ |
| 100    |
| 90     |
| 90     |
| 80     |

```sql
SELECT salary,
       ROW_NUMBER() OVER(
           ORDER BY salary DESC
       ) rn
FROM employee;
```

Output:

| Salary | RN |
| ------ | -- |
| 100    | 1  |
| 90     | 2  |
| 90     | 3  |
| 80     | 4  |

### Use Cases

* Latest order
* First login
* Remove duplicates
* Top 1 record

---

# RANK()

Handles ties.

```sql
SELECT salary,
       RANK() OVER(
           ORDER BY salary DESC
       ) rnk
FROM employee;
```

Output:

| Salary | Rank |
| ------ | ---- |
| 100    | 1    |
| 90     | 2    |
| 90     | 2    |
| 80     | 4    |

Rank 3 skipped.

---

### Use Cases

* Sports rankings
* Competition rankings
* Leaderboards

---

# DENSE_RANK()

Handles ties without gaps.

```sql
SELECT salary,
       DENSE_RANK() OVER(
           ORDER BY salary DESC
       ) dr
FROM employee;
```

Output:

| Salary | Dense Rank |
| ------ | ---------- |
| 100    | 1          |
| 90     | 2          |
| 90     | 2          |
| 80     | 3          |

---

### Use Cases

* Top 3 salaries
* Department Top Salaries
* Category Top Products

LeetCode 185 uses this pattern.

---

# NTILE()

Creates buckets.

```sql
SELECT salary,
       NTILE(4) OVER(
           ORDER BY salary DESC
       ) bucket
FROM employee;
```

Output:

```text
Bucket 1 → Top 25%
Bucket 2 → Next 25%
Bucket 3 → Next 25%
Bucket 4 → Bottom 25%
```

### Use Cases

* Percentiles
* Customer Segmentation

---

# 2. Aggregate Window Functions

Aggregate functions can also work as window functions.

Functions:

```sql
SUM()
AVG()
COUNT()
MIN()
MAX()
```

---

# SUM()

Department-wise salary total.

```sql
SELECT *,
       SUM(salary) OVER(
           PARTITION BY department
       ) dept_total
FROM employee;
```

Output:

| Emp | Dept | Salary | Total |
| --- | ---- | ------ | ----- |
| A   | IT   | 100    | 190   |
| B   | IT   | 90     | 190   |

---

# AVG()

```sql
SELECT *,
       AVG(salary) OVER(
           PARTITION BY department
       ) avg_sal
FROM employee;
```

Output:

| Emp | Dept | Avg Salary |
| --- | ---- | ---------- |
| A   | IT   | 95         |
| B   | IT   | 95         |

---

# COUNT()

```sql
SELECT *,
       COUNT(*) OVER(
           PARTITION BY department
       ) employee_count
FROM employee;
```

Output:

| Dept | Count |
| ---- | ----- |
| IT   | 5     |
| IT   | 5     |
| IT   | 5     |

---

# MAX()

```sql
SELECT *,
       MAX(salary) OVER(
           PARTITION BY department
       ) max_salary
FROM employee;
```

---

# MIN()

```sql
SELECT *,
       MIN(salary) OVER(
           PARTITION BY department
       ) min_salary
FROM employee;
```

---

# 3. Value Functions

Used to access other rows.

Functions:

```sql
LAG()
LEAD()
FIRST_VALUE()
LAST_VALUE()
NTH_VALUE()
```

---

# LAG()

Returns previous row value.

Input:

| Month | Sales |
| ----- | ----- |
| Jan   | 100   |
| Feb   | 120   |
| Mar   | 150   |

```sql
SELECT *,
       LAG(sales) OVER(
           ORDER BY month
       ) prev_sales
FROM sales;
```

Output:

| Month | Sales | Prev |
| ----- | ----- | ---- |
| Jan   | 100   | NULL |
| Feb   | 120   | 100  |
| Mar   | 150   | 120  |

---

### Use Cases

* Month-over-month growth
* Previous transaction
* Previous login

---

# LEAD()

Returns next row value.

```sql
SELECT *,
       LEAD(sales) OVER(
           ORDER BY month
       ) next_sales
FROM sales;
```

Output:

| Month | Sales | Next |
| ----- | ----- | ---- |
| Jan   | 100   | 120  |
| Feb   | 120   | 150  |
| Mar   | 150   | NULL |

---

### Use Cases

* Future value analysis
* Retention problems

---

# FIRST_VALUE()

Returns first value in window.

```sql
SELECT *,
       FIRST_VALUE(salary) OVER(
           ORDER BY salary DESC
       ) highest_salary
FROM employee;
```

Output:

Highest salary repeated.

---

# LAST_VALUE()

Returns last value in frame.

```sql
SELECT *,
       LAST_VALUE(salary) OVER(
           ORDER BY salary
           ROWS BETWEEN UNBOUNDED PRECEDING
                    AND UNBOUNDED FOLLOWING
       )
FROM employee;
```

Without frame clause it often gives unexpected results.

---

# NTH_VALUE()

Returns nth row value.

```sql
SELECT *,
       NTH_VALUE(salary,2) OVER(
           ORDER BY salary DESC
       )
FROM employee;
```

Returns 2nd highest salary.

---

# 4. Distribution Functions

Used in analytics.

Functions:

```sql
PERCENT_RANK()
CUME_DIST()
```

---

# PERCENT_RANK()

Formula:

\frac{Rank-1}{TotalRows-1}

Example:

| Salary | Percent Rank |
| ------ | ------------ |
| 100    | 0.00         |
| 90     | 0.25         |
| 80     | 0.50         |
| 70     | 0.75         |

---

### Use Cases

* Analytics
* Data Science
* Reporting

---

# CUME_DIST()

Formula:  
```
CUME_DIST =
(Number of rows with value <= current value)/(Total number of rows)
```

Example:

| Salary | CUME_DIST |
| ------ | --------- |
| 100    | 0.20      |
| 90     | 0.60      |
| 90     | 0.60      |
| 80     | 0.80      |
| 70     | 1.00      |

---

# PARTITION BY

Creates groups.

```sql
PARTITION BY department
```

Example:

```sql
ROW_NUMBER() OVER(
    PARTITION BY department
    ORDER BY salary DESC
)
```

Meaning:

```text
For each department:
    Rank employees separately
```

---

# ORDER BY inside OVER()

Used to define ordering within partition.

```sql
OVER(
    PARTITION BY department
    ORDER BY salary DESC
)
```

Without ORDER BY:

```sql
SUM() OVER(
    PARTITION BY department
)
```

works.

But:

```sql
ROW_NUMBER()
```

requires ORDER BY.

---

# Window Frame Clause

Controls which rows are visible.

Syntax:

```sql
ROWS BETWEEN ...
```

Most common:

```sql
ROWS BETWEEN UNBOUNDED PRECEDING
         AND CURRENT ROW
```

Meaning:

```text
Beginning → Current Row
```

Used for running totals.

---

# Running Total

Input:

| Day | Sales |
| --- | ----- |
| 1   | 100   |
| 2   | 200   |
| 3   | 300   |

Query:

```sql
SELECT *,
       SUM(sales) OVER(
           ORDER BY day
           ROWS BETWEEN UNBOUNDED PRECEDING
                    AND CURRENT ROW
       ) running_total
FROM sales;
```

Output:

| Day | Running Total |
| --- | ------------- |
| 1   | 100           |
| 2   | 300           |
| 3   | 600           |

---

# Most Common Interview Patterns

---

## Latest Order Per Customer

```sql
ROW_NUMBER()
```

```sql
PARTITION BY customer_id
ORDER BY order_date DESC
```

---

## Highest Salary Per Department

```sql
ROW_NUMBER()
```

or

```sql
DENSE_RANK()
```

---

## Top 3 Salaries Per Department

```sql
DENSE_RANK()
```

LeetCode 185.

---

## Month-over-Month Growth

```sql
LAG()
```

---

## Running Total

```sql
SUM() OVER()
```

with frame clause.

---

## Remove Duplicates

```sql
ROW_NUMBER()
```

```sql
PARTITION BY duplicate_columns
```

Keep:

```sql
WHERE rn = 1
```

---

# Window Functions Interview Cheat Sheet

| Requirement           | Function     |
| --------------------- | ------------ |
| Top Employee          | ROW_NUMBER   |
| Latest Record         | ROW_NUMBER   |
| Competition Rank      | RANK         |
| Top N Salaries        | DENSE_RANK   |
| Running Total         | SUM OVER     |
| Previous Row          | LAG          |
| Next Row              | LEAD         |
| Department Average    | AVG OVER     |
| Department Maximum    | MAX OVER     |
| First Value           | FIRST_VALUE  |
| Last Value            | LAST_VALUE   |
| Percentile            | NTILE        |
| Percentage Rank       | PERCENT_RANK |
| Cumulative Percentage | CUME_DIST    |

# Golden Interview Rule

Whenever you hear:

```text
Per Department
Per Customer
Per User
Per Product
Top N
Latest
Previous
Running Total
Rank
```

Think:

```sql
WINDOW FUNCTION
PARTITION BY
ORDER BY
```

Mastering these concepts will solve most advanced SQL interview questions, including a large portion of the LeetCode SQL 50 set and common SDE-2 SQL rounds.
