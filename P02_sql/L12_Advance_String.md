# Advanced String Functions, Regex, and Clauses in SQL

These functions are frequently asked in SDE, Backend, Data Engineer, and SQL interview rounds because real-world data is often stored as text.

---

# 1. Why String Functions Are Important

In databases, text data is rarely clean.

Examples:

| Original Data                               |
| ------------------------------------------- |
| " Ankit Raj "                               |
| "[ANKIT@GMAIL.COM](mailto:ANKIT@GMAIL.COM)" |
| "987-654-3210"                              |
| "Software Engineer"                         |

You may need to:

* Remove spaces
* Convert case
* Extract parts of text
* Search patterns
* Validate emails
* Replace characters
* Format data

This is where String Functions and Regex help.

---

# SQL String Functions

---

# 1. LENGTH()

Returns number of characters.

### Syntax

```sql
LENGTH(column_name)
```

### Example

```sql
SELECT LENGTH('ANKIT');
```

Output:

| LENGTH |
| ------ |
| 5      |

---

### Real Interview Use

Find names longer than 10 characters.

```sql
SELECT *
FROM employees
WHERE LENGTH(name) > 10;
```

---

# 2. LOWER()

Converts text to lowercase.

### Syntax

```sql
LOWER(text)
```

### Example

```sql
SELECT LOWER('ANKIT RAJ');
```

Output

| Result    |
| --------- |
| ankit raj |

---

### Use Case

Case-insensitive comparison.

```sql
SELECT *
FROM users
WHERE LOWER(email) = 'ankit@gmail.com';
```

---

# 3. UPPER()

Converts text to uppercase.

```sql
SELECT UPPER('ankit');
```

Output

| Result |
| ------ |
| ANKIT  |

---

### Use Case

Standardizing data.

```sql
SELECT UPPER(country)
FROM customers;
```

---

# 4. TRIM()

Removes leading and trailing spaces.

### Example

```sql
SELECT TRIM('   Ankit   ');
```

Output

| Result |
| ------ |
| Ankit  |

---

### Real Interview Example

```sql
SELECT *
FROM users
WHERE TRIM(name) = 'Ankit';
```

---

# 5. LTRIM()

Removes spaces from left side.

```sql
SELECT LTRIM('   Ankit');
```

Result

```text
Ankit
```

---

# 6. RTRIM()

Removes spaces from right side.

```sql
SELECT RTRIM('Ankit   ');
```

Result

```text
Ankit
```

---

# 7. CONCAT()

Joins multiple strings.

### Syntax

```sql
CONCAT(str1, str2, ...)
```

### Example

```sql
SELECT CONCAT('Ankit', ' ', 'Raj');
```

Output

| Result    |
| --------- |
| Ankit Raj |

---

### Real Use

Create full name.

```sql
SELECT CONCAT(first_name, ' ', last_name)
FROM employees;
```

---

# 8. CONCAT_WS()

WS = With Separator

### Example

```sql
SELECT CONCAT_WS('-', '2026', '06', '02');
```

Output

```text
2026-06-02
```

---

### Use Case

Create custom IDs.

```sql
SELECT CONCAT_WS('-', department_id, employee_id);
```

---

# 9. SUBSTRING()

Extract part of a string.

### Syntax

```sql
SUBSTRING(string, start, length)
```

---

### Example

```sql
SELECT SUBSTRING('ANKITRAJ', 1, 5);
```

Output

```text
ANKIT
```

---

### Use Case

Extract year from date.

```sql
SELECT SUBSTRING(order_date,1,4)
FROM orders;
```

---

# 10. LEFT()

Get characters from left.

```sql
SELECT LEFT('ANKITRAJ',5);
```

Output

```text
ANKIT
```

---

# 11. RIGHT()

Get characters from right.

```sql
SELECT RIGHT('ANKITRAJ',3);
```

Output

```text
RAJ
```

---

### Use Case

Extract email domain.

```sql
SELECT RIGHT(email,10)
FROM users;
```

---

# 12. REPLACE()

Replace text.

### Example

```sql
SELECT REPLACE(
       'software engineer',
       'engineer',
       'developer'
);
```

Output

```text
software developer
```

---

### Use Case

Clean phone numbers.

```sql
SELECT REPLACE(phone,'-','')
FROM customers;
```

---

# 13. REVERSE()

Reverse string.

```sql
SELECT REVERSE('ANKIT');
```

Output

```text
TIKNA
```

---

# 14. INSTR()

Returns first occurrence position.

```sql
SELECT INSTR('ANKITRAJ','RAJ');
```

Output

| Result |
| ------ |
| 6      |

---

### Use Case

Locate @ in email.

```sql
SELECT INSTR(email,'@')
FROM users;
```

---

# 15. LOCATE()

Similar to INSTR.

```sql
SELECT LOCATE('RAJ','ANKITRAJ');
```

Output

```text
6
```

---

# 16. POSITION()

ANSI SQL version.

```sql
SELECT POSITION('RAJ' IN 'ANKITRAJ');
```

Output

```text
6
```

---

# 17. LPAD()

Pad string on left.

```sql
SELECT LPAD('123',5,'0');
```

Output

```text
00123
```

---

### Use Case

Generate formatted IDs.

```sql
EMP001
EMP002
EMP003
```

---

# 18. RPAD()

Pad string on right.

```sql
SELECT RPAD('ABC',6,'X');
```

Output

```text
ABCXXX
```

---

# 19. ASCII()

Returns ASCII code.

```sql
SELECT ASCII('A');
```

Output

```text
65
```

---

