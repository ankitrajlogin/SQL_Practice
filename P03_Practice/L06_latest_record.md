# LeetCode 1164. Product Price at a Given Date

This is an important SQL interview problem because it tests:

* `GROUP BY`
* `MAX()`
* Joins
* Handling missing records
* Understanding temporal (time-based) data

---

# Step 1: Understand the Problem

Table:

| product_id | new_price | change_date |
| ---------- | --------- | ----------- |
| 1          | 20        | 2019-08-14  |
| 2          | 50        | 2019-08-14  |
| 1          | 30        | 2019-08-15  |
| 1          | 35        | 2019-08-16  |
| 2          | 65        | 2019-08-17  |
| 3          | 20        | 2019-08-18  |

Need:

```text
Find price of every product on 2019-08-16
```

Special Rule:

```text
Before any change,
price = 10
```

---

# Step 2: Think Like an Interviewer

Interviewer asks:

> What determines the price on 2019-08-16?

Answer:

```text
The latest update on or before 2019-08-16.
```

Example:

Product 1

| Date       | Price |
| ---------- | ----- |
| 2019-08-14 | 20    |
| 2019-08-15 | 30    |
| 2019-08-16 | 35    |

Price on 2019-08-16:

```text
35
```

because it is the latest update before or on the target date.

---

Product 2

| Date       | Price |
| ---------- | ----- |
| 2019-08-14 | 50    |
| 2019-08-17 | 65    |

Price on 2019-08-16:

```text
50
```

because the update on 2019-08-17 hasn't happened yet.

---

Product 3

| Date       | Price |
| ---------- | ----- |
| 2019-08-18 | 20    |

Price on 2019-08-16:

```text
10
```

because no update has happened yet.

---

# Step 3: Break Into Two Groups

There are only two types of products.

## Group 1

Products having at least one update:

```sql
change_date <= '2019-08-16'
```

Need:

```text
latest update
```

---

## Group 2

Products having NO update:

```sql
change_date <= '2019-08-16'
```

Need:

```text
default price = 10
```

---

# Step 4: Solve Group 1

Find latest date for every product.

```sql
SELECT product_id,
       MAX(change_date)
FROM Products
WHERE change_date <= '2019-08-16'
GROUP BY product_id;
```

Result:

| product_id | max_date   |
| ---------- | ---------- |
| 1          | 2019-08-16 |
| 2          | 2019-08-14 |

---

# Step 5: Get Price Corresponding To Latest Date

Join back.

```sql
SELECT p.product_id,
       p.new_price
FROM Products p
JOIN
(
    SELECT product_id,
           MAX(change_date) AS max_date
    FROM Products
    WHERE change_date <= '2019-08-16'
    GROUP BY product_id
) x
ON p.product_id = x.product_id
AND p.change_date = x.max_date;
```

Result:

| product_id | price |
| ---------- | ----- |
| 1          | 35    |
| 2          | 50    |

---

# Step 6: Find Products With No Valid Update

Need products whose first update is after 2019-08-16.

Example:

| product_id | change_date |
| ---------- | ----------- |
| 3          | 2019-08-18  |

Query:

```sql
SELECT product_id
FROM Products
GROUP BY product_id
HAVING MIN(change_date) > '2019-08-16';
```

Result:

| product_id |
| ---------- |
| 3          |

Their price:

```text
10
```

---

# Step 7: Combine Both Results

```sql
SELECT product_id,
       10 AS price
FROM Products
GROUP BY product_id
HAVING MIN(change_date) > '2019-08-16'

UNION

SELECT p.product_id,
       p.new_price AS price
FROM Products p
JOIN
(
    SELECT product_id,
           MAX(change_date) AS max_date
    FROM Products
    WHERE change_date <= '2019-08-16'
    GROUP BY product_id
) x
ON p.product_id = x.product_id
AND p.change_date = x.max_date;
```

---

# Complete Execution

Input:

| product_id | new_price | change_date |
| ---------- | --------- | ----------- |
| 1          | 20        | 2019-08-14  |
| 2          | 50        | 2019-08-14  |
| 1          | 30        | 2019-08-15  |
| 1          | 35        | 2019-08-16  |
| 2          | 65        | 2019-08-17  |
| 3          | 20        | 2019-08-18  |

---

## First Part

```sql
HAVING MIN(change_date) > '2019-08-16'
```

Result:

| product_id | price |
| ---------- | ----- |
| 3          | 10    |

---

## Second Part

Latest valid update:

| product_id | max_date   |
| ---------- | ---------- |
| 1          | 2019-08-16 |
| 2          | 2019-08-14 |

Join:

| product_id | price |
| ---------- | ----- |
| 1          | 35    |
| 2          | 50    |

---

## UNION

| product_id | price |
| ---------- | ----- |
| 1          | 35    |
| 2          | 50    |
| 3          | 10    |

Final Answer.

---

# Window Function Solution (SDE-2 Friendly)

If interviewer asks for a window function approach:

```sql
WITH ranked AS
(
    SELECT *,
           ROW_NUMBER() OVER(
               PARTITION BY product_id
               ORDER BY change_date DESC
           ) AS rn
    FROM Products
    WHERE change_date <= '2019-08-16'
)

SELECT product_id,
       new_price AS price
FROM ranked
WHERE rn = 1

UNION

SELECT DISTINCT product_id,
       10 AS price
FROM Products
WHERE product_id NOT IN
(
    SELECT product_id
    FROM ranked
);
```

---

# Interview Pattern To Remember

Whenever you hear:

```text
Price on a given date
Status on a given date
Salary on a given date
Latest record before date
```

Think:

### Step 1

```sql
MAX(date)
WHERE date <= target_date
```

### Step 2

Join back to get the row.

```sql
(product_id, date)
```

### Step 3

Handle missing records separately.

This pattern appears frequently in SQL interviews and real-world audit/history tables.
