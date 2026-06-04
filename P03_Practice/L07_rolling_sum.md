# LeetCode 1321: Restaurant Growth — Complete Notes

---

# 1. Problem Summary

Given a table:

```sql
Customer
+-------------+---------+------------+--------+
| customer_id | name    | visited_on | amount |
+-------------+---------+------------+--------+
```

Find:

For every day starting from the 7th day,

* Total revenue generated in the last 7 days
* Average revenue generated in the last 7 days

Output:

```sql
+------------+--------+---------------+
| visited_on | amount | average_amount|
+------------+--------+---------------+
```

---

# 2. Key Observation

### One customer ≠ One row per day

Input may contain:

| customer_id | visited_on | amount |
| ----------- | ---------- | ------ |
| 1           | 2019-01-01 | 100    |
| 2           | 2019-01-01 | 200    |
| 3           | 2019-01-01 | 50     |

Revenue of that day:

```sql
100 + 200 + 50 = 350
```

Therefore:

### First aggregate revenue per day

This is the most important observation.

---

# 3. What is Being Asked?

For every day:

Calculate revenue of

```text
Current Day
+
Previous 6 Days
```

Example:

For:

```text
2019-01-08
```

Need:

```text
2019-01-02
2019-01-03
2019-01-04
2019-01-05
2019-01-06
2019-01-07
2019-01-08
```

Total = 7-day revenue

Average = Total / 7

This is called:

## Rolling Window

or

## Sliding Window

---

# 4. Step-by-Step Implementation

---

## Step 1: Calculate Daily Revenue

### Query

```sql
SELECT
    visited_on,
    SUM(amount) AS daily_amount
FROM Customer
GROUP BY visited_on;
```

Output:

| visited_on | daily_amount |
| ---------- | ------------ |
| 01-01      | 100          |
| 01-02      | 150          |
| 01-03      | 200          |
| 01-04      | 120          |
| 01-05      | 300          |
| 01-06      | 250          |
| 01-07      | 180          |
| 01-08      | 220          |

---

### Why?

Because multiple customers can visit on the same day.

We need:

```text
One row per day
```

before applying any window calculation.

---

# Step 2: Create Rolling Sum

Use Window Function.

```sql
SUM(daily_amount)
OVER(
    ORDER BY visited_on
    ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
)
```

---

## Understanding Window Function

General Syntax:

```sql
AGG_FUNCTION()
OVER(
    PARTITION BY ...
    ORDER BY ...
)
```

Example:

```sql
SUM(daily_amount)
OVER(
    ORDER BY visited_on
)
```

Means:

```text
Calculate sum while preserving rows
```

Unlike GROUP BY, rows are not collapsed.

---

# Step 3: Understanding ROWS BETWEEN

Most Important Concept

```sql
ROWS BETWEEN 6 PRECEDING
AND CURRENT ROW
```

Meaning:

```text
Take current row
+
previous 6 rows
```

Total rows:

```text
7 rows
```

---

Example

Current Row:

```text
2019-01-08
```

Window becomes:

| Date  |
| ----- |
| 01-02 |
| 01-03 |
| 01-04 |
| 01-05 |
| 01-06 |
| 01-07 |
| 01-08 |

Exactly:

```text
7 rows
```

---

Visualization:

```text
Current Row
      ↓

01
02
03
04
05
06
07
08
```

Window:

```text
02 ← 6 preceding
03
04
05
06
07
08 ← current row
```

---

# Step 4: Assign Row Numbers

We need only complete 7-day windows.

Use:

```sql
ROW_NUMBER()
OVER(ORDER BY visited_on)
```

Output:

| Date  | rn |
| ----- | -- |
| 01-01 | 1  |
| 01-02 | 2  |
| 01-03 | 3  |
| 01-04 | 4  |
| 01-05 | 5  |
| 01-06 | 6  |
| 01-07 | 7  |
| 01-08 | 8  |

