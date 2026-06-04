For SQL interviews (especially SDE-2), date operations are extremely important. Let's cover all the common ways to find differences between dates and perform date arithmetic in MySQL.

# 1. DATEDIFF()

Returns the difference in **days** between two dates.

Syntax:

```sql
DATEDIFF(date1, date2)
```

Result:

```sql
date1 - date2
```

Example:

```sql
SELECT DATEDIFF('2025-05-30', '2025-05-25');
```

Output:

```text
5
```

Meaning:

```text
2025-05-30 - 2025-05-25 = 5 days
```

---

## Finding Consecutive Dates

```sql
SELECT *
FROM Weather w1
JOIN Weather w2
ON DATEDIFF(w1.recordDate, w2.recordDate) = 1;
```

Meaning:

```text
w1 date is exactly 1 day after w2 date
```

---

# 2. DATE_ADD()

Add days/months/years/etc.

Syntax:

```sql
DATE_ADD(date, INTERVAL value unit)
```

Example:

```sql
SELECT DATE_ADD('2025-05-30', INTERVAL 1 DAY);
```

Output:

```text
2025-05-31
```

---

### Add Month

```sql
SELECT DATE_ADD('2025-05-30', INTERVAL 1 MONTH);
```

Output:

```text
2025-06-30
```

---

### Add Year

```sql
SELECT DATE_ADD('2025-05-30', INTERVAL 1 YEAR);
```

Output:

```text
2026-05-30
```

---

# 3. DATE_SUB()

Subtract days/months/years.

Syntax:

```sql
DATE_SUB(date, INTERVAL value unit)
```

Example:

```sql
SELECT DATE_SUB('2025-05-30', INTERVAL 7 DAY);
```

Output:

```text
2025-05-23
```

---

# 4. Direct Date Arithmetic

MySQL sometimes allows:

```sql
SELECT '2025-05-30' + INTERVAL 1 DAY;
```

or

```sql
SELECT '2025-05-30' - INTERVAL 1 DAY;
```

Output:

```text
2025-05-31
2025-05-29
```

Common in production code.

---

# 5. TIMESTAMPDIFF()

Returns difference in a specific unit.

Syntax:

```sql
TIMESTAMPDIFF(unit, start_date, end_date)
```

Example:

```sql
SELECT TIMESTAMPDIFF(DAY,
                     '2025-05-01',
                     '2025-05-30');
```

Output:

```text
29
```

---

## Difference in Months

```sql
SELECT TIMESTAMPDIFF(MONTH,
                     '2024-01-01',
                     '2025-05-01');
```

Output:

```text
16
```

---

## Difference in Years

```sql
SELECT TIMESTAMPDIFF(YEAR,
                     '2000-01-01',
                     CURDATE());
```

Useful for age calculations.

---

# 6. TIMEDIFF()

For time values.

Example:

```sql
SELECT TIMEDIFF('12:00:00',
                '10:30:00');
```

Output:

```text
01:30:00
```

---

# 7. CURDATE()

Current date.

```sql
SELECT CURDATE();
```

Output:

```text
2026-05-30
```

---

# 8. NOW()

Current date and time.

```sql
SELECT NOW();
```

Output:

```text
2026-05-30 18:25:00
```

---

# 9. Extract Parts of Date

### Year

```sql
SELECT YEAR(order_date);
```

### Month

```sql
SELECT MONTH(order_date);
```

### Day

```sql
SELECT DAY(order_date);
```

### Week

```sql
SELECT WEEK(order_date);
```

### Quarter

```sql
SELECT QUARTER(order_date);
```

---

# 10. Common Interview Patterns

## A. Orders in Last 30 Days

```sql
SELECT *
FROM Orders
WHERE order_date >= DATE_SUB(CURDATE(), INTERVAL 30 DAY);
```

---

## B. Yesterday's Records

```sql
SELECT *
FROM Orders
WHERE order_date = DATE_SUB(CURDATE(), INTERVAL 1 DAY);
```

---

## C. Consecutive Dates

```sql
SELECT *
FROM A
JOIN B
ON DATEDIFF(A.date, B.date) = 1;
```

---

## D. Employees Joined More Than 5 Years Ago

```sql
SELECT *
FROM Employees
WHERE TIMESTAMPDIFF(YEAR,
                    join_date,
                    CURDATE()) > 5;
```

---

## E. Find Today's Records

```sql
SELECT *
FROM Orders
WHERE DATE(created_at) = CURDATE();
```

---

# Most Important Functions for Interviews

| Function          | Purpose                           |
| ----------------- | --------------------------------- |
| `DATEDIFF()`      | Difference in days                |
| `DATE_ADD()`      | Add date interval                 |
| `DATE_SUB()`      | Subtract date interval            |
| `TIMESTAMPDIFF()` | Difference in year/month/day/hour |
| `CURDATE()`       | Current date                      |
| `NOW()`           | Current datetime                  |
| `YEAR()`          | Extract year                      |
| `MONTH()`         | Extract month                     |
| `DAY()`           | Extract day                       |
| `WEEK()`          | Extract week                      |
| `QUARTER()`       | Extract quarter                   |

# What to Memorize for SQL Interviews

These 5 cover about 90% of interview date questions:

```sql
DATEDIFF(date1, date2)

DATE_ADD(date, INTERVAL n DAY)

DATE_SUB(date, INTERVAL n DAY)

TIMESTAMPDIFF(YEAR, start, end)

CURDATE()
```

If you're practicing LeetCode SQL 50, you'll repeatedly see these functions in questions involving weather data, login streaks, retention analysis, monthly reports, active users, and order analytics.
