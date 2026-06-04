# Recursive Queries in SQL (CTE)

Recursive queries are used when data has a **hierarchical**, **tree-like**, or **parent-child relationship**.

Examples:

* Employee → Manager hierarchy
* Category → Subcategory hierarchy
* Folder → Subfolder structure
* Organization charts
* Family trees
* Bill of Materials (Product Components)
* Generating numbers, dates, sequences

---

# What is a Recursive CTE?

A Recursive CTE (Common Table Expression) is a query that refers to itself.

Syntax:

```sql
WITH RECURSIVE cte_name AS
(
    -- Anchor Query

    UNION ALL

    -- Recursive Query
)
SELECT *
FROM cte_name;
```

The recursive part keeps executing until no new rows are produced.

---

# Structure of Recursive CTE

Every recursive CTE contains two parts:

## 1. Anchor Query

Starting point.

```sql
SELECT ...
```

Example:

```sql
SELECT 1 AS num
```

Output:

| num |
| --- |
| 1   |

---

## 2. Recursive Query

References the CTE itself.

```sql
SELECT ...
FROM cte_name
```

Example:

```sql
SELECT num + 1
FROM numbers
```

Keeps generating new rows.

---

# Execution Flow

Example:

```sql
WITH RECURSIVE numbers AS
(
    SELECT 1 AS num

    UNION ALL

    SELECT num + 1
    FROM numbers
    WHERE num < 5
)
SELECT *
FROM numbers;
```

---

### Step 1

Anchor Query:

```sql
SELECT 1
```

Result:

| num |
| --- |
| 1   |

---

### Step 2

Recursive Query executes:

```sql
1 + 1 = 2
```

Result:

| num |
| --- |
| 1   |
| 2   |

---

### Step 3

Again:

```sql
2 + 1 = 3
```

Result:

| num |
| --- |
| 1   |
| 2   |
| 3   |

---

### Step 4

```sql
3 + 1 = 4
```

Result:

| num |
| --- |
| 1   |
| 2   |
| 3   |
| 4   |

---

### Step 5

```sql
4 + 1 = 5
```

Result:

| num |
| --- |
| 1   |
| 2   |
| 3   |
| 4   |
| 5   |

---

### Step 6

Condition fails:

```sql
num < 5
```

No new row generated.

Recursion stops.

Final Output:

| num |
| --- |
| 1   |
| 2   |
| 3   |
| 4   |
| 5   |

---

# Why UNION ALL?

Recursive CTEs almost always use:

```sql
UNION ALL
```

instead of

```sql
UNION
```

because:

### UNION

Removes duplicates.

```sql
UNION
```

Extra sorting and comparison.

Slower.

---

### UNION ALL

Keeps duplicates.

```sql
UNION ALL
```

Faster.

Preferred for recursion.

---

# Example 1: Generate Numbers

Generate 1 to 10.

```sql
WITH RECURSIVE numbers AS
(
    SELECT 1 AS num

    UNION ALL

    SELECT num + 1
    FROM numbers
    WHERE num < 10
)
SELECT *
FROM numbers;
```

Output:

| num |
| --- |
| 1   |
| 2   |
| 3   |
| 4   |
| 5   |
| 6   |
| 7   |
| 8   |
| 9   |
| 10  |

---

# Example 2: Multiplication Table

Generate table of 5.

```sql
WITH RECURSIVE table5 AS
(
    SELECT 1 AS n

    UNION ALL

    SELECT n + 1
    FROM table5
    WHERE n < 10
)
SELECT
    n,
    n * 5 AS result
FROM table5;
```

Output:

| n  | result |
| -- | ------ |
| 1  | 5      |
| 2  | 10     |
| 3  | 15     |
| 4  | 20     |
| 5  | 25     |
| 6  | 30     |
| 7  | 35     |
| 8  | 40     |
| 9  | 45     |
| 10 | 50     |

---

# Example 3: Generate Dates

Generate dates between two dates.

```sql
WITH RECURSIVE dates AS
(
    SELECT DATE('2025-01-01') AS dt

    UNION ALL

    SELECT DATE_ADD(dt, INTERVAL 1 DAY)
    FROM dates
    WHERE dt < '2025-01-10'
)
SELECT *
FROM dates;
```

Output:

| dt         |
| ---------- |
| 2025-01-01 |
| 2025-01-02 |
| 2025-01-03 |
| ...        |
| 2025-01-10 |

---

# Most Important Interview Example

# Employee Hierarchy

Table:

```sql
Employee
```

| emp_id | name | manager_id |
| ------ | ---- | ---------- |
| 1      | CEO  | NULL       |
| 2      | John | 1          |
| 3      | Alex | 1          |
| 4      | Bob  | 2          |
| 5      | Tom  | 2          |
| 6      | Mike | 4          |

---

Goal:

Find complete hierarchy.

---

## Recursive Query

```sql
WITH RECURSIVE employee_tree AS
(
    -- CEO

    SELECT
        emp_id,
        name,
        manager_id,
        1 AS level
    FROM Employee
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.emp_id,
        e.name,
        e.manager_id,
        et.level + 1
    FROM Employee e
    JOIN employee_tree et
        ON e.manager_id = et.emp_id
)
SELECT *
FROM employee_tree;
```

