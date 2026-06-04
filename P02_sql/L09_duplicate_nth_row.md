# Nth Value Problems in SQL with Duplicate Values

This is one of the most confusing topics in SQL interviews.

When an interviewer asks:

> Find the 2nd highest salary.
>
> Find the 3rd highest salary.
>
> Find the top 3 salaries.

The first question you should ask yourself is:

```text
Do duplicates count or not?
```

Because the answer changes completely.

---

# Example Table

```sql
Employee
+----+--------+
| id | salary |
+----+--------+
| 1  | 100    |
| 2  | 200    |
| 3  | 200    |
| 4  | 300    |
| 5  | 400    |
+----+--------+
```

Sorted descending:

```text
400
300
200
200
100
```

---

# Case 1: Nth Row (Duplicates Count)

Question:

```text
Find the 3rd row salary.
```

Duplicates are counted.

Rows:

| Position | Salary |
| -------- | ------ |
| 1        | 400    |
| 2        | 300    |
| 3        | 200    |
| 4        | 200    |
| 5        | 100    |

Answer:

```text
200
```

---

## Solution using ROW_NUMBER()

```sql
WITH cte AS
(
    SELECT *,
           ROW_NUMBER() OVER(ORDER BY salary DESC) rn
    FROM Employee
)
SELECT salary
FROM cte
WHERE rn = 3;
```

Result:

```text
200
```

---

# Important

If salaries are:

```text
400
300
300
200
100
```

Then:

| Row Number | Salary |
| ---------- | ------ |
| 1          | 400    |
| 2          | 300    |
| 3          | 300    |
| 4          | 200    |
| 5          | 100    |

3rd row salary:

```text
300
```

because duplicates are counted.

---

# Case 2: Nth Distinct Salary

Question:

```text
Find the 3rd highest salary.
```

Most interviewers mean:

```text
Find the 3rd DISTINCT highest salary.
```

Distinct salaries:

```text
400
300
200
100
```

Positions:

| Rank | Salary |
| ---- | ------ |
| 1    | 400    |
| 2    | 300    |
| 3    | 200    |
| 4    | 100    |

Answer:

```text
200
```

---

## Solution using DENSE_RANK()

```sql
WITH cte AS
(
    SELECT *,
           DENSE_RANK() OVER(ORDER BY salary DESC) dr
    FROM Employee
)
SELECT salary
FROM cte
WHERE dr = 3;
```

Result:

```text
200
```

---

# Why Not ROW_NUMBER()?

Consider:

```text
400
300
300
200
100
```

ROW_NUMBER gives:

| Salary | Row Number |
| ------ | ---------- |
| 400    | 1          |
| 300    | 2          |
| 300    | 3          |
| 200    | 4          |
| 100    | 5          |

If you ask:

```sql
WHERE rn = 3
```

Result:

```text
300
```

Wrong for "3rd highest salary".

Because duplicate salaries were counted.

---

# Why DENSE_RANK Works

```sql
SELECT salary,
       DENSE_RANK() OVER(ORDER BY salary DESC)
FROM Employee;
```

Result:

| Salary | Dense Rank |
| ------ | ---------- |
| 400    | 1          |
| 300    | 2          |
| 300    | 2          |
| 200    | 3          |
| 100    | 4          |

Now:

```sql
WHERE dense_rank = 3
```

returns:

```text
200
```

Correct.

---

# What About RANK()?

```sql
SELECT salary,
       RANK() OVER(ORDER BY salary DESC)
FROM Employee;
```

Result:

| Salary | Rank |
| ------ | ---- |
| 400    | 1    |
| 300    | 2    |
| 300    | 2    |
| 200    | 4    |
| 100    | 5    |

Notice:

```text
1
2
2
4
5
```

Rank 3 doesn't exist.

---

If you do:

```sql
WHERE rank = 3
```

Result:

```text
No rows
```

---

# LeetCode 176: Second Highest Salary

Table:

```text
100
200
300
300
```

Distinct salaries:

```text
300
200
100
```

Second highest:

```text
200
```

Correct solution:

```sql
SELECT
(
    SELECT DISTINCT salary
    FROM Employee
    ORDER BY salary DESC
    LIMIT 1 OFFSET 1
) AS SecondHighestSalary;
```

or

```sql
WITH cte AS
(
    SELECT salary,
           DENSE_RANK() OVER(ORDER BY salary DESC) dr
    FROM Employee
)
SELECT salary
FROM cte
WHERE dr = 2;
```

---

# Top N Rows vs Top N Salaries

## Top 3 Rows

```sql
SELECT *
FROM Employee
ORDER BY salary DESC
LIMIT 3;
```

Output:

```text
400
300
300
```

Duplicates included.

---

## Top 3 Distinct Salaries

```sql
SELECT DISTINCT salary
FROM Employee
ORDER BY salary DESC
LIMIT 3;
```

Output:

```text
400
300
200
```

Duplicates removed.

---

# Interview Cheat Sheet

Suppose salaries:

```text
500
400
400
300
200
```

### ROW_NUMBER()

| Salary | Row Number |
| ------ | ---------- |
| 500    | 1          |
| 400    | 2          |
| 400    | 3          |
| 300    | 4          |
| 200    | 5          |

Use when:

```text
Need nth ROW
Need pagination
Need unique numbering
```

---

### RANK()

| Salary | Rank |
| ------ | ---- |
| 500    | 1    |
| 400    | 2    |
| 400    | 2    |
| 300    | 4    |
| 200    | 5    |

Use when:

```text
Competition ranking
```

---

### DENSE_RANK()

| Salary | Dense Rank |
| ------ | ---------- |
| 500    | 1          |
| 400    | 2          |
| 400    | 2          |
| 300    | 3          |
| 200    | 4          |

Use when:

```text
Nth Highest Salary
Top N Distinct Values
LeetCode 176
LeetCode 177
LeetCode 185
```

---

# Golden Rule for Interviews

```text
Question says:

"Nth Row"
    → ROW_NUMBER()

"Nth Highest Salary"
    → DENSE_RANK()

"Competition Ranking"
    → RANK()

"Top N Records"
    → LIMIT

"Top N Distinct Values"
    → DISTINCT + LIMIT
       OR
       DENSE_RANK()
```

### Quick Memory Trick

```text
ROW_NUMBER()
    Counts rows.

RANK()
    Counts positions.

DENSE_RANK()
    Counts distinct values.
```

For salary-related interview questions, **DENSE_RANK() is usually the safest choice unless the problem explicitly says rows rather than distinct salaries.**
