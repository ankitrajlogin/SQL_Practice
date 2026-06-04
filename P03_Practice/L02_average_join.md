# Complete Notes: Self Join + AVG + GROUP BY (LeetCode 1661)

This problem is one of the most important SQL interview patterns because it combines:

1. Self Join
2. Aggregation (`AVG`)
3. `GROUP BY`
4. Event Pairing (Start ↔ End)

---

# Problem Understanding

Table:

| machine_id | process_id | activity_type | timestamp |
| ---------- | ---------- | ------------- | --------- |
| 0          | 0          | start         | 0.712     |
| 0          | 0          | end           | 1.520     |

Meaning:

```text
Machine 0
Process 0

Started at 0.712
Ended at 1.520
```

Process Time:

```text
1.520 - 0.712 = 0.808
```

Need:

```text
Average Process Time per Machine
```

---

# Why Self Join?

Table contains:

```text
Start Record
End Record
```

in separate rows.

Need:

```text
Match Start Row with End Row
```

Same table contains both records.

Therefore:

```sql
Activity a1
JOIN Activity a2
```

This is called:

# Self Join

Joining a table with itself.

---

# Visualizing the Join

Original Table:

| machine_id | process_id | activity_type | timestamp |
| ---------- | ---------- | ------------- | --------- |
| 0          | 0          | start         | 0.712     |
| 0          | 0          | end           | 1.520     |

Think of it as:

### a1

| machine_id | process_id | activity_type | timestamp |
| ---------- | ---------- | ------------- | --------- |
| 0          | 0          | start         | 0.712     |

### a2

| machine_id | process_id | activity_type | timestamp |
| ---------- | ---------- | ------------- | --------- |
| 0          | 0          | end           | 1.520     |

Join condition:

```sql
a1.machine_id = a2.machine_id
```

and

```sql
a1.process_id = a2.process_id
```

and

```sql
a1.activity_type='start'
```

and

```sql
a2.activity_type='end'
```

Result:

| machine_id | process_id | start | end   |
| ---------- | ---------- | ----- | ----- |
| 0          | 0          | 0.712 | 1.520 |

---

# Self Join Template

Very important interview pattern:

```sql
SELECT *
FROM table t1
JOIN table t2
ON t1.common_key = t2.common_key
```

Used for:

### Employee Manager

```sql
Employee e
JOIN Employee m
```

---

### Start End Events

```sql
Activity a1
JOIN Activity a2
```

---

### Consecutive Dates

```sql
Weather w1
JOIN Weather w2
```

---

### Parent Child

```sql
Category c1
JOIN Category c2
```

---

# Join Conditions

Correct:

```sql
ON a1.machine_id = a2.machine_id
AND a1.process_id = a2.process_id
```

Wrong:

```sql
ON a1.machine_id = a2.machine_id,
a1.process_id = a2.process_id
```

Remember:

```text
ON uses AND
```

not commas.

---

# Calculate Process Time

After join:

| start | end   |
| ----- | ----- |
| 0.712 | 1.520 |

Process Time:

```sql
a2.timestamp - a1.timestamp
```

Result:

```sql
SELECT
a2.timestamp - a1.timestamp
```

Output:

```text
0.808
```

---

# AVG Function

AVG means:

```text
Sum / Count
```

Example:

Times:

```text
0.808
0.980
```

Average:

```text
(0.808 + 0.980) / 2
```

```text
1.788 / 2
```

```text
0.894
```

SQL:

```sql
AVG(process_time)
```

---

# GROUP BY

Question says:

```text
Average time per machine
```

Keyword:

```text
per machine
```

Whenever you see:

```text
per customer
per employee
per department
per machine
per user
```

Think:

```sql
GROUP BY
```

---

Example:

Before Grouping:

| machine_id | process_time |
| ---------- | ------------ |
| 0          | 0.808        |
| 0          | 0.980        |
| 1          | 1.000        |
| 1          | 0.990        |

Grouping:

```sql
GROUP BY machine_id
```

Machine 0:

```text
0.808
0.980
```

AVG:

```text
0.894
```

Machine 1:

```text
1.000
0.990
```

AVG:

```text
0.995
```

Output:

| machine_id | processing_time |
| ---------- | --------------- |
| 0          | 0.894           |
| 1          | 0.995           |

---

# ROUND Function

Question asks:

```text
Round to 3 decimal places
```

Use:

```sql
ROUND(value, 3)
```

Example:

```sql
ROUND(0.89425,3)
```

Output:

```text
0.894
```

---

# Final Query

```sql
SELECT
    a1.machine_id,
    ROUND(
        AVG(a2.timestamp - a1.timestamp),
        3
    ) AS processing_time
FROM Activity a1
JOIN Activity a2
ON a1.machine_id = a2.machine_id
AND a1.process_id = a2.process_id
AND a1.activity_type = 'start'
AND a2.activity_type = 'end'
GROUP BY a1.machine_id;
```

---

# Query Execution Order

SQL executes:

```sql
FROM Activity a1
```

↓

```sql
JOIN Activity a2
```

↓

```sql
ON conditions
```

↓

Joined rows created

↓

```sql
GROUP BY machine_id
```

↓

Groups formed

↓

```sql
AVG(...)
```

↓

```sql
ROUND(...)
```

↓

```sql
SELECT
```

Final output returned

---

# SDE-2 Interview Pattern Recognition

If question says:

```text
Started
Ended
Login
Logout
Opened
Closed
Created
Completed
```

Think:

```text
Self Join
```

---

If question says:

```text
Average
Maximum
Minimum
Count
Total
```

Think:

```text
Aggregate Function
```

---

If question says:

```text
per machine
per customer
per department
per employee
```

Think:

```text
GROUP BY
```

---

# Interview Cheat Sheet

### Self Join

```sql
FROM table t1
JOIN table t2
ON ...
```

### Average

```sql
AVG(column)
```

### Grouping

```sql
GROUP BY column
```

### Rounding

```sql
ROUND(value, 3)
```

### Event Duration

```sql
end_time - start_time
```

### Complete Pattern

```sql
Self Join
→ Calculate Metric
→ Group By
→ Aggregate
→ Round
```

This pattern appears frequently in LeetCode SQL, analytics systems, user activity tracking, process monitoring, log analysis, and SDE-2 SQL interviews.
