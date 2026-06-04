This is one of the most common uses of a **Recursive CTE**.

Suppose your table is:

```sql
Employee
```

| employeeId | employeeName | managerId |
| ---------- | ------------ | --------- |
| 1          | CEO          | NULL      |
| 2          | John         | 1         |
| 3          | Alex         | 1         |
| 4          | Bob          | 2         |
| 5          | Tom          | 2         |
| 6          | Mike         | 4         |

Hierarchy:

```text
CEO
├── John
│   ├── Bob
│   │   └── Mike
│   └── Tom
└── Alex
```

---

# Solution 1: Show Hierarchy Levels

```sql
WITH RECURSIVE employee_hierarchy AS
(
    -- Root employee(s)
    SELECT
        employeeId,
        employeeName,
        managerId,
        1 AS level
    FROM Employee
    WHERE managerId IS NULL

    UNION ALL

    SELECT
        e.employeeId,
        e.employeeName,
        e.managerId,
        eh.level + 1
    FROM Employee e
    JOIN employee_hierarchy eh
        ON e.managerId = eh.employeeId
)
SELECT *
FROM employee_hierarchy;
```

### Output

| employeeId | employeeName | managerId | level |
| ---------- | ------------ | --------- | ----- |
| 1          | CEO          | NULL      | 1     |
| 2          | John         | 1         | 2     |
| 3          | Alex         | 1         | 2     |
| 4          | Bob          | 2         | 3     |
| 5          | Tom          | 2         | 3     |
| 6          | Mike         | 4         | 4     |

---

# Solution 2: Display Full Reporting Path

Many interviewers ask:

> Show employee along with complete management chain.

```sql
WITH RECURSIVE employee_hierarchy AS
(
    SELECT
        employeeId,
        employeeName,
        managerId,
        employeeName AS path
    FROM Employee
    WHERE managerId IS NULL

    UNION ALL

    SELECT
        e.employeeId,
        e.employeeName,
        e.managerId,
        CONCAT(eh.path, ' -> ', e.employeeName)
    FROM Employee e
    JOIN employee_hierarchy eh
        ON e.managerId = eh.employeeId
)
SELECT *
FROM employee_hierarchy;
```

### Output

| employeeId | employeeName | path                       |
| ---------- | ------------ | -------------------------- |
| 1          | CEO          | CEO                        |
| 2          | John         | CEO -> John                |
| 3          | Alex         | CEO -> Alex                |
| 4          | Bob          | CEO -> John -> Bob         |
| 5          | Tom          | CEO -> John -> Tom         |
| 6          | Mike         | CEO -> John -> Bob -> Mike |

---

# Solution 3: Indentation Like Tree Structure

```sql
WITH RECURSIVE employee_hierarchy AS
(
    SELECT
        employeeId,
        employeeName,
        managerId,
        0 AS level
    FROM Employee
    WHERE managerId IS NULL

    UNION ALL

    SELECT
        e.employeeId,
        e.employeeName,
        e.managerId,
        eh.level + 1
    FROM Employee e
    JOIN employee_hierarchy eh
        ON e.managerId = eh.employeeId
)
SELECT
    employeeId,
    CONCAT(REPEAT('    ', level), employeeName) AS hierarchy
FROM employee_hierarchy;
```

### Output

```text
CEO
    John
        Bob
            Mike
        Tom
    Alex
```

---

# How This Works

### Step 1 (Anchor Query)

```sql
SELECT *
FROM Employee
WHERE managerId IS NULL
```

Finds the top-level employee(s).

Output:

| employeeId | employeeName |
| ---------- | ------------ |
| 1          | CEO          |

---

### Step 2 (Recursive Query)

```sql
SELECT e.*
FROM Employee e
JOIN employee_hierarchy eh
ON e.managerId = eh.employeeId
```

Find employees whose manager is already found.

First iteration:

```text
CEO found
```

Find direct reports:

```text
John
Alex
```

---

Second iteration:

```text
John found
```

Find direct reports:

```text
Bob
Tom
```

---

Third iteration:

```text
Bob found
```

Find direct reports:

```text
Mike
```

---

Fourth iteration:

No more employees.

Recursion stops.

---

# Most Common Interview Questions

### 1. Find all subordinates of a manager

```sql
WITH RECURSIVE subordinates AS
(
    SELECT employeeId, employeeName
    FROM Employee
    WHERE employeeId = 2

    UNION ALL

    SELECT e.employeeId, e.employeeName
    FROM Employee e
    JOIN subordinates s
        ON e.managerId = s.employeeId
)
SELECT *
FROM subordinates;
```

For John (id=2):

```text
John
Bob
Tom
Mike
```

---

### 2. Find manager chain of an employee

Suppose employee = Mike (6)

```sql
WITH RECURSIVE managers AS
(
    SELECT
        employeeId,
        employeeName,
        managerId
    FROM Employee
    WHERE employeeId = 6

    UNION ALL

    SELECT
        e.employeeId,
        e.employeeName,
        e.managerId
    FROM Employee e
    JOIN managers m
        ON e.employeeId = m.managerId
)
SELECT *
FROM managers;
```

Output:

```text
Mike
Bob
John
CEO
```

---

### Pattern to Remember

```sql
WITH RECURSIVE cte AS
(
    -- Starting node
    SELECT ...
    FROM table
    WHERE ...

    UNION ALL

    -- Find next level
    SELECT t.*
    FROM table t
    JOIN cte c
        ON t.parentId = c.id
)
SELECT *
FROM cte;
```

Whenever you see:

* Employee → Manager
* Category → Parent Category
* Folder → Parent Folder
* Comment → Parent Comment
* Organization Chart

Think **Recursive CTE**.
