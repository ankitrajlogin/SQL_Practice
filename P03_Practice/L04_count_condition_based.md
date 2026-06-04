# LeetCode 1211: Queries Quality and Percentage

## Complete Interview Notes

This is one of the most important SQL aggregation questions because it teaches:

```text
GROUP BY
AVG()
SUM(IF())
Conditional Aggregation
Percentage Calculation
ROUND()
```

The real goal of this problem is not the formula itself.

The goal is to teach:

```text
How to count rows satisfying a condition.
How to calculate percentages.
How to perform aggregations per group.
```

---

# Problem Statement

Table:

| query_name | result           | position | rating |
| ---------- | ---------------- | -------- | ------ |
| Dog        | Golden Retriever | 1        | 5      |
| Dog        | German Shepherd  | 2        | 4      |
| Dog        | Mule             | 200      | 1      |

Need:

| query_name | quality | poor_query_percentage |
| ---------- | ------- | --------------------- |
| Dog        | ?       | ?                     |

---

# Part 1: Query Quality

Definition:

```text
Quality
=
Average of
(rating / position)
```

Formula:

```text
Σ(rating / position)
-------------------
Total rows
```

---

## Example

| rating | position |
| ------ | -------- |
| 5      | 1        |
| 4      | 2        |
| 1      | 200      |

Calculate:

```text
5/1 = 5
4/2 = 2
1/200 = 0.005
```

Average:

```text
(5 + 2 + 0.005)
/
3
```

```text
7.005 / 3
```

```text
2.335
```

Rounded:

```text
2.34
```

---

## SQL

### Method 1

```sql
AVG(rating / position)
```

Best method.

---

### Method 2

```sql
SUM(rating / position)
/
COUNT(*)
```

Same result.

---

# Why AVG is Better

Instead of:

```sql
SUM(...)
/
COUNT(...)
```

SQL already provides:

```sql
AVG(...)
```

Cleaner.

---

# Part 2: Poor Query Percentage

Definition:

```text
Poor Query
=
rating < 3
```

Need:

```text
Poor Query %
=
(Number of poor queries)
/
(Total queries)
× 100
```

---

# Example

| rating |
| ------ |
| 5      |
| 4      |
| 1      |
| 2      |

Poor Queries:

```text
1
2
```

Count:

```text
2
```

Total:

```text
4
```

Percentage:

```text
2/4 × 100
```

```text
50%
```

---

# How to Count Condition-Based Rows

This is the most important concept.

---

## Method 1 (Recommended)

```sql
SUM(
    IF(rating < 3, 1, 0)
)
```

---

Example

| rating |
| ------ |
| 5      |
| 4      |
| 1      |
| 2      |

Convert:

```sql
IF(rating<3,1,0)
```

Result:

| value |
| ----- |
| 0     |
| 0     |
| 1     |
| 1     |

SUM:

```text
0+0+1+1
```

```text
2
```

Perfect.

---

# Why COUNT(IF()) Is Wrong

Many people write:

```sql
COUNT(
    IF(rating<3,1,0)
)
```

---

Result:

| value |
| ----- |
| 0     |
| 0     |
| 1     |
| 1     |

COUNT counts:

```text
All NON NULL values
```

Both:

```text
0
1
```

are non-null.

So:

```sql
COUNT(...)
```

returns:

```text
4
```

Wrong.

---

# Important Interview Rule

Use:

```sql
SUM(IF(condition,1,0))
```

for counting matching rows.

---

Not:

```sql
COUNT(IF(condition,1,0))
```

---

# Alternative Using CASE

Equivalent:

```sql
SUM(
    CASE
        WHEN rating < 3 THEN 1
        ELSE 0
    END
)
```

Used frequently in interviews.

---

# Calculating Percentage

Poor Queries:

```sql
SUM(IF(rating<3,1,0))
```

Total Queries:

```sql
COUNT(*)
```

Formula:

```sql
SUM(IF(rating<3,1,0))
*100
/
COUNT(*)
```

---

# Why Multiply By 100?

Without:

```sql
*100
```

Result:

```text
0.50
```

With:

```sql
*100
```

Result:

```text
50.00
```

---

# ROUND()

Problem requires:

```text
Round to 2 decimal places
```

Use:

```sql
ROUND(value,2)
```

---

Example

```sql
ROUND(50.5555,2)
```

Output:

```text
50.56
```

---

# GROUP BY

Question asks:

```text
For each query_name
```

Whenever you see:

```text
Per User
Per Product
Per Query
Per Department
Per Machine
```

Think:

```sql
GROUP BY
```

---

Here:

```sql
GROUP BY query_name
```

---

# Complete Solution

```sql
SELECT
    query_name,
    ROUND(
        AVG(rating / position),
        2
    ) AS quality,
    ROUND(
        SUM(
            IF(rating < 3,1,0)
        ) * 100
        / COUNT(*),
        2
    ) AS poor_query_percentage
FROM Queries
GROUP BY query_name;
```

---

# SQL Execution Flow

### Step 1

```sql
FROM Queries
```

Load rows.

---

### Step 2

```sql
GROUP BY query_name
```

Create groups.

---

Example:

Group 1:

```text
Dog
```

Group 2:

```text
Cat
```

---

### Step 3

Calculate:

```sql
AVG(rating/position)
```

for each group.

---

### Step 4

Calculate:

```sql
SUM(IF(rating<3,1,0))
```

for each group.

---

### Step 5

Calculate percentage.

---

### Step 6

Apply:

```sql
ROUND(...,2)
```

---

### Step 7

Return results.

---

# Most Important Interview Pattern Learned

## Conditional Aggregation

This is an SDE-2 favorite.

Pattern:

```sql
SUM(
    IF(condition,1,0)
)
```

or

```sql
SUM(
    CASE
        WHEN condition THEN 1
        ELSE 0
    END
)
```

---

# Common Examples

## Successful Orders

```sql
SUM(
    IF(status='SUCCESS',1,0)
)
```

---

## Active Users

```sql
SUM(
    IF(is_active=1,1,0)
)
```

---

## Confirmed Messages

```sql
SUM(
    IF(action='confirmed',1,0)
)
```

---

## Failed Payments

```sql
SUM(
    IF(payment_status='FAILED',1,0)
)
```

---

# SDE-2 Cheat Sheet

### Average

```sql
AVG(column)
```

---

### Count Condition

```sql
SUM(IF(condition,1,0))
```

---

### Percentage

```sql
SUM(IF(condition,1,0))
*100
/
COUNT(*)
```

---

### Round

```sql
ROUND(value,2)
```

---

### Grouping

```sql
GROUP BY column
```

---

### Golden Interview Pattern

```sql
GROUP BY
→ Conditional Count
→ Percentage
→ ROUND
```

This exact pattern appears repeatedly in analytics systems, dashboards, user engagement metrics, success rates, conversion funnels, confirmation rates, and SQL interview questions.