---

Execution

### Level 1

CEO

| emp_id | name |
| ------ | ---- |
| 1      | CEO  |

---

### Level 2

Employees reporting to CEO

| emp_id | name |
| ------ | ---- |
| 2      | John |
| 3      | Alex |

---

### Level 3

Employees reporting to John

| emp_id | name |
| ------ | ---- |
| 4      | Bob  |
| 5      | Tom  |

---

### Level 4

Employees reporting to Bob

| emp_id | name |
| ------ | ---- |
| 6      | Mike |

---

Final Output

| emp_id | name | manager_id | level |
| ------ | ---- | ---------- | ----- |
| 1      | CEO  | NULL       | 1     |
| 2      | John | 1          | 2     |
| 3      | Alex | 1          | 2     |
| 4      | Bob  | 2          | 3     |
| 5      | Tom  | 2          | 3     |
| 6      | Mike | 4          | 4     |

---

# Finding Full Path

Suppose you want:

```text
CEO
CEO -> John
CEO -> John -> Bob
CEO -> John -> Bob -> Mike
```

Query:

```sql
WITH RECURSIVE employee_tree AS
(
    SELECT
        emp_id,
        name,
        manager_id,
        name AS path
    FROM Employee
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.emp_id,
        e.name,
        e.manager_id,
        CONCAT(et.path,' -> ',e.name)
    FROM Employee e
    JOIN employee_tree et
        ON e.manager_id = et.emp_id
)
SELECT *
FROM employee_tree;
```

Output:

| emp_id | path                    |
| ------ | ----------------------- |
| 1      | CEO                     |
| 2      | CEO → John              |
| 3      | CEO → Alex              |
| 4      | CEO → John → Bob        |
| 5      | CEO → John → Tom        |
| 6      | CEO → John → Bob → Mike |

---

# Recursive Query for Factorial

Generate factorial.

```sql
WITH RECURSIVE factorial AS
(
    SELECT
        1 AS n,
        1 AS fact

    UNION ALL

    SELECT
        n + 1,
        fact * (n + 1)
    FROM factorial
    WHERE n < 5
)
SELECT *
FROM factorial;
```

Output:

| n | fact |
| - | ---- |
| 1 | 1    |
| 2 | 2    |
| 3 | 6    |
| 4 | 24   |
| 5 | 120  |

---

# Recursive Query for Fibonacci

```sql
WITH RECURSIVE fib AS
(
    SELECT
        1 AS n,
        0 AS a,
        1 AS b

    UNION ALL

    SELECT
        n + 1,
        b,
        a + b
    FROM fib
    WHERE n < 10
)
SELECT
    n,
    a
FROM fib;
```

Output:

| n  | value |
| -- | ----- |
| 1  | 0     |
| 2  | 1     |
| 3  | 1     |
| 4  | 2     |
| 5  | 3     |
| 6  | 5     |
| 7  | 8     |
| 8  | 13    |
| 9  | 21    |
| 10 | 34    |

---

# Common Interview Patterns

## Pattern 1: Number Generation

```sql
1 → 2 → 3 → 4 → ...
```

Used for:

* Sequence generation
* Calendar tables

---

## Pattern 2: Hierarchical Traversal

```sql
CEO
 ├── Manager
      ├── Employee
```

Used for:

* Employee hierarchy
* Category tree

---

## Pattern 3: Path Building

```sql
CEO → Manager → Employee
```

Used for:

* Breadcrumbs
* Folder paths

---

## Pattern 4: Running Calculations

```sql
Factorial
Fibonacci
Compound Growth
```

---

# Important Rules

### Rule 1

Anchor query must come first.

```sql
SELECT ...
```

Then:

```sql
UNION ALL
```

Then recursive query.

---

### Rule 2

Recursive query must reference the CTE.

```sql
FROM cte_name
```

---

### Rule 3

Always provide stopping condition.

Good:

```sql
WHERE num < 100
```

Bad:

```sql
SELECT num + 1
FROM numbers
```

Infinite recursion.

---

### Rule 4

Use `UNION ALL` unless duplicates must be removed.

---

# How to Identify Recursive CTE Problems in Interviews

Look for keywords:

* Hierarchy
* Tree
* Parent Child
* Manager Employee
* Category Subcategory
* Folder Structure
* Generate Numbers
* Generate Dates
* Running Sequence
* Path Traversal
* Bill Of Materials

If you see these words, think:

```sql
WITH RECURSIVE
```

---

# Recursive CTE Template

```sql
WITH RECURSIVE cte_name AS
(
    -- Base Case

    SELECT ...

    UNION ALL

    -- Recursive Case

    SELECT ...
    FROM table t
    JOIN cte_name c
        ON ...

    WHERE stop_condition
)
SELECT *
FROM cte_name;
```

### Remember

A recursive CTE works exactly like recursion in programming:

```python
def recurse(n):
    if n == 5:
        return

    recurse(n + 1)
```

SQL Recursive CTE follows the same idea:

1. Base Case (Anchor Query)
2. Recursive Case
3. Stopping Condition
4. Repeat until no rows are generated.
