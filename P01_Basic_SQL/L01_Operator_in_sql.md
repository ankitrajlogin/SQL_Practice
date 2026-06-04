# MySQL Operators – Complete Notes

Operators are symbols or keywords used to perform operations on values, columns, expressions, or conditions.

---

# 1. Arithmetic Operators

Used for mathematical calculations.

| Operator | Meaning             | Example |
| -------- | ------------------- | ------- |
| +        | Addition            | 10 + 5  |
| -        | Subtraction         | 10 - 5  |
| *        | Multiplication      | 10 * 5  |
| /        | Division            | 10 / 5  |
| %        | Modulus (Remainder) | 10 % 3  |

## Example

```sql
SELECT
    10 + 5 AS addition,
    10 - 5 AS subtraction,
    10 * 5 AS multiplication,
    10 / 5 AS division,
    10 % 3 AS remainder;
```

Output:

| addition | subtraction | multiplication | division | remainder |
| -------- | ----------- | -------------- | -------- | --------- |
| 15       | 5           | 50             | 2        | 1         |

---

# 2. Comparison Operators

Used inside WHERE, HAVING, JOIN conditions.

| Operator | Meaning               |
| -------- | --------------------- |
| =        | Equal                 |
| !=       | Not Equal             |
| <>       | Not Equal             |
| >        | Greater Than          |
| <        | Less Than             |
| >=       | Greater Than or Equal |
| <=       | Less Than or Equal    |

---

## Example

Table Employee

| id | salary |
| -- | ------ |
| 1  | 50000  |
| 2  | 70000  |
| 3  | 90000  |

### Equal

```sql
SELECT *
FROM Employee
WHERE salary = 70000;
```

---

### Greater Than

```sql
SELECT *
FROM Employee
WHERE salary > 60000;
```

---

### Not Equal

```sql
SELECT *
FROM Employee
WHERE salary <> 70000;
```

or

```sql
SELECT *
FROM Employee
WHERE salary != 70000;
```

---

# 3. Logical Operators

Combine multiple conditions.

| Operator | Meaning              |
| -------- | -------------------- |
| AND      | Both conditions true |
| OR       | At least one true    |
| NOT      | Reverse condition    |

---

## AND

```sql
SELECT *
FROM Employee
WHERE salary > 50000
AND department = 'IT';
```

Both conditions must be true.

---

## OR

```sql
SELECT *
FROM Employee
WHERE department = 'IT'
OR department = 'HR';
```

Any one condition true.

---

## NOT

```sql
SELECT *
FROM Employee
WHERE NOT department = 'IT';
```

---

# 4. BETWEEN Operator

Used for ranges.

---

## Syntax

```sql
column BETWEEN value1 AND value2
```

Equivalent to:

```sql
column >= value1
AND
column <= value2
```

---

## Example

```sql
SELECT *
FROM Employee
WHERE salary BETWEEN 50000 AND 80000;
```

Returns:

50000 ≤ salary ≤ 80000

---

## NOT BETWEEN

```sql
SELECT *
FROM Employee
WHERE salary NOT BETWEEN 50000 AND 80000;
```

---

# 5. IN Operator

Used when checking multiple values.

---

Instead of:

```sql
WHERE department = 'IT'
OR department = 'HR'
OR department = 'Sales'
```

Use:

```sql
WHERE department IN ('IT','HR','Sales');
```

---

## NOT IN

```sql
WHERE department NOT IN ('IT','HR');
```

---

# 6. LIKE Operator

Pattern matching.

---

## Wildcards

| Symbol | Meaning                  |
| ------ | ------------------------ |
| %      | Any number of characters |
| _      | Exactly one character    |

---

## Starts With

```sql
WHERE name LIKE 'A%'
```

Matches:

```text
Ankit
Aman
Ajay
```

---

## Ends With

```sql
WHERE name LIKE '%t'
```

Matches:

```text
Ankit
Amit
```

---

## Contains

```sql
WHERE name LIKE '%kit%'
```

Matches:

```text
Ankit
```

---

## Single Character

```sql
WHERE name LIKE '_nkit'
```

Matches:

```text
Ankit
```

---

## NOT LIKE

```sql
WHERE name NOT LIKE 'A%'
```

---

# 7. REGEXP Operator

Advanced pattern matching.

---

## Starts With

```sql
WHERE name REGEXP '^A'
```

---

## Ends With

```sql
WHERE name REGEXP 't$'
```

---

## Contains

```sql
WHERE name REGEXP 'kit'
```

---

## Multiple Options

```sql
WHERE name REGEXP 'Ankit|Rahul'
```

---

## Example (LeetCode 1527)

```sql
SELECT *
FROM Patients
WHERE conditions REGEXP '(^DIAB1)|( DIAB1)';
```

Meaning:

```text
DIAB1 at start
OR
DIAB1 after a space
```

