# Complete Notes on IFNULL(), COALESCE(), NULL Handling and Aggregate Functions in SQL

Understanding `NULL` handling is extremely important for SQL interviews because many wrong answers happen due to improper handling of `NULL`.

---

# What is NULL?

NULL means:

```text
Unknown
Missing
Not Available
No Value
```

It is NOT:

```text
0
''
False
```

Example:

| id | salary |
| -- | ------ |
| 1  | 50000  |
| 2  | NULL   |

For Employee 2:

```text
Salary is unknown
```

not

```text
Salary is 0
```

---

# Why NULL is Special

Consider:

```sql
SELECT NULL + 100;
```

Output:

```text
NULL
```

---

```sql
SELECT NULL * 5;
```

Output:

```text
NULL
```

---

```sql
SELECT NULL = NULL;
```

Output:

```text
NULL
```

Not:

```text
TRUE
```

---

# Checking NULL

Wrong:

```sql
WHERE salary = NULL
```

Never works.

---

Correct:

```sql
WHERE salary IS NULL
```

---

Not Null:

```sql
WHERE salary IS NOT NULL
```

---

# IFNULL()

## Syntax

```sql
IFNULL(expression, replacement)
```

Meaning:

```text
If expression is not NULL
    return expression

Else
    return replacement
```

---

# Example 1

```sql
SELECT IFNULL(100, 0);
```

Output:

```text
100
```

Because:

```text
100 is not NULL
```

---

# Example 2

```sql
SELECT IFNULL(NULL, 0);
```

Output:

```text
0
```

---

# Think Like Java

SQL:

```sql
IFNULL(value, 0)
```

Equivalent:

```java
if(value == null)
    return 0;
else
    return value;
```

---

# Common Usage

### Missing Bonus

```sql
SELECT
    employee_name,
    IFNULL(bonus,0)
FROM Employee;
```

---

Before:

| employee | bonus |
| -------- | ----- |
| John     | NULL  |

After:

| employee | bonus |
| -------- | ----- |
| John     | 0     |

---

# Aggregate Functions and NULL

Interviewers love asking this.

---

# COUNT()

### COUNT(*)

Counts rows.

```sql
SELECT COUNT(*)
FROM Employee;
```

---

Example:

| salary |
| ------ |
| 100    |
| NULL   |
| 200    |

Result:

```text
3
```

---

### COUNT(column)

Counts NON-NULL values.

```sql
SELECT COUNT(salary)
FROM Employee;
```

Result:

```text
2
```

because NULL ignored.

---

# SUM()

Example:

| salary |
| ------ |
| 100    |
| NULL   |
| 200    |

```sql
SELECT SUM(salary)
```

Result:

```text
300
```

NULL ignored.

---

# AVG()

Example:

| score |
| ----- |
| 10    |
| 20    |
| NULL  |

```sql
AVG(score)
```

Result:

```text
15
```

because:

```text
(10 + 20) / 2
```

not

```text
(10 + 20 + 0) / 3
```

---

# When Aggregate Returns NULL

Example:

Empty table:

```sql
SELECT AVG(score)
FROM Scores;
```

Result:

```text
NULL
```

because no values exist.

---

Use:

```sql
IFNULL(AVG(score),0)
```

Result:

```text
0
```

---

# COALESCE()

More powerful version of IFNULL.

---

## Syntax

```sql
COALESCE(v1,v2,v3,v4...)
```

Returns:

```text
First non-null value
```

---

Example

```sql
SELECT COALESCE(NULL,NULL,100,200);
```

Output:

```text
100
```

---

Example

```sql
SELECT COALESCE(NULL,NULL,NULL);
```

Output:

```text
NULL
```

---

# IFNULL vs COALESCE

### IFNULL

Only two values.

```sql
IFNULL(value,0)
```

---

### COALESCE

Multiple values.

```sql
COALESCE(v1,v2,v3,v4)
```

---

Example

```sql
COALESCE(phone,mobile,email)
```

Return first available contact.

---

# LeetCode 1934 Trick

Question:

```text
confirmation_rate =
confirmed_count / total_count
```

---

Data:

| action    |
| --------- |
| confirmed |
| timeout   |
| confirmed |

Convert:

| action |
| ------ |
| 1      |
| 0      |
| 1      |

because:

```sql
action='confirmed'
```

returns:

```text
TRUE  = 1
FALSE = 0
```

---

Now:

```sql
AVG(action='confirmed')
```

becomes:

```text
(1+0+1)/3
```

Result:

```text
0.67
```

Amazing shortcut.

---

# Why AVG(Boolean) Works

Suppose:

| action    |
| --------- |
| confirmed |
| confirmed |
| timeout   |

Converted:

| value |
| ----- |
| 1     |
| 1     |
| 0     |

Average:

```text
(1+1+0)/3
```

```text
2/3
```

Exactly:

```text
confirmed_count / total_count
```

---

# Complete Query

```sql
SELECT
    s.user_id,
    ROUND(
        COALESCE(
            AVG(c.action='confirmed'),
            0
        ),
        2
    ) AS confirmation_rate
FROM Signups s
LEFT JOIN Confirmations c
ON s.user_id = c.user_id
GROUP BY s.user_id;
```

---

# ROUND()

Syntax:

```sql
ROUND(number, decimal_places)
```

Example:

```sql
ROUND(0.666666,2)
```

Output:

```text
0.67
```

---

# SQL Interview Rules

## Rule 1

Need default value?

```sql
IFNULL()
COALESCE()
```

---

## Rule 2

Need first available value?

```sql
COALESCE()
```

---

## Rule 3

Need count including NULL?

```sql
COUNT(*)
```

---

## Rule 4

Need count excluding NULL?

```sql
COUNT(column)
```

---

## Rule 5

Need percentage/rate?

Often use:

```sql
AVG(condition)
```

Examples:

```sql
AVG(status='SUCCESS')
AVG(action='confirmed')
AVG(score>=60)
AVG(is_active=1)
```

---

# SDE-2 Cheat Sheet

```sql
IFNULL(expr,0)
```

Replace NULL with 0.

---

```sql
COALESCE(v1,v2,v3)
```

First non-null value.

---

```sql
COUNT(*)
```

Count rows.

---

```sql
COUNT(column)
```

Count non-null values.

---

```sql
AVG(condition)
```

Percentage / Rate.

---

```sql
ROUND(value,2)
```

Round decimals.

---

```sql
IS NULL
IS NOT NULL
```

Check null values.

These concepts appear repeatedly in LeetCode SQL 50, reporting systems, analytics dashboards, retention metrics, conversion funnels, business intelligence queries, and SDE-2 database interviews.
