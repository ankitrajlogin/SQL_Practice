# LeetCode 1517: Explain This Solution Properly

```sql
SELECT *
FROM Users
WHERE REGEXP_LIKE(
    mail,
    '^[A-Za-z][A-Za-z0-9_.-]*@leetcode\\.com$',
    'c'
);
```

---

# 1. What is `REGEXP_LIKE()`?

`REGEXP_LIKE()` checks whether a string matches a regular expression pattern.

Syntax:

```sql
REGEXP_LIKE(
    expression,
    pattern,
    match_type
)
```

### Parameters

| Parameter  | Meaning                |
| ---------- | ---------------------- |
| expression | Column/string to check |
| pattern    | Regex pattern          |
| match_type | Matching options       |

In our case:

```sql
REGEXP_LIKE(
    mail,
    '^[A-Za-z][A-Za-z0-9_.-]*@leetcode\\.com$',
    'c'
)
```

means:

> Check whether `mail` follows the specified email pattern using case-sensitive matching.

---

# 2. What does `'c'` mean?

```sql
'c'
```

means:

```text
Case-sensitive matching
```

Without it:

```sql
REGEXP_LIKE(mail, pattern)
```

MySQL may use a case-insensitive collation.

Then:

```text
winston@leetcode.com
winston@leetcode.COM
winston@LEETCODE.COM
```

all match.

---

### With `'c'`

```sql
REGEXP_LIKE(mail, pattern, 'c')
```

Now:

```text
winston@leetcode.com  ✓
winston@leetcode.COM  ✗
winston@LEETCODE.COM  ✗
```

because the domain must be exactly:

```text
@leetcode.com
```

---

# 3. Understanding the Pattern

Pattern:

```regex
^[A-Za-z][A-Za-z0-9_.-]*@leetcode\.com$
```

Let's break it into pieces.

---

# Part 1: `^`

```regex
^
```

Means:

```text
Start of string
```

Example:

```text
abc@gmail.com
^
```

Matching starts from the first character.

---

# Part 2: `[A-Za-z]`

```regex
[A-Za-z]
```

Means:

```text
One alphabet letter
```

Equivalent to:

```text
A-Z OR a-z
```

Valid:

```text
a
B
z
M
```

Invalid:

```text
1
_
.
@
```

---

### Why?

The problem says:

> The prefix must begin with a letter.

So:

```text
alice@leetcode.com
```

✓

but

```text
1alice@leetcode.com
```

✗

---

# Part 3: `[A-Za-z0-9_.-]*`

```regex
[A-Za-z0-9_.-]*
```

This is the rest of the username.

---

## Character Class

```regex
[A-Za-z0-9_.-]
```

Allows:

```text
Letters
Digits
_
.
-
```

Examples:

```text
abc
abc123
abc_123
abc.xyz
abc-def
```

all valid.

---

## What does `*` mean?

```regex
*
```

means:

```text
Zero or more occurrences
```

Examples:

```text
a
abc
abc123
abc_xyz
```

all match.

---

### Example Matching

For:

```text
alice_123
```

Regex sees:

```text
a                -> [A-Za-z]
lice_123         -> [A-Za-z0-9_.-]*
```

Match ✓

---

# Part 4: `@leetcode\.com`

Must appear exactly.

```regex
@leetcode\.com
```

---

## Why `\.`?

In regex:

```regex
.
```

means:

```text
Any single character
```

Example:

```regex
a.b
```

matches:

```text
acb
a1b
a#b
```

---

But we need a real dot:

```text
leetcode.com
         ^
```

Therefore:

```regex
\.
```

means:

```text
Literal dot
```

---

## Why Double Slash?

Inside SQL strings:

```sql
'\\.'
```

produces:

```regex
\.
```

because SQL consumes one backslash.

So:

```sql
'@leetcode\\.com'
```

becomes:

```regex
@leetcode\.com
```

---

# Part 5: `$`

```regex
$
```

means:

```text
End of string
```

---

Why important?

Without `$`:

```regex
@leetcode\.com
```

would match:

```text
alice@leetcode.com.cn
```

because `@leetcode.com` exists inside the string.

---

With:

```regex
@leetcode\.com$
```

the string must end exactly there.

Thus:

```text
alice@leetcode.com
```

✓

but

```text
alice@leetcode.com.cn
```

✗

---

# Complete Flow

Consider:

```text
alice_123@leetcode.com
```

Step-by-step:

```text
^
|
a
```

Matches:

```regex
[A-Za-z]
```

✓

---

Remaining:

```text
lice_123
```

Matches:

```regex
[A-Za-z0-9_.-]*
```

✓

---

Remaining:

```text
@leetcode.com
```

Matches:

```regex
@leetcode\.com
```

✓

---

End reached:

```text
$
```

✓

Final Result:

```text
MATCH
```

---

# Examples

## Valid

### Example 1

```text
alice@leetcode.com
```

✓

---

### Example 2

```text
a_b-c.123@leetcode.com
```

✓

---

### Example 3

```text
Z99@leetcode.com
```

✓

---

# Invalid Cases

### Starts with digit

```text
1alice@leetcode.com
```

Fails:

```regex
[A-Za-z]
```

✗

---

### Starts with underscore

```text
_alice@leetcode.com
```

✗

---

### Wrong domain

```text
alice@gmail.com
```

Fails:

```regex
@leetcode\.com
```

✗

---

### Extra extension

```text
alice@leetcode.com.cn
```

Fails:

```regex
$
```

✗

---

### Uppercase domain

```text
alice@leetcode.COM
```

Fails because of:

```sql
'c'
```

(case-sensitive mode)

✗

---

# Interview Takeaway

When solving regex problems:

| Symbol   | Meaning          |
| -------- | ---------------- |
| `^`      | Start of string  |
| `$`      | End of string    |
| `.`      | Any character    |
| `\.`     | Literal dot      |
| `*`      | Zero or more     |
| `+`      | One or more      |
| `?`      | Zero or one      |
| `[abc]`  | Any one of a,b,c |
| `[a-z]`  | Lowercase letter |
| `[A-Z]`  | Uppercase letter |
| `[0-9]`  | Digit            |
| `[^abc]` | Not a,b,c        |
| `( )`    | Grouping         |
| `\|`     | OR               |

For this problem, remember the pattern logically as:

```text
Start
↓
First character must be a letter
↓
Remaining username can contain letters, digits, _, ., -
↓
Must end with @leetcode.com
↓
End of string
```