# 20. CHAR()

Convert ASCII to character.

```sql
SELECT CHAR(65);
```

Output

```text
A
```

---

# Pattern Matching Clauses

---

# 1. LIKE

Most commonly used.

### Wildcards

| Symbol | Meaning             |
| ------ | ------------------- |
| %      | Any number of chars |
| _      | Single char         |

---

## Starts With

```sql
SELECT *
FROM employees
WHERE name LIKE 'A%';
```

Output

```text
Ankit
Aman
Aditi
```

---

## Ends With

```sql
WHERE name LIKE '%raj'
```

Output

```text
Ankitraj
Shivraj
```

---

## Contains

```sql
WHERE name LIKE '%kit%'
```

Output

```text
Ankit
```

---

## Single Character

```sql
WHERE name LIKE 'A____'
```

Matches exactly 5 letters.

```text
Ankit
Amanx
```

---

# REGEX (Regular Expressions)

Regex is much more powerful than LIKE.

---

# REGEXP / RLIKE

(MySQL)

### Syntax

```sql
column REGEXP pattern
```

---

# 1. Starts With

```sql
SELECT *
FROM users
WHERE name REGEXP '^A';
```

Meaning:

```text
^ = start
```

Matches:

```text
Ankit
Aman
Aditi
```

---

# 2. Ends With

```sql
WHERE name REGEXP 'raj$'
```

Matches:

```text
ankitraj
shivraj
```

---

# 3. Contains

```sql
WHERE name REGEXP 'kit'
```

Matches:

```text
Ankit
```

---

# Important Regex Symbols

| Symbol | Meaning       |
| ------ | ------------- |
| ^      | Start         |
| $      | End           |
| .      | Any character |
| *      | Zero or more  |
| +      | One or more   |
| ?      | Optional      |
| []     | Character set |
| [^]    | Not in set    |
| |      | OR            |
| {}     | Count         |

---

# Example 1

Exactly 3 digits

```sql
WHERE code REGEXP '^[0-9]{3}$'
```

Matches

```text
123
456
789
```

Not

```text
12
1234
```

---

# Example 2

Only Alphabets

```sql
WHERE name REGEXP '^[A-Za-z]+$'
```

Matches

```text
Ankit
Rahul
```

Not

```text
Ankit123
```

---

# Example 3

Valid Email

```sql
WHERE email REGEXP
'^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'
```

Matches

```text
abc@gmail.com
user123@yahoo.com
```

---

# Example 4

Phone Number

10 digits only

```sql
WHERE phone REGEXP '^[0-9]{10}$'
```

Matches

```text
9876543210
```

---

# REGEXP_REPLACE()

Replace matching pattern.

### Example

Remove all digits.

```sql
SELECT REGEXP_REPLACE(
       'abc123xyz',
       '[0-9]',
       ''
);
```

Output

```text
abcxyz
```

---

# REGEXP_SUBSTR()

Extract matching text.

```sql
SELECT REGEXP_SUBSTR(
       'abc123xyz',
       '[0-9]+'
);
```

Output

```text
123
```

---

# REGEXP_INSTR()

Position of regex match.

```sql
SELECT REGEXP_INSTR(
       'abc123xyz',
       '[0-9]+'
);
```

Output

```text
4
```

---

# REGEXP_LIKE()

Returns TRUE/FALSE.

```sql
SELECT REGEXP_LIKE(
       'abc123',
       '[0-9]'
);
```

Output

```text
1
```

---

# Most Important Interview Patterns

## Find Gmail Users

```sql
SELECT *
FROM users
WHERE email LIKE '%@gmail.com';
```

---

## Names Starting With A

```sql
SELECT *
FROM users
WHERE name LIKE 'A%';
```

---

## Names Ending With Raj

```sql
SELECT *
FROM users
WHERE name REGEXP 'Raj$';
```

---

## Extract Domain

```sql
SELECT
SUBSTRING_INDEX(email,'@',-1)
FROM users;
```

Input

```text
ankit@gmail.com
```

Output

```text
gmail.com
```

---

# Interview Cheat Sheet

| Function       | Purpose             |
| -------------- | ------------------- |
| LENGTH         | Count chars         |
| LOWER          | Lowercase           |
| UPPER          | Uppercase           |
| TRIM           | Remove spaces       |
| CONCAT         | Join strings        |
| SUBSTRING      | Extract text        |
| LEFT           | Left chars          |
| RIGHT          | Right chars         |
| REPLACE        | Replace text        |
| INSTR          | Find position       |
| LPAD           | Left padding        |
| RPAD           | Right padding       |
| LIKE           | Simple matching     |
| REGEXP         | Advanced matching   |
| REGEXP_REPLACE | Regex replacement   |
| REGEXP_SUBSTR  | Extract regex match |
| REGEXP_INSTR   | Match position      |

# Interview Tip

For SDE-2 SQL rounds:

1. Use **LIKE** when simple matching is enough.

   ```sql
   email LIKE '%gmail.com'
   ```

2. Use **REGEXP** when pattern validation is required.

   ```sql
   email REGEXP '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$'
   ```

3. Combine String Functions + Window Functions + CASE WHEN, because many LeetCode Hard SQL problems require all three together.

Example:

```sql
SELECT
    employee_id,
    UPPER(name) AS name,
    ROW_NUMBER() OVER(
        PARTITION BY department_id
        ORDER BY salary DESC
    ) AS rn
FROM employees;
```

This combines:

* `UPPER()`
* `ROW_NUMBER()`
* `PARTITION BY`
* `ORDER BY`

which is a very common interview pattern.
