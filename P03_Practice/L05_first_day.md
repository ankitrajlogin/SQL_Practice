# LeetCode 550: Game Play Analysis IV

This is another classic SQL interview question.

It tests:

* First login per player
* Date arithmetic
* Retention analysis
* Aggregation
* Window functions / Self Join

---

# Problem Statement

Table:

```sql
Activity
+-----------+-----------+------------+--------------+
| player_id | device_id | event_date | games_played |
+-----------+-----------+------------+--------------+
```

Each row represents a player logging into the game.

---

# What Is The Question Asking?

Find:

> Fraction of players who logged in again on the day immediately after their first login.

Return rounded to 2 decimal places.

---

# Example

Data:

| player_id | event_date |
| --------- | ---------- |
| 1         | 2016-03-01 |
| 1         | 2016-03-02 |
| 2         | 2017-06-25 |
| 3         | 2016-03-01 |
| 3         | 2016-03-03 |

---

Player 1

First login:

```text
2016-03-01
```

Next day login:

```text
2016-03-02
```

Eligible ✅

---

Player 2

Only one login.

Not eligible ❌

---

Player 3

First login:

```text
2016-03-01
```

Next login:

```text
2016-03-03
```

Not immediately next day ❌

---

Result:

```text
1 eligible player
3 total players

Fraction = 1/3 = 0.33
```

---

# How To Think

The question can be broken into 3 steps:

### Step 1

Find each player's first login date.

### Step 2

Check whether that player logged in on:

```text
first_login + 1 day
```

### Step 3

Count such players and divide by total players.

---

# Step 1: Find First Login

```sql
SELECT
    player_id,
    MIN(event_date) AS first_login
FROM Activity
GROUP BY player_id;
```

Example output:

| player_id | first_login |
| --------- | ----------- |
| 1         | 2016-03-01  |
| 2         | 2017-06-25  |
| 3         | 2016-03-01  |

---

# Step 2: Check Next Day Login

Need to verify:

```text
event_date = first_login + 1 day
```

We join back to Activity.

---

# Optimal Solution (Most Common)

```sql
SELECT
    ROUND(
        COUNT(DISTINCT a.player_id)
        /
        (SELECT COUNT(DISTINCT player_id) FROM Activity),
        2
    ) AS fraction
FROM Activity a
JOIN (
    SELECT
        player_id,
        MIN(event_date) AS first_login
    FROM Activity
    GROUP BY player_id
) f
ON a.player_id = f.player_id
AND a.event_date = DATE_ADD(f.first_login, INTERVAL 1 DAY);
```

---

# Understanding The Join

Suppose first login table:

| player_id | first_login |
| --------- | ----------- |
| 1         | 03-01       |
| 2         | 06-25       |
| 3         | 03-01       |

After:

```sql
DATE_ADD(first_login, INTERVAL 1 DAY)
```

| player_id | date_needed |
| --------- | ----------- |
| 1         | 03-02       |
| 2         | 06-26       |
| 3         | 03-02       |

Now join with Activity.

Only players having that exact date survive.

---

Player 1

```text
03-02 exists
```

Match ✅

---

Player 2

```text
06-26 doesn't exist
```

No match ❌

---

Player 3

```text
03-02 doesn't exist
```

No match ❌

---

Result:

```text
COUNT(DISTINCT player_id)
=
1
```

---

# Denominator

```sql
SELECT COUNT(DISTINCT player_id)
FROM Activity
```

Total players:

```text
3
```

---

# Fraction

```text
1 / 3
=
0.3333
```

Rounded:

```text
0.33
```

---

# Why DISTINCT?

Suppose data:

| player_id | event_date |
| --------- | ---------- |
| 1         | 03-01      |
| 1         | 03-02      |
| 1         | 03-02      |

Join could produce duplicate rows.

We only care whether player qualifies.

Hence:

```sql
COUNT(DISTINCT player_id)
```

---

# Window Function Solution (SDE-2 Preferred)

```sql
WITH first_login AS (
    SELECT
        player_id,
        event_date,
        MIN(event_date) OVER(
            PARTITION BY player_id
        ) AS first_date
    FROM Activity
)
SELECT
    ROUND(
        COUNT(DISTINCT CASE
            WHEN event_date = DATE_ADD(first_date, INTERVAL 1 DAY)
            THEN player_id
        END)
        /
        COUNT(DISTINCT player_id),
        2
    ) AS fraction
FROM first_login;
```

---

# Interview Pattern

Whenever you see:

```text
Day after first login
Day after purchase
Within 7 days of signup
Retention
Repeat users
```

Think:

### Pattern 1

```sql
MIN(date)
```

Find first activity.

---

### Pattern 2

Join back to original table.

---

### Pattern 3

Check date difference.

Examples:

```sql
DATE_ADD(...)
DATEDIFF(...)
```

---

# Similar Questions

This pattern appears in:

* User Retention Analysis
* Repeat Purchases
* Returning Customers
* Consecutive Login Problems
* Day-1 Retention Metrics
* Product Analytics SQL Interviews

---

# Interview Explanation (2 Lines)

> First, find each player's first login date using `MIN(event_date)`. Then join it back with the Activity table and check if the player has a login on exactly the next day (`first_login + 1 day`). Count such players and divide by the total number of players to get the required fraction.
