# SQL SELECT Query Complete Notes (LeetCode SQL 50 Basics)

Covered Problems:

1. **1757 — Recyclable and Low Fat Products**
2. **584 — Find Customer Referee**
3. **595 — Big Countries**
4. **1148 — Article Views I**
5. **1683 — Invalid Tweets**

Main concepts covered:

* SELECT
* FROM
* WHERE
* AND / OR
* NULL handling
* DISTINCT
* ORDER BY
* AS alias
* CASE WHEN
* SQL functions
* Query execution order

---

# 1. SQL SELECT Statement Basics

## General Syntax

```sql
SELECT column1, column2
FROM table_name
WHERE condition;
```

Example:

```sql
SELECT name
FROM Customer
WHERE id = 10;
```

---

# Query Writing Order vs Execution Order

Very important for interviews.

## Writing Order

How developers write:

```sql
SELECT

FROM

JOIN

WHERE

GROUP BY

HAVING

ORDER BY

LIMIT
```

---

## Actual SQL Execution Order

Database internally executes:

```
1. FROM

2. JOIN / ON

3. WHERE

4. GROUP BY

5. HAVING

6. SELECT

7. DISTINCT

8. ORDER BY

9. LIMIT / OFFSET
```

Remember:

```
FROM
 ↓
WHERE
 ↓
GROUP BY
 ↓
HAVING
 ↓
SELECT
 ↓
DISTINCT
 ↓
ORDER BY
 ↓
LIMIT
```

---

# 2. FROM Clause

## Purpose

FROM decides:

> Which table should SQL read?

Example:

```sql
SELECT name
FROM Customer;
```

Execution:

```
1. Load Customer table
2. Read rows
```

At this point:

* All rows available
* All columns available

---

# 3. WHERE Clause

## Purpose

WHERE filters rows.

Example:

```sql
SELECT name
FROM Customer
WHERE age > 20;
```

Execution:

```
FROM Customer

      ↓

Check every row

      ↓

Keep only age > 20
```

---

# Problem 1: Recyclable and Low Fat Products

## Requirement

Find products where:

```
low_fats = Y

AND

recyclable = Y
```

---

## Query

```sql
SELECT product_id
FROM Products
WHERE low_fats = 'Y'
AND recyclable = 'Y';
```

---

## Execution

### Step 1: FROM

```sql
FROM Products
```

Load table:

```
id   low_fats   recyclable

0    Y          N
1    Y          Y
2    N          Y
3    Y          Y
```

---

### Step 2: WHERE

Condition:

```
low_fats='Y'
AND
recyclable='Y'
```

Checking:

```
0 → TRUE AND FALSE ❌

1 → TRUE AND TRUE  ✅

2 → FALSE AND TRUE ❌

3 → TRUE AND TRUE  ✅
```

---

### Step 3: SELECT

Return:

```
product_id

1
3
```

---

# AND Operator

Both conditions must be TRUE.

Truth table:

| A     | B     | A AND B |
| ----- | ----- | ------- |
| TRUE  | TRUE  | TRUE    |
| TRUE  | FALSE | FALSE   |
| FALSE | TRUE  | FALSE   |
| FALSE | FALSE | FALSE   |

---

# 4. NULL Handling

Important interview concept.

NULL means:

```
Unknown / Missing value
```

You cannot compare using:

❌ Wrong

```sql
WHERE column = NULL
```

❌ Wrong

```sql
WHERE column != NULL
```

Correct:

```sql
WHERE column IS NULL
```

```sql
WHERE column IS NOT NULL
```

---

# Problem 2: Find Customer Referee

## Requirement

Return customers:

* referee_id is not 2

OR

* no referee exists

---

## Query

```sql
SELECT name
FROM Customer
WHERE referee_id != 2
OR referee_id IS NULL;
```

---

## Execution

Input:

```
name     referee_id

Will     NULL
Jane     NULL
Alex     2
Bill     NULL
Zack     1
```

---

Condition:

```
referee_id != 2
OR
referee_id IS NULL
```

Checking:

```
Will

NULL OR TRUE

TRUE ✅


Alex

FALSE OR FALSE

FALSE ❌


Zack

TRUE OR FALSE

TRUE ✅
```

---

# OR Operator

Only one condition needs TRUE.

Truth table:

| A     | B     | A OR B |
| ----- | ----- | ------ |
| TRUE  | TRUE  | TRUE   |
| TRUE  | FALSE | TRUE   |
| FALSE | TRUE  | TRUE   |
| FALSE | FALSE | FALSE  |

---

# 5. Big Countries

## Requirement

Country is big if:

```
area >= 3000000

OR

population >= 25000000
```

