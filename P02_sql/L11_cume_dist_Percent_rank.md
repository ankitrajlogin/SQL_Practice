# CUME_DIST() and PERCENT_RANK() – Complete Interview Notes

Both are **Window Ranking Functions** used to determine the relative position of a row within a dataset.

They answer:

```text
Where does this row stand among all rows?
```

But they calculate it differently.

---

# Quick Difference

| Function       | Meaning                               |
| -------------- | ------------------------------------- |
| CUME_DIST()    | Percentage of rows ≤ current row      |
| PERCENT_RANK() | Relative rank position of current row |

---

# Syntax

## CUME_DIST()

```sql
CUME_DIST()
OVER(
    PARTITION BY department
    ORDER BY salary
)
```

---

## PERCENT_RANK()

```sql
PERCENT_RANK()
OVER(
    PARTITION BY department
    ORDER BY salary
)
```

---

# Example Dataset

| Employee | Salary |
| -------- | ------ |
| A        | 100    |
| B        | 200    |
| C        | 300    |
| D        | 400    |
| E        | 500    |

Total Rows:

```text
N = 5
```

---

# Understanding PERCENT_RANK()

Formula:

```text
(rank - 1)
/
(total_rows - 1)
```

or

```text
(RANK() - 1)
/
(N - 1)
```

---

## Calculation

### Salary = 100

Rank:

```text
1
```

Formula:

```text
(1-1)/(5-1)
```

```text
0/4
```

```text
0
```

---

### Salary = 200

Rank:

```text
2
```

Formula:

```text
(2-1)/(5-1)
```

```text
1/4
```

```text
0.25
```

---

### Salary = 300

```text
(3-1)/(5-1)
```

```text
2/4
```

```text
0.50
```

---

### Salary = 400

```text
3/4
```

```text
0.75
```

---

### Salary = 500

```text
4/4
```

```text
1.00
```

---

Result

| Salary | Percent Rank |
| ------ | ------------ |
| 100    | 0.00         |
| 200    | 0.25         |
| 300    | 0.50         |
| 400    | 0.75         |
| 500    | 1.00         |

---

# Interpretation

For salary = 300

```text
PERCENT_RANK = 0.50
```

Meaning:

```text
This row is halfway through the ranking order.
```

NOT

```text
50% employees earn less than 300
```

That is a common interview mistake.

---

# Understanding CUME_DIST()

Formula:

```text
Rows <= Current Row
/
Total Rows
```

---

## Calculation

### Salary = 100

Rows ≤ 100

```text
1
```

Formula:

```text
1/5
```

```text
0.20
```

---

### Salary = 200

Rows ≤ 200

```text
100
200
```

Count:

```text
2
```

Formula:

```text
2/5
```

```text
0.40
```

---

### Salary = 300

Rows ≤ 300

```text
100
200
300
```

Count:

```text
3
```

Formula:

```text
3/5
```

```text
0.60
```

---

### Salary = 400

```text
4/5 = 0.80
```

---

### Salary = 500

```text
5/5 = 1.00
```

---

Result

| Salary | CUME_DIST |
| ------ | --------- |
| 100    | 0.20      |
| 200    | 0.40      |
| 300    | 0.60      |
| 400    | 0.80      |
| 500    | 1.00      |

---

# Major Difference

Notice first row:

### PERCENT_RANK

```text
0
```

### CUME_DIST

```text
0.20
```

because:

```text
1 row out of 5
```

already satisfies:

```text
salary <= 100
```

---

# Duplicate Values Example

This is where interview questions usually come from.

Table

| Salary |
| ------ |
| 100    |
| 200    |
| 200    |
| 300    |
| 400    |

---

# Step 1: RANK()

```sql
SELECT salary,
       RANK() OVER(ORDER BY salary)
FROM employee;
```

Result

| Salary | Rank |
| ------ | ---- |
| 100    | 1    |
| 200    | 2    |
| 200    | 2    |
| 300    | 4    |
| 400    | 5    |

---

# PERCENT_RANK()

Formula:

```text
(rank-1)/(n-1)
```

Total rows:

```text
5
```

---

Salary = 100

```text
(1-1)/4
=
0
```

---

Salary = 200

```text
(2-1)/4
=
0.25
```

Both rows get:

```text
0.25
```

---

Salary = 300

```text
(4-1)/4
=
0.75
```

---

Salary = 400

```text
(5-1)/4
=
1.00
```

---

Result