Matches:

```text
DIAB100
ASTHMA DIAB100
```

---

# 8. IS NULL Operator

NULL is NOT equal to anything.

Wrong:

```sql
WHERE salary = NULL
```

Correct:

```sql
WHERE salary IS NULL
```

---

## Example

```sql
SELECT *
FROM Employee
WHERE commission IS NULL;
```

---

## IS NOT NULL

```sql
SELECT *
FROM Employee
WHERE commission IS NOT NULL;
```

---

# 9. EXISTS Operator

Checks if subquery returns rows.

---

## Example

```sql
SELECT *
FROM Customers c
WHERE EXISTS
(
    SELECT 1
    FROM Orders o
    WHERE c.id = o.customer_id
);
```

Returns customers having orders.

---

## NOT EXISTS

```sql
SELECT *
FROM Customers c
WHERE NOT EXISTS
(
    SELECT 1
    FROM Orders o
    WHERE c.id = o.customer_id
);
```

Returns customers with no orders.

---

# 10. ANY Operator

Compare against at least one value.

---

Example

```sql
SELECT *
FROM Employee
WHERE salary > ANY
(
    SELECT salary
    FROM Managers
);
```

Meaning:

```text
salary > at least one manager salary
```

---

# 11. ALL Operator

Compare against every value.

---

Example

```sql
SELECT *
FROM Employee
WHERE salary > ALL
(
    SELECT salary
    FROM Managers
);
```

Meaning:

```text
salary > every manager salary
```

---

# 12. SOME Operator

Same as ANY.

```sql
salary > SOME (...)
```

Equivalent to:

```sql
salary > ANY (...)
```

---

# 13. DISTINCT Operator

Removes duplicates.

---

Example

```sql
SELECT DISTINCT department
FROM Employee;
```

---

Multiple Columns

```sql
SELECT DISTINCT department, salary
FROM Employee;
```

Distinct applies to the combination.

---

# 14. Assignment Operator

Used in variables.

```sql
SET @x = 100;
```

```sql
SELECT @x;
```

---

# 15. Bitwise Operators

Less commonly used.

| Operator | Meaning     |
| -------- | ----------- |
| &        | AND         |
| |        | OR          |
| ^        | XOR         |
| ~        | NOT         |
| <<       | Left Shift  |
| >>       | Right Shift |

---

Example

```sql
SELECT 5 & 3;
```

Binary:

```text
5 = 101
3 = 011
---------
    001
```

Result:

```text
1
```

---

# 16. CASE Operator

SQL's IF-ELSE.

---

## Syntax

```sql
CASE
    WHEN condition1 THEN value1
    WHEN condition2 THEN value2
    ELSE value3
END
```

---

Example

```sql
SELECT
    salary,
    CASE
        WHEN salary > 80000 THEN 'High'
        WHEN salary > 50000 THEN 'Medium'
        ELSE 'Low'
    END AS category
FROM Employee;
```

---

# 17. COALESCE Operator

Returns first non-null value.

```sql
SELECT COALESCE(NULL,NULL,100,200);
```

Result:

```text
100
```

---

LeetCode Example

```sql
SELECT COALESCE(
    (
        SELECT DISTINCT salary
        FROM Employee
        ORDER BY salary DESC
        LIMIT 1 OFFSET 1
    ),
    NULL
) AS SecondHighestSalary;
```

If no second salary exists:

```text
NULL
```

---

# 18. UNION Operators

## UNION

Removes duplicates.

```sql
SELECT city FROM Customers
UNION
SELECT city FROM Suppliers;
```

---

## UNION ALL

Keeps duplicates.

```sql
SELECT city FROM Customers
UNION ALL
SELECT city FROM Suppliers;
```

---

# Most Important Operators for Interviews & LeetCode

You will use these in about 95% of SQL problems:

1. `=`
2. `<>`, `!=`
3. `>`, `<`, `>=`, `<=`
4. `AND`
5. `OR`
6. `NOT`
7. `IN`
8. `NOT IN`
9. `BETWEEN`
10. `LIKE`
11. `REGEXP`
12. `IS NULL`
13. `IS NOT NULL`
14. `EXISTS`
15. `NOT EXISTS`
16. `CASE`
17. `COALESCE`
18. `UNION`
19. `UNION ALL`

### Interview Rule

When solving SQL problems, think in this order:

```text
Need filtering?
    → WHERE

Need multiple conditions?
    → AND / OR

Need range?
    → BETWEEN

Need list of values?
    → IN

Need pattern matching?
    → LIKE / REGEXP

Need NULL handling?
    → IS NULL / COALESCE

Need subquery existence?
    → EXISTS

Need conditional output?
    → CASE

Need merge results?
    → UNION / UNION ALL
```

Master these operators first, and you'll be able to solve the majority of LeetCode SQL, interview SQL, and real-world MySQL queries.