---

## Query

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000
OR population >= 25000000;
```

---

## Execution

Input:

```
Country        area      population

Afghanistan    652230    25500100

Albania        28748     2831741
```

Checking:

Afghanistan:

```
area condition

FALSE


population condition

TRUE


FALSE OR TRUE

TRUE
```

Selected ✅

---

# 6. CASE WHEN Statement

CASE works like if-else.

Syntax:

```sql
CASE

WHEN condition

THEN value1

ELSE value2

END
```

Similar Java:

```java
if(condition)
 return value1;

else
 return value2;
```

---

Example:

```sql
SELECT name,
CASE
WHEN population > 25000000
THEN 'Large'
ELSE 'Small'
END AS type
FROM World;
```

---

# CASE inside WHERE

Example:

```sql
SELECT name
FROM World
WHERE
CASE
WHEN population>25000000
THEN 1
ELSE 0
END = 1;
```

Execution:

```
condition true

      ↓

return 1

      ↓

1=1 TRUE

      ↓

keep row
```

---

# 7. DISTINCT Keyword

Purpose:

Remove duplicate values.

---

# Problem: Article Views

Requirement:

Find authors who viewed their own articles.

Meaning:

```
author_id = viewer_id
```

---

## Query

```sql
SELECT DISTINCT author_id AS id
FROM Views
WHERE author_id = viewer_id
ORDER BY id;
```

---

# Execution Order

## Step 1

FROM:

```
Load Views table
```

---

## Step 2

WHERE:

```
author_id = viewer_id
```

Example:

```
7 = 7 ✅

4 = 4 ✅

4 = 4 ✅
```

Temporary:

```
7

4

4
```

---

## Step 3

SELECT:

```
author_id AS id
```

---

## Step 4

DISTINCT:

Before:

```
7
4
4
```

After:

```
7
4
```

---

## Step 5

ORDER BY:

```
4
7
```

---

# AS Keyword

Used for renaming columns.

Example:

```sql
SELECT author_id AS id
```

Before:

```
author_id
```

After:

```
id
```

---

# 8. String Functions

Problem:

Invalid Tweets

Requirement:

Find tweets having characters > 15.

---

# LENGTH()

Syntax:

```sql
LENGTH(column)
```

Example:

```sql
SELECT LENGTH('Hello');
```

Output:

```
5
```

---

# Query

```sql
SELECT tweet_id
FROM Tweets
WHERE LENGTH(content)>15;
```

---

# Execution

FROM:

```
Load Tweets
```

WHERE:

```
calculate length
```

Example:

```
"Hello"

length = 5

5>15 ❌
```

```
"More than fifteen chars"

length=24

24>15 ✅
```

SELECT:

```
return tweet_id
```

---

# LENGTH vs CHAR_LENGTH

## LENGTH()

Counts bytes.

Example:

```sql
LENGTH(content)
```

---

## CHAR_LENGTH()

Counts actual characters.

Better:

```sql
CHAR_LENGTH(content)
```

For interviews:

Prefer:

```sql
SELECT tweet_id
FROM Tweets
WHERE CHAR_LENGTH(content)>15;
```

---

# Common SQL Mistakes

## 1. Using ==

Wrong:

```sql
WHERE id == 10
```

Correct:

```sql
WHERE id = 10
```

---

## 2. Java style functions

Wrong:

```sql
content.length()
```

Correct:

```sql
LENGTH(content)
```

---

## 3. NULL comparison

Wrong:

```sql
value != NULL
```

Correct:

```sql
value IS NOT NULL
```

---

## 4. Alias in WHERE

Wrong:

```sql
SELECT author_id AS id
FROM Views
WHERE id=10;
```

Because WHERE executes before SELECT.

Correct:

```sql
WHERE author_id=10;
```

---

# Time Complexity Summary

Most SELECT + WHERE queries:

```
Without index:

Time: O(n)

Space: O(1)
```

Because database scans all rows.

---

With index:

Example:

```sql
CREATE INDEX idx_name
ON Customer(name);
```

Search becomes faster.

---

# Interview Rule Summary

| Need                         | Use           |
| ---------------------------- | ------------- |
| Filter rows                  | WHERE         |
| Multiple required conditions | AND           |
| Any one condition            | OR            |
| Remove duplicates            | DISTINCT      |
| Rename column                | AS            |
| Check NULL                   | IS NULL       |
| String length                | CHAR_LENGTH() |
| Sort result                  | ORDER BY      |
| Custom logic                 | CASE WHEN     |

These concepts cover the first section of SQL 50 and are the foundation for joins, aggregation, and advanced queries.