| Salary | Percent_Rank |
| ------ | ------------ |
| 100    | 0.00         |
| 200    | 0.25         |
| 200    | 0.25         |
| 300    | 0.75         |
| 400    | 1.00         |

---

# CUME_DIST()

Formula:

```text
rows <= current row
/
total rows
```

---

Salary = 100

Rows ≤ 100

```text
1
```

Result

```text
1/5
=
0.20
```

---

Salary = 200

Rows ≤ 200

```text
100
200
200
```

Count

```text
3
```

Result

```text
3/5
=
0.60
```

---

Salary = 300

```text
4/5
=
0.80
```

---

Salary = 400

```text
5/5
=
1.00
```

---

Result

| Salary | CUME_DIST |
| ------ | --------- |
| 100    | 0.20      |
| 200    | 0.60      |
| 200    | 0.60      |
| 300    | 0.80      |
| 400    | 1.00      |

---

# Why Are Duplicate Values Different?

For salary = 200:

### Percent Rank

Uses:

```text
RANK()
```

Rank is:

```text
2
```

Therefore:

```text
(2-1)/4
=
0.25
```

---

### CUME_DIST

Counts all rows:

```text
<= 200
```

which are:

```text
100
200
200
```

Count:

```text
3
```

Therefore:

```text
3/5
=
0.60
```

---

# Side-by-Side Comparison

| Salary | Rank | Percent_Rank | Cume_Dist |
| ------ | ---- | ------------ | --------- |
| 100    | 1    | 0.00         | 0.20      |
| 200    | 2    | 0.25         | 0.60      |
| 200    | 2    | 0.25         | 0.60      |
| 300    | 4    | 0.75         | 0.80      |
| 400    | 5    | 1.00         | 1.00      |

---

# Real Meaning

For Salary = 300

---

## Percent Rank = 0.75

Means:

```text
This row is at 75% of the ranking scale.
```

---

## Cume Dist = 0.80

Means:

```text
80% of employees
have salary <= 300.
```

This interpretation is usually more useful in analytics.

---

# Using PARTITION BY

Table

| Dept | Salary |
| ---- | ------ |
| IT   | 100    |
| IT   | 200    |
| IT   | 300    |
| HR   | 100    |
| HR   | 400    |

Query

```sql
SELECT *,
       CUME_DIST() OVER
       (
           PARTITION BY dept
           ORDER BY salary
       ) cd
FROM employee;
```

Calculations happen separately for:

```text
IT
```

and

```text
HR
```

---

# Common Interview Use Cases

## Top 10% Employees

```sql
WITH cte AS
(
    SELECT *,
           CUME_DIST() OVER
           (
               ORDER BY salary DESC
           ) cd
    FROM employee
)
SELECT *
FROM cte
WHERE cd <= 0.10;
```

---

## Bottom 20%

```sql
WITH cte AS
(
    SELECT *,
           CUME_DIST() OVER
           (
               ORDER BY salary
           ) cd
    FROM employee
)
SELECT *
FROM cte
WHERE cd <= 0.20;
```

---

## Salary Percentile

```sql
SELECT employee_name,
       salary,
       CUME_DIST() OVER
       (
           ORDER BY salary
       )
FROM employee;
```

---

# CUME_DIST vs NTILE

### NTILE(4)

```sql
NTILE(4)
```

Produces:

```text
Bucket 1
Bucket 2
Bucket 3
Bucket 4
```

Fixed groups.

---

### CUME_DIST

Produces:

```text
0.13
0.28
0.45
0.79
```

Continuous percentages.

---

# Interview Cheat Sheet

| Function       | Formula               |
| -------------- | --------------------- |
| ROW_NUMBER()   | Row Position          |
| RANK()         | Rank With Gaps        |
| DENSE_RANK()   | Rank Without Gaps     |
| NTILE(n)       | Divide Into n Buckets |
| PERCENT_RANK() | (Rank-1)/(N-1)        |
| CUME_DIST()    | Rows≤Current/N        |

---

# Memory Trick

### PERCENT_RANK()

Think:

```text
"How far am I in the ranking list?"
```

Uses:

```text
RANK()
```

---

### CUME_DIST()

Think:

```text
"What percentage of rows are less than or equal to me?"
```

Uses:

```text
COUNT(rows <= current)
```

---

## One-Line Interview Answer

```text
PERCENT_RANK() measures a row's relative rank position,
while CUME_DIST() measures the cumulative percentage of rows
less than or equal to the current row.
```

This is the exact distinction interviewers usually expect.
