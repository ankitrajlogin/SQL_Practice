When people say **"convert multiple rows into one row"** in SQL, they are usually talking about **String Aggregation Functions** and sometimes **JSON Aggregation Functions**.

These functions are extremely common in interviews because many business reports require:

> "For each customer, show all products purchased."

instead of

```text
Customer A  Pen
Customer A  Book
Customer A  Pencil
```

they want

```text
Customer A  Pen,Book,Pencil
```

---

# 1. GROUP_CONCAT() (MySQL)

Most important function for LeetCode SQL.

## Purpose

Combines multiple rows into one string.

### Example

| customer | product |
| -------- | ------- |
| A        | Pen     |
| A        | Book    |
| A        | Pencil  |

Query:

```sql
SELECT customer,
       GROUP_CONCAT(product)
FROM Orders
GROUP BY customer;
```

Output:

| customer | products        |
| -------- | --------------- |
| A        | Pen,Book,Pencil |

---

# Complete Syntax

```sql
GROUP_CONCAT(
    [DISTINCT] expression
    ORDER BY column
    SEPARATOR ','
)
```

---

# 2. GROUP_CONCAT(DISTINCT)

Removes duplicates.

### Example

| customer | product |
| -------- | ------- |
| A        | Pen     |
| A        | Pen     |
| A        | Book    |

Query:

```sql
SELECT customer,
       GROUP_CONCAT(DISTINCT product)
FROM Orders
GROUP BY customer;
```

Output:

```text
Pen,Book
```

instead of

```text
Pen,Pen,Book
```

---

# 3. GROUP_CONCAT + ORDER BY

Sort values before joining.

### Example

Data:

```text
Pencil
Book
Pen
```

Query:

```sql
GROUP_CONCAT(product ORDER BY product)
```

Output:

```text
Book,Pen,Pencil
```

---

# 4. GROUP_CONCAT + DESC

```sql
GROUP_CONCAT(product ORDER BY product DESC)
```

Output:

```text
Pencil,Pen,Book
```

---

# 5. GROUP_CONCAT + SEPARATOR

Default separator:

```text
,
```

Custom separator:

```sql
GROUP_CONCAT(product SEPARATOR ' | ')
```

Output:

```text
Pen | Book | Pencil
```

---

# 6. Complete Interview Version

```sql
GROUP_CONCAT(
    DISTINCT product
    ORDER BY product
    SEPARATOR ','
)
```

Used in:

* LeetCode 1484
* Reporting problems
* Product aggregation problems

---

# Other Row-to-One-Row Functions

These may not be available in MySQL LeetCode but are important in real projects.

---

# 7. STRING_AGG() (PostgreSQL / SQL Server)

Equivalent of GROUP_CONCAT.

### Example

```sql
SELECT customer,
       STRING_AGG(product, ',')
FROM orders
GROUP BY customer;
```

Output:

```text
Pen,Book,Pencil
```

---

# With Ordering

```sql
STRING_AGG(product, ',' ORDER BY product)
```

---

# 8. LISTAGG() (Oracle)

Oracle version.

```sql
SELECT customer,
       LISTAGG(product, ',')
       WITHIN GROUP (ORDER BY product)
FROM orders
GROUP BY customer;
```

Output:

```text
Book,Pen,Pencil
```

---

# JSON Aggregation Functions

Modern databases often store results as JSON instead of strings.

---

# 9. JSON_ARRAYAGG()

Creates JSON array.

### Example

| customer | product |
| -------- | ------- |
| A        | Pen     |
| A        | Book    |

Query:

```sql
SELECT customer,
       JSON_ARRAYAGG(product)
FROM orders
GROUP BY customer;
```

Output:

```json
["Pen","Book"]
```

---

# 10. JSON_OBJECTAGG()

Creates JSON object.

### Example

| product | qty |
| ------- | --- |
| Pen     | 5   |
| Book    | 3   |

Query:

```sql
SELECT JSON_OBJECTAGG(product, qty)
FROM Orders;
```

Output:

```json
{
  "Pen":5,
  "Book":3
}
```

---

# 11. ARRAY_AGG() (PostgreSQL)

Creates array.

```sql
SELECT customer,
       ARRAY_AGG(product)
FROM orders
GROUP BY customer;
```

Output:

```text
{Pen,Book,Pencil}
```

---

# LeetCode Functions for "Many Rows → One Row"

## String Output

```sql
GROUP_CONCAT()
```

Example:

```text
Pen,Book,Pencil
```

---

## Unique String Output

```sql
GROUP_CONCAT(DISTINCT column)
```

Example:

```text
Pen,Book
```

---

## Sorted String Output

```sql
GROUP_CONCAT(
    DISTINCT column
    ORDER BY column
)
```

Example:

```text
Book,Pen,Pencil
```

---

# Frequently Asked Interview Patterns

## Pattern 1

For each date show all products.

```sql
SELECT sell_date,
       GROUP_CONCAT(product)
FROM Activities
GROUP BY sell_date;
```

---

## Pattern 2

For each date show unique products.

```sql
SELECT sell_date,
       GROUP_CONCAT(DISTINCT product)
FROM Activities
GROUP BY sell_date;
```

---

## Pattern 3

For each date show unique products alphabetically.

```sql
SELECT sell_date,
       GROUP_CONCAT(
           DISTINCT product
           ORDER BY product
       )
FROM Activities
GROUP BY sell_date;
```

---

## Pattern 4

For each department show employee names.

```sql
SELECT department,
       GROUP_CONCAT(employee_name)
FROM Employees
GROUP BY department;
```

---

# Interview Rule

Whenever the problem says:

* "show all products"
* "show all employee names"
* "show all customers"
* "combine values into one row"
* "return comma separated list"

Immediately think:

```sql
GROUP_CONCAT()
```

And ask yourself:

1. Do duplicates need removal?

   ```sql
   DISTINCT
   ```

2. Does order matter?

   ```sql
   ORDER BY
   ```

3. Do I need a custom separator?

   ```sql
   SEPARATOR
   ```

The most common and most important pattern for LeetCode is:

```sql
GROUP_CONCAT(
    DISTINCT column
    ORDER BY column
)
```

This single pattern solves a large number of SQL aggregation questions.
