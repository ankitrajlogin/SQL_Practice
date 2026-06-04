# Complete Notes: CROSS JOIN + LEFT JOIN + GROUP BY + COUNT

## LeetCode 1280 - Students and Examinations

This is one of the most important SQL interview questions because it combines:

```text
CROSS JOIN
LEFT JOIN
COUNT()
GROUP BY
NULL Handling
```

Understanding this question properly will help with many analytics and reporting queries.

---

# Problem Statement

We have 3 tables:

### Students

| student_id | student_name |
| ---------- | ------------ |
| 1          | Alice        |
| 2          | Bob          |
| 13         | John         |

---

### Subjects

| subject_name |
| ------------ |
| Math         |
| Physics      |
| Programming  |

---

### Examinations

| student_id | subject_name |
| ---------- | ------------ |
| 1          | Math         |
| 1          | Math         |
| 1          | Physics      |
| 2          | Programming  |

---

Need output:

| student_id | student_name | subject_name | attended_exams |
| ---------- | ------------ | ------------ | -------------- |
| 1          | Alice        | Math         | 2              |
| 1          | Alice        | Physics      | 1              |
| 1          | Alice        | Programming  | 0              |
| 2          | Bob          | Math         | 0              |
| 2          | Bob          | Physics      | 0              |
| 2          | Bob          | Programming  | 1              |

---

# Key Observation

Question says:

> Show every student for every subject.

Not:

```text
Students who attended exams
```

but

```text
All Students × All Subjects
```

This is the biggest hint.

Think:

```text
CROSS JOIN
```

---

# Step 1: CROSS JOIN

## What is CROSS JOIN?

Produces every possible combination.

Syntax:

```sql
SELECT *
FROM A
CROSS JOIN B;
```

---

## Example

Students:

| student_id |
| ---------- |
| 1          |
| 2          |

Subjects:

| subject |
| ------- |
| Math    |
| Physics |

Query:

```sql
SELECT *
FROM Students
CROSS JOIN Subjects;
```

Output:

| student_id | subject |
| ---------- | ------- |
| 1          | Math    |
| 1          | Physics |
| 2          | Math    |
| 2          | Physics |

---

Formula:

```text
Rows = TableA × TableB
```

If:

```text
Students = 100
Subjects = 5
```

Then:

```text
100 × 5 = 500 rows
```

---

# Why CROSS JOIN Here?

Question requires:

```text
Every Student
for Every Subject
```

Even if:

```text
No exam exists
```

Example:

| student | subject     |
| ------- | ----------- |
| Alice   | Math        |
| Alice   | Physics     |
| Alice   | Programming |
| Bob     | Math        |
| Bob     | Physics     |
| Bob     | Programming |

This can only be generated using:

```sql
CROSS JOIN
```

---

# Step 2: LEFT JOIN

Now we have:

| student | subject     |
| ------- | ----------- |
| Alice   | Math        |
| Alice   | Physics     |
| Alice   | Programming |

Need to find:

```text
How many exams exist?
```

Join with Examinations.

---

## Why LEFT JOIN?

Question wants:

```text
Include subjects with 0 exams.
```

Example:

Alice never attended Programming.

Still output should contain:

| Alice | Programming | 0 |

---

### INNER JOIN

Would remove rows with no exams.

Bad.

---

### LEFT JOIN

Keeps all rows from left table.

Good.

---

Syntax:

```sql
LEFT JOIN Examinations e
ON ...
```

---

# Step 3: Correct Join Condition

Many candidates make this mistake:

```sql
ON X.student_id = e.student_id
```

Wrong.

---

Example:

### X

| student | subject |
| ------- | ------- |
| Alice   | Math    |
| Alice   | Physics |

### Examinations

| student | subject |
| ------- | ------- |
| Alice   | Math    |

If join only by student:

```text
Alice Math     ↔ Alice Math
Alice Physics  ↔ Alice Math
```

Wrong match.

---

Correct:

```sql
ON X.student_id = e.student_id
AND X.subject_name = e.subject_name
```

Need both keys.

---

# Step 4: COUNT()

After join:

| student | subject     | exam_subject |
| ------- | ----------- | ------------ |
| Alice   | Math        | Math         |
| Alice   | Math        | Math         |
| Alice   | Physics     | Physics      |
| Alice   | Programming | NULL         |

Need:

```sql
COUNT(e.subject_name)
```

Result:

| student | subject     | count |
| ------- | ----------- | ----- |
| Alice   | Math        | 2     |
| Alice   | Physics     | 1     |
| Alice   | Programming | 0     |

---

# Why COUNT(column)?

Remember:

```sql
COUNT(*)
```

Counts rows.

---

```sql
COUNT(column)
```

Counts NON-NULL values.

---

Example:

| value |
| ----- |
| Math  |
| Math  |
| NULL  |

```sql
COUNT(value)
```

returns:

```text
2
```

not

```text
3
```

This is why:

```sql
COUNT(e.subject_name)
```

works perfectly.

---

# Step 5: GROUP BY

Need:

```text
One row per
student + subject
```

Therefore:

```sql
GROUP BY
student_id,
student_name,
subject_name
```

---

Example

Before grouping:

| student | subject |
| ------- | ------- |
| Alice   | Math    |
| Alice   | Math    |
| Alice   | Physics |

After grouping:

Group 1:

```text
Alice Math
```

Count:

```text
2
```

Group 2:

```text
Alice Physics
```

Count:

```text
1
```

---

# Final Query

```sql
SELECT
    X.student_id,
    X.student_name,
    X.subject_name,
    COUNT(e.subject_name) AS attended_exams
FROM
(
    SELECT
        s.student_id,
        s.student_name,
        sub.subject_name
    FROM Students s
    CROSS JOIN Subjects sub
) X
LEFT JOIN Examinations e
ON X.student_id = e.student_id
AND X.subject_name = e.subject_name
GROUP BY
    X.student_id,
    X.student_name,
    X.subject_name
ORDER BY
    X.student_id,
    X.subject_name;
```

---

# SQL Execution Flow

SQL executes in this order:

### Step 1

```sql
FROM Students
```

---

### Step 2

```sql
CROSS JOIN Subjects
```

Creates:

```text
Students × Subjects
```

---

### Step 3

```sql
LEFT JOIN Examinations
```

Adds exam data.

---

### Step 4

```sql
GROUP BY
```

Creates groups.

---

### Step 5

```sql
COUNT()
```

Counts exams.

---

### Step 6

```sql
SELECT
```

Returns final rows.

---

# Interview Pattern Recognition

## Pattern 1

Question says:

```text
Every user for every product
```

Think:

```sql
CROSS JOIN
```

---

## Pattern 2

Question says:

```text
Include rows even when no match exists
```

Think:

```sql
LEFT JOIN
```

---

## Pattern 3

Question says:

```text
Count per user
Count per subject
Count per department
```

Think:

```sql
GROUP BY
```

---

## Pattern 4

Question says:

```text
How many?
Number of?
Count of?
```

Think:

```sql
COUNT()
```

---

# SDE-2 Interview Cheat Sheet

### Generate all combinations

```sql
CROSS JOIN
```

### Preserve missing rows

```sql
LEFT JOIN
```

### Count occurrences

```sql
COUNT(column)
```

### Aggregate by group

```sql
GROUP BY
```

### Complete Pattern

```sql
CROSS JOIN
→ LEFT JOIN
→ GROUP BY
→ COUNT
```

This pattern is extremely common in reporting systems, analytics dashboards, attendance tracking, inventory reports, user-product matrices, recommendation systems, and SQL interview questions.
