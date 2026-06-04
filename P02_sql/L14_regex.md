# Complete Notes on Regex (Regular Expressions)

Regex (Regular Expression) is a pattern matching language used to search, validate, extract, and replace text.

Think of regex as:

```text
SQL -> Query Language for Databases

Regex -> Query Language for Strings
```

---

# Why Use Regex?

Common interview and real-world use cases:

### Validation

```text
Email Validation
Phone Number Validation
Password Validation
URL Validation
Username Validation
```

### Searching

```text
Find all numbers
Find words starting with A
Find dates
Find special characters
```

### Extraction

```text
Extract emails from text
Extract phone numbers
Extract URLs
```

### Replacement

```text
Replace multiple spaces
Remove special characters
```

---

# Regex Building Blocks

---

## 1. Literal Characters

Regex:

```regex
abc
```

Matches:

```text
abc
```

Examples:

```text
abc123
123abc
abcxyz
```

Contains "abc" → Match

---

# 2. Start Anchor (^)

```regex
^abc
```

Means:

```text
String must start with abc
```

Matches:

```text
abcdef
abc123
```

Does NOT match:

```text
123abc
xyzabc
```

---

# 3. End Anchor ($)

```regex
abc$
```

Means:

```text
String must end with abc
```

Matches:

```text
123abc
xyzabc
```

Does NOT match:

```text
abcdef
abc123
```

---

# 4. Exact Match

Combine both:

```regex
^abc$
```

Means:

```text
Entire string must be exactly abc
```

Matches:

```text
abc
```

Does NOT match:

```text
abcd
xabc
abcx
```

---

# 5. Dot (.)

```regex
.
```

Means:

```text
Any single character
```

Examples:

```regex
a.b
```

Matches:

```text
acb
a1b
a#b
axb
```

Does NOT match:

```text
ab
```

---

# Character Classes []

Character classes define a set of allowed characters.

---

## Any One Character

```regex
[abc]
```

Matches:

```text
a
b
c
```

Does NOT match:

```text
d
```

---

## Range

```regex
[a-z]
```

Matches:

```text
a to z
```

Examples:

```text
a
m
z
```

---

### Uppercase

```regex
[A-Z]
```

---

### Digits

```regex
[0-9]
```

Matches:

```text
0 1 2 3 4 5 6 7 8 9
```

---

### Multiple Ranges

```regex
[A-Za-z]
```

Matches:

```text
All alphabets
```

---

### Alphanumeric

```regex
[A-Za-z0-9]
```

Matches:

```text
Letters + Numbers
```

---

# Negation (^ inside [])

```regex
[^0-9]
```

Means:

```text
Anything except digits
```

Matches:

```text
a
#
@
```

Does NOT match:

```text
1
5
9
```

---

# Quantifiers

Quantifiers specify how many times a pattern may occur.

---

## *

```regex
*
```

Means:

```text
0 or more times
```

Example:

```regex
ab*
```

Matches:

```text
a
ab
abb
abbb
abbbb
```

---

## +

```regex
+
```

Means:

```text
1 or more times
```

Example:

```regex
ab+
```

Matches:

```text
ab
abb
abbb
```

Does NOT match:

```text
a
```

---

## ?

```regex
?
```

Means:

```text
0 or 1 time
```

Example:

```regex
colou?r
```

Matches:

```text
color
colour
```

---

# Exact Repetition {}

---

## Exactly N Times

```regex
[0-9]{5}
```

Means:

```text
Exactly 5 digits
```

Matches:

```text
12345
```

---

## Between Min and Max

```regex
[0-9]{2,5}
```

Means:

```text
2 to 5 digits
```

Matches:

```text
12
123
1234
12345
```

---

## At Least N

```regex
[0-9]{3,}
```

Means:

```text
3 or more digits
```

---

# OR Operator (|)

```regex
cat|dog
```

Matches:

```text
cat
dog
```

---

Example:

```regex
(male|female)
```

Matches:

```text
male
female
```

---

# Grouping ()

Used to group patterns.

Example:

```regex
(ab)+
```

Matches:

```text
ab
abab
ababab
```

---

# Escape Characters ()

Many regex symbols have special meanings.

To match them literally:

```regex
\.
\*
\+
\?
\$
\^
\(
\)
```

---

Example

Match:

```text
leetcode.com
```

Regex:

```regex
leetcode\.com
```

Without escaping:

```regex
leetcode.com
```

`.` means ANY character.

So it would match:

```text
leetcodeXcom
leetcode1com
```

which is wrong.

---

# Common Shortcuts

---

## \d

Digit

```regex
\d
```

Equivalent:

```regex
[0-9]
```

---

## \D

Non-digit

```regex
\D
```

Equivalent:

```regex
[^0-9]
```

---

## \w

Word character

```regex
\w
```

Equivalent:

```regex
[A-Za-z0-9_]
```

---

## \W

Non-word character

```regex
\W
```

---

## \s

Whitespace

```regex
\s
```

Matches:

```text
Space
Tab
Newline
```

---

## \S

Non-whitespace

```regex
\S
```

---

# Most Common Interview Patterns

---

## Email Validation

```regex
^[A-Za-z][A-Za-z0-9_.-]*@leetcode\.com$
```

Used in LeetCode 1517.

---

## Only Digits

```regex
^[0-9]+$
```

Examples:

```text
12345
987654
```

Valid

---

## Only Alphabets

```regex
^[A-Za-z]+$
```

---

## Username

```regex
^[A-Za-z0-9_]+$
```

Allows:

```text
ankit_123
john99
```

---

## Indian Mobile Number

```regex
^[6-9][0-9]{9}$
```

Examples:

```text
9876543210
```

Valid

---

## Pincode

```regex
^[0-9]{6}$
```

Examples:

```text
560001
```

---

## Date (YYYY-MM-DD)

```regex
^\d{4}-\d{2}-\d{2}$
```

Matches:

```text
2025-06-01
```

---

# How to Write Regex in Interviews

Follow this process:

### Step 1

Write requirements in English.

Example:

```text
Email must:
1. Start with letter
2. Allow letters/numbers/_/./-
3. End with @leetcode.com
```

---

### Step 2

Convert each requirement.

```text
Start with letter
↓
[A-Za-z]

Remaining chars
↓
[A-Za-z0-9_.-]*

Fixed domain
↓
@leetcode\.com
```

---

### Step 3

Add anchors.

```regex
^
[A-Za-z]
[A-Za-z0-9_.-]*
@leetcode\.com
$
```

Final:

```regex
^[A-Za-z][A-Za-z0-9_.-]*@leetcode\.com$
```

---

# Regex Cheat Sheet

| Regex    | Meaning          |
| -------- | ---------------- |
| `^`      | Start            |
| `$`      | End              |
| `.`      | Any character    |
| `\.`     | Literal dot      |
| `[abc]`  | a or b or c      |
| `[a-z]`  | Lowercase letter |
| `[A-Z]`  | Uppercase letter |
| `[0-9]`  | Digit            |
| `[^0-9]` | Not digit        |
| `*`      | 0 or more        |
| `+`      | 1 or more        |
| `?`      | 0 or 1           |
| `{n}`    | Exactly n        |
| `{m,n}`  | Between m and n  |
| `\|`     | OR               |
| `()`     | Grouping         |
| `\d`     | Digit            |
| `\w`     | Word character   |
| `\s`     | Space            |

### Golden Rule

When writing regex:

```text
1. Define the start (^)
2. Define allowed characters
3. Define repetitions (*,+,{})
4. Define fixed text
5. Define the end ($)
```

This step-by-step approach works for almost every regex problem in SQL interviews and LeetCode questions.