---

### Why ROW_NUMBER?

For:

```text
01-01
```

Window contains:

```text
Only 1 day
```

Not valid.

For:

```text
01-03
```

Window contains:

```text
Only 3 days
```

Not valid.

For:

```text
01-07
```

Window contains:

```text
7 complete days
```

Valid.

Therefore:

```sql
WHERE rn >= 7
```

---

# Step 5: Calculate Average

Given:

```text
7-day sum = amount
```

Average:

```sql
ROUND(amount / 7, 2)
```

Example:

```text
1400 / 7
=
200.00
```

---

# Complete Solution

```sql
WITH daily_sales AS
(
    SELECT
        visited_on,
        SUM(amount) AS daily_amount
    FROM Customer
    GROUP BY visited_on
),

window_sales AS
(
    SELECT
        visited_on,

        SUM(daily_amount)
        OVER(
            ORDER BY visited_on
            ROWS BETWEEN 6 PRECEDING
            AND CURRENT ROW
        ) AS amount,

        ROW_NUMBER()
        OVER(
            ORDER BY visited_on
        ) AS rn

    FROM daily_sales
)

SELECT
    visited_on,
    amount,
    ROUND(amount / 7, 2) AS average_amount
FROM window_sales
WHERE rn >= 7
ORDER BY visited_on;
```

---

# Dry Run

Daily Revenue:

| Date  | Revenue |
| ----- | ------- |
| 01-01 | 100     |
| 01-02 | 150     |
| 01-03 | 200     |
| 01-04 | 120     |
| 01-05 | 300     |
| 01-06 | 250     |
| 01-07 | 180     |

For row:

```text
01-07
```

Window:

```text
100
150
200
120
300
250
180
```

Sum:

```text
1300
```

Average:

```text
1300 / 7
=
185.71
```

Output:

| visited_on | amount | average_amount |
| ---------- | ------ | -------------- |
| 01-07      | 1300   | 185.71         |

---

# Important Terms for Interviews

## 1. Window Function

Performs calculations across rows while preserving individual rows.

Examples:

```sql
SUM() OVER()
AVG() OVER()
COUNT() OVER()
ROW_NUMBER()
RANK()
DENSE_RANK()
```

---

## 2. Rolling Sum

Also called:

```text
Running Sum
Moving Sum
Sliding Window Sum
```

Example:

```sql
SUM(...)
OVER(
ORDER BY date
ROWS BETWEEN 6 PRECEDING
AND CURRENT ROW
)
```

---

## 3. Sliding Window

Fixed-size range moving row by row.

Example:

```text
1 2 3 4 5 6 7
      ↓
2 3 4 5 6 7 8
      ↓
3 4 5 6 7 8 9
```

---

## 4. ROWS BETWEEN

Controls how many rows are included in the window.

Examples:

### Running Total

```sql
ROWS BETWEEN UNBOUNDED PRECEDING
AND CURRENT ROW
```

### Last 7 Rows

```sql
ROWS BETWEEN 6 PRECEDING
AND CURRENT ROW
```

### Previous + Next Rows

```sql
ROWS BETWEEN 1 PRECEDING
AND 1 FOLLOWING
```

---

## 5. ROW_NUMBER()

Assigns unique sequence numbers.

```sql
ROW_NUMBER()
OVER(ORDER BY date)
```

Output:

```text
1
2
3
4
5
...
```

Used for:

* Pagination
* Top N problems
* Deduplication
* Window filtering

---

# Pattern Learned from This Question

Whenever you see:

```text
Last 7 days
Last 30 days
Moving Average
Rolling Revenue
Running Total
Time-series Analytics
```

Think:

```text
1. Aggregate first (if needed)
2. Window Function
3. ORDER BY date
4. ROWS BETWEEN ...
5. Filter incomplete windows
```

This is one of the most important SQL window-function patterns asked in SDE-2 and Data Engineer interviews.
