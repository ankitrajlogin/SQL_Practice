# LeetCode 1484. Group Sold Products By The Date

## Problem Understanding

Table:

| sell_date  | product    |
| ---------- | ---------- |
| 2020-05-30 | Headphone  |
| 2020-06-01 | Pencil     |
| 2020-06-02 | Mask       |
| 2020-05-30 | Basketball |
| 2020-06-01 | Bible      |
| 2020-06-02 | Mask       |
| 2020-05-30 | T-Shirt    |

Output:

| sell_date  | num_sold | products                     |
| ---------- | -------- | ---------------------------- |
| 2020-05-30 | 3        | Basketball,Headphone,T-Shirt |
| 2020-06-01 | 2        | Bible,Pencil                 |
| 2020-06-02 | 1        | Mask                         |

### Requirements

For each date:

1. Count distinct products sold.
2. List distinct products.
3. Products must be sorted alphabetically.
4. Dates should be sorted ascending.

---

# Key SQL Concepts Used

## 1. GROUP BY

Groups all rows having the same `sell_date`.

```sql
GROUP BY sell_date
```

Example:

Before grouping:

| sell_date  | product    |
| ---------- | ---------- |
| 2020-05-30 | Headphone  |
| 2020-05-30 | Basketball |
| 2020-05-30 | T-Shirt    |

After grouping:

```text
2020-05-30
    ├── Headphone
    ├── Basketball
    └── T-Shirt
```

---

## 2. COUNT(DISTINCT)

Counts unique products only.

```sql
COUNT(DISTINCT product)
```

Example:

| Product |
| ------- |
| Mask    |
| Mask    |
| Mask    |

Result:

```sql
COUNT(product) = 3
COUNT(DISTINCT product) = 1
```

---

## 3. GROUP_CONCAT()

Combines multiple rows into one string.

```sql
GROUP_CONCAT(product)
```

Example:

Products:

```text
Basketball
Headphone
T-Shirt
```

Result:

```text
Basketball,Headphone,T-Shirt
```

---

## 4. DISTINCT inside GROUP_CONCAT

Removes duplicates.

```sql
GROUP_CONCAT(DISTINCT product)
```

Example:

```text
Mask
Mask
Mask
```

Result:

```text
Mask
```

---

## 5. ORDER BY inside GROUP_CONCAT

Sorts products alphabetically.

```sql
GROUP_CONCAT(DISTINCT product ORDER BY product)
```

Example:

Before:

```text
T-Shirt
Basketball
Headphone
```

After:

```text
Basketball,Headphone,T-Shirt
```

---

# Solution

```sql
SELECT
    sell_date,
    COUNT(DISTINCT product) AS num_sold,
    GROUP_CONCAT(
        DISTINCT product
        ORDER BY product
        SEPARATOR ','
    ) AS products
FROM Activities
GROUP BY sell_date
ORDER BY sell_date;
```

---

# Step-by-Step Execution

### Input

| sell_date  | product    |
| ---------- | ---------- |
| 2020-05-30 | Headphone  |
| 2020-05-30 | Basketball |
| 2020-05-30 | T-Shirt    |
| 2020-06-02 | Mask       |
| 2020-06-02 | Mask       |

---

### Step 1: GROUP BY sell_date

Group rows by date.

#### Group 1

```text
2020-05-30
    Headphone
    Basketball
    T-Shirt
```

#### Group 2

```text
2020-06-02
    Mask
    Mask
```

---

### Step 2: COUNT(DISTINCT product)

For Group 1:

```text
Headphone
Basketball
T-Shirt

Count = 3
```

For Group 2:

```text
Mask
Mask

Distinct Count = 1
```

---

### Step 3: GROUP_CONCAT

Group 1:

```sql
GROUP_CONCAT(DISTINCT product ORDER BY product)
```

Result:

```text
Basketball,Headphone,T-Shirt
```

Group 2:

```text
Mask
```

---

### Step 4: Final Output

| sell_date  | num_sold | products                     |
| ---------- | -------- | ---------------------------- |
| 2020-05-30 | 3        | Basketball,Headphone,T-Shirt |
| 2020-06-02 | 1        | Mask                         |

---

# Interview Thinking Process

When you see:

### "Count unique values per group"

Think:

```sql
COUNT(DISTINCT column)
```

---

### "Combine multiple rows into one string"

Think:

```sql
GROUP_CONCAT()
```

---

### "Remove duplicates while concatenating"

Think:

```sql
GROUP_CONCAT(DISTINCT column)
```

---

### "Sort values inside concatenated string"

Think:

```sql
GROUP_CONCAT(
    DISTINCT column
    ORDER BY column
)
```

---

# Pattern to Remember

Whenever a problem says:

> For each group, show all values in one row

Use:

```sql
SELECT
    group_column,
    GROUP_CONCAT(
        DISTINCT value_column
        ORDER BY value_column
    )
FROM table
GROUP BY group_column;
```

This is a very common SQL interview pattern for **group aggregation + string aggregation** problems.
