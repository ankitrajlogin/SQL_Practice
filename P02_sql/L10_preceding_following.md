# SQL Window Frame: PRECEDING and FOLLOWING

`PRECEDING` and `FOLLOWING` are used inside a **window frame** to define which rows should participate in a window calculation.

They are most commonly used with:

```sql
SUM()
AVG()
COUNT()
MIN()
MAX()
FIRST_VALUE()
LAST_VALUE()
NTH_VALUE()
```

---

# Why Do We Need PRECEDING and FOLLOWING?

Suppose we have:

| Day | Sales |
| --- | ----- |
| 1   | 100   |
| 2   | 200   |
| 3   | 300   |
| 4   | 400   |
| 5   | 500   |

If we write:

```sql
SELECT *,
       SUM(sales) OVER(ORDER BY day)
FROM sales;
```

Result:

| Day | Sales | Running Total |
| --- | ----- | ------------- |
| 1   | 100   | 100           |
| 2   | 200   | 300           |
| 3   | 300   | 600           |
| 4   | 400   | 1000          |
| 5   | 500   | 1500          |

MySQL automatically uses:

```sql
ROWS BETWEEN UNBOUNDED PRECEDING
         AND CURRENT ROW
```

Meaning:

```text
Start from first row
Until current row
```

---

# Window Frame Syntax

```sql
OVER(
    ORDER BY column
    ROWS BETWEEN start_point
             AND end_point
)
```

Example:

```sql
ROWS BETWEEN 2 PRECEDING
         AND CURRENT ROW
```

---

# Understanding PRECEDING

PRECEDING means:

```text
Rows before current row
```

---

## Example

```sql
ROWS BETWEEN 2 PRECEDING
         AND CURRENT ROW
```

Current Row = Day 4

Table:

| Day | Sales |
| --- | ----- |
| 1   | 100   |
| 2   | 200   |
| 3   | 300   |
| 4   | 400   |
| 5   | 500   |

Frame becomes:

```text
Day 2
Day 3
Day 4
```

because:

```text
2 rows before current row
+
current row
```

---

## Example Query

```sql
SELECT *,
       SUM(sales) OVER(
           ORDER BY day
           ROWS BETWEEN 2 PRECEDING
                    AND CURRENT ROW
       ) AS moving_sum
FROM sales;
```

---

### Calculation

Day 1

```text
100
```

Sum = 100

---

Day 2

```text
100 + 200
```

Sum = 300

---

Day 3

```text
100 + 200 + 300
```

Sum = 600

---

Day 4

```text
200 + 300 + 400
```

Sum = 900

---

Day 5

```text
300 + 400 + 500
```

Sum = 1200

---

Result

| Day | Sales | Moving Sum |
| --- | ----- | ---------- |
| 1   | 100   | 100        |
| 2   | 200   | 300        |
| 3   | 300   | 600        |
| 4   | 400   | 900        |
| 5   | 500   | 1200       |

---

# Understanding FOLLOWING

FOLLOWING means:

```text
Rows after current row
```

---

Example

```sql
ROWS BETWEEN CURRENT ROW
         AND 2 FOLLOWING
```

Current Row = Day 2

Frame:

```text
Day 2
Day 3
Day 4
```

---

Query

```sql
SELECT *,
       SUM(sales) OVER(
           ORDER BY day
           ROWS BETWEEN CURRENT ROW
                    AND 2 FOLLOWING
       ) AS future_sum
FROM sales;
```

---

Result

| Day | Sales | Future Sum |
| --- | ----- | ---------- |
| 1   | 100   | 600        |
| 2   | 200   | 900        |
| 3   | 300   | 1200       |
| 4   | 400   | 900        |
| 5   | 500   | 500        |

---

Day 1

```text
100+200+300
```

= 600

---

Day 4

```text
400+500
```

= 900

---

# Combining PRECEDING and FOLLOWING

Example

```sql
ROWS BETWEEN 1 PRECEDING
         AND 1 FOLLOWING
```

Current Row = Day 3

Frame:

```text
Day 2
Day 3
Day 4
```

---

Query

```sql
SELECT *,
       AVG(sales) OVER(
           ORDER BY day
           ROWS BETWEEN 1 PRECEDING
                    AND 1 FOLLOWING
       ) AS moving_avg
FROM sales;
```

---

Calculation

Day 3

```text
(200+300+400)/3
```

= 300

---

Result

| Day | Sales | Moving Avg |
| --- | ----- | ---------- |
| 1   | 100   | 150        |
| 2   | 200   | 200        |
| 3   | 300   | 300        |
| 4   | 400   | 400        |
| 5   | 500   | 450        |

---

# CURRENT ROW

Means:

```text
Current row itself
```

Example:

```sql
ROWS BETWEEN CURRENT ROW
         AND CURRENT ROW
```

Only current row participates.

Result:

```text
same value
```

---

# UNBOUNDED PRECEDING

Means:

```text
Start from first row
```

Example

```sql
ROWS BETWEEN UNBOUNDED PRECEDING
         AND CURRENT ROW
```

