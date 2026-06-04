# Problem

**Find employees in each department whose salary is greater than the average salary of their department.**

Assume:

```sql
Employee
+----+--------+--------+------------+
| id | name   | salary | department |
+----+--------+--------+------------+
```

---

# Solution 1: Correlated Subquery (Your Solution)

```sql
SELECT *
FROM employee e1
WHERE salary >
(
    SELECT AVG(salary)
    FROM employee e2
    WHERE e2.department = e1.department
);
```

## How it works

For every employee:

```sql
e1 = Ankit (IT)
```

Inner query:

```sql
SELECT AVG(salary)
FROM employee
WHERE department = 'IT';
```

Suppose avg salary is:

```text
60000
```

Then:

```text
Ankit Salary = 70000

70000 > 60000
```

Return row.

---

## Execution

```text
Outer Row 1
    Run Inner Query

Outer Row 2
    Run Inner Query

Outer Row 3
    Run Inner Query
```

---

## Complexity

```text
O(N²)
```

because the inner query executes for every row.

---

## Interview Note

Good for demonstrating Correlated Subquery.

Not the most efficient.

---

# Solution 2: Window Function (Best Modern SQL Solution)

Your query has a mistake.

You wrote:

```sql
SELECT name,
       salary,
       AVG(salary) OVER(PARTITION BY department) AS dept_avg_salary
FROM employee
HAVING dept_avg_salary > salary;
```

Issues:

### Issue 1

Condition reversed.

Need:

```text
salary > dept_avg_salary
```

not

```text
dept_avg_salary > salary
```

---

### Issue 2

Cannot use window function alias directly in WHERE.

Need a subquery/CTE.

Correct solution:

```sql
SELECT *
FROM
(
    SELECT *,
           AVG(salary) OVER(PARTITION BY department) AS dept_avg_salary
    FROM employee
) t
WHERE salary > dept_avg_salary;
```

---

## Example

Intermediate result:

| name | salary | dept | avg_salary |
| ---- | ------ | ---- | ---------- |
| A    | 50000  | IT   | 60000      |
| B    | 70000  | IT   | 60000      |
| C    | 60000  | HR   | 55000      |

Then:

```sql
WHERE salary > avg_salary
```

Final:

| name | salary |
| ---- | ------ |
| B    | 70000  |
| C    | 60000  |

---

## Complexity

```text
O(N)
```

after sorting/partitioning.

Usually fastest and cleanest.

---

## Interview Note

This is often the preferred answer in modern SQL interviews.

---

# Solution 3: Derived Table + Join

Compute department averages first.

```sql
SELECT e.*
FROM employee e
JOIN
(
    SELECT department,
           AVG(salary) AS avg_salary
    FROM employee
    GROUP BY department
) d
ON e.department = d.department
WHERE e.salary > d.avg_salary;
```

---

## Step 1

Build temporary table:

```sql
SELECT department,
       AVG(salary)
FROM employee
GROUP BY department;
```

Result:

| department | avg_salary |
| ---------- | ---------- |
| IT         | 60000      |
| HR         | 55000      |

---

## Step 2

Join back:

```sql
Employee
JOIN AvgSalaryTable
```

---

## Step 3

Filter:

```sql
salary > avg_salary
```

---

## Interview Note

Extremely common.

Works in every SQL database.

---

# Solution 4: CTE + Join

Same idea as above.

Cleaner syntax.

```sql
WITH dept_avg AS
(
    SELECT department,
           AVG(salary) AS avg_salary
    FROM employee
    GROUP BY department
)
SELECT e.*
FROM employee e
JOIN dept_avg d
ON e.department = d.department
WHERE e.salary > d.avg_salary;
```

---

## Why use CTE?

Better readability.

Large queries become easier to maintain.

---

# Solution 5: CTE + Window Function

```sql
WITH employee_avg AS
(
    SELECT *,
           AVG(salary) OVER(PARTITION BY department) AS dept_avg
    FROM employee
)
SELECT *
FROM employee_avg
WHERE salary > dept_avg;
```

---

## Interview Note

Most readable modern SQL solution.

---

# Solution 6: Self Join (Rarely Used)

```sql
SELECT e.*
FROM employee e
JOIN
(
    SELECT department,
           AVG(salary) avg_salary
    FROM employee
    GROUP BY department
) avg_table
ON e.department = avg_table.department
AND e.salary > avg_table.avg_salary;
```

Same logic as Solution 3.

---

# Solution 7: Using QUALIFY (Snowflake, BigQuery)

Not MySQL.

```sql
SELECT *,
       AVG(salary) OVER(PARTITION BY department) AS dept_avg
FROM employee
QUALIFY salary >
        AVG(salary) OVER(PARTITION BY department);
```

---

# Comparison

| Method               | Interview Value | Performance | Recommended |
| -------------------- | --------------- | ----------- | ----------- |
| Correlated Subquery  | High            | Slow        | ❌           |
| Derived Table + Join | Very High       | Fast        | ✅           |
| CTE + Join           | Very High       | Fast        | ✅           |
| Window Function      | Very High       | Fast        | ✅✅          |
| CTE + Window         | Very High       | Fast        | ✅✅          |
| QUALIFY              | DB Specific     | Fast        | ⚠️          |

---

# What Interviewer Usually Wants

If asked:

> Find employees earning more than department average.

Think:

```text
Need department average for every employee
```

Possible approaches:

```text
1. Correlated Subquery
2. Join with aggregated table
3. Window Function
```

If Window Functions are allowed:

```sql
WITH cte AS
(
    SELECT *,
           AVG(salary) OVER(PARTITION BY department) dept_avg
    FROM employee
)
SELECT *
FROM cte
WHERE salary > dept_avg;
```

This is usually the cleanest and most scalable solution.