Frame for Day 4:

```text
Day1
Day2
Day3
Day4
```

Used for:

```text
Running Total
Running Average
Cumulative Sum
```

---

Example

```sql
SELECT *,
       SUM(sales) OVER(
           ORDER BY day
           ROWS BETWEEN UNBOUNDED PRECEDING
                    AND CURRENT ROW
       )
FROM sales;
```

---

Result

| Day | Running Total |
| --- | ------------- |
| 1   | 100           |
| 2   | 300           |
| 3   | 600           |
| 4   | 1000          |
| 5   | 1500          |

---

# UNBOUNDED FOLLOWING

Means:

```text
Until last row
```

Example

```sql
ROWS BETWEEN CURRENT ROW
         AND UNBOUNDED FOLLOWING
```

For Day 3:

```text
Day3
Day4
Day5
```

---

Query

```sql
SELECT *,
       SUM(sales) OVER(
           ORDER BY day
           ROWS BETWEEN CURRENT ROW
                    AND UNBOUNDED FOLLOWING
       )
FROM sales;
```

---

Result

| Day | Sum Remaining |
| --- | ------------- |
| 1   | 1500          |
| 2   | 1400          |
| 3   | 1200          |
| 4   | 900           |
| 5   | 500           |

---

# PRECEDING/FOLLOWING with FIRST_VALUE

```sql
FIRST_VALUE(sales)
OVER(
    ORDER BY day
    ROWS BETWEEN UNBOUNDED PRECEDING
             AND CURRENT ROW
)
```

Returns:

```text
First value in frame
```

---

# PRECEDING/FOLLOWING with LAST_VALUE

Most Interview Questions Come Here.

---

Wrong:

```sql
SELECT *,
       LAST_VALUE(sales)
       OVER(ORDER BY day)
FROM sales;
```

Many expect:

```text
500
500
500
500
500
```

But get:

| Day | Last_Value |
| --- | ---------- |
| 1   | 100        |
| 2   | 200        |
| 3   | 300        |
| 4   | 400        |
| 5   | 500        |

Why?

Default frame:

```sql
UNBOUNDED PRECEDING
TO CURRENT ROW
```

Current row is the last row in the frame.

---

To get true last value:

```sql
SELECT *,
       LAST_VALUE(sales)
       OVER(
           ORDER BY day
           ROWS BETWEEN UNBOUNDED PRECEDING
                    AND UNBOUNDED FOLLOWING
       )
FROM sales;
```

Result

| Day | Last_Value |
| --- | ---------- |
| 1   | 500        |
| 2   | 500        |
| 3   | 500        |
| 4   | 500        |
| 5   | 500        |

---

# PRECEDING/FOLLOWING with NTH_VALUE

Example

```sql
NTH_VALUE(sales,2)
OVER(
    ORDER BY day
    ROWS BETWEEN UNBOUNDED PRECEDING
             AND UNBOUNDED FOLLOWING
)
```

Frame:

```text
100
200
300
400
500
```

2nd value:

```text
200
```

Result

| Day | nth_value |
| --- | --------- |
| 1   | 200       |
| 2   | 200       |
| 3   | 200       |
| 4   | 200       |
| 5   | 200       |

---

# Most Common Interview Patterns

## Running Total

```sql
ROWS BETWEEN UNBOUNDED PRECEDING
         AND CURRENT ROW
```

---

## Moving Average (3 Days)

```sql
ROWS BETWEEN 2 PRECEDING
         AND CURRENT ROW
```

---

## Centered Moving Average

```sql
ROWS BETWEEN 1 PRECEDING
         AND 1 FOLLOWING
```

---

## Remaining Sum

```sql
ROWS BETWEEN CURRENT ROW
         AND UNBOUNDED FOLLOWING
```

---

## True LAST_VALUE

```sql
ROWS BETWEEN UNBOUNDED PRECEDING
         AND UNBOUNDED FOLLOWING
```

---

# Interview Cheat Sheet

| Clause              | Meaning       |
| ------------------- | ------------- |
| 1 PRECEDING         | 1 row before  |
| 2 PRECEDING         | 2 rows before |
| CURRENT ROW         | current row   |
| 1 FOLLOWING         | 1 row after   |
| 2 FOLLOWING         | 2 rows after  |
| UNBOUNDED PRECEDING | first row     |
| UNBOUNDED FOLLOWING | last row      |

### Visual Memory

For current row = Day 3:

```text
Day1 Day2 [Day3] Day4 Day5
```

```sql
1 PRECEDING
```

```text
Day2
```

```sql
CURRENT ROW
```

```text
Day3
```

```sql
1 FOLLOWING
```

```text
Day4
```

```sql
ROWS BETWEEN 1 PRECEDING
         AND 1 FOLLOWING
```

```text
Day2 Day3 Day4
```

This is the key idea behind moving averages, running totals, cumulative sums, `FIRST_VALUE()`, `LAST_VALUE()`, and `NTH_VALUE()` in window functions.
