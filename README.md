# Tip Calculator

A simple command-line Python program that calculates how much each person should pay when splitting a restaurant bill, including tip.

---

## Project Overview

This was a beginner Python project focused on learning core fundamentals: type casting with `float()` and `int()`, using the `round()` function, applying PEMDAS (order of operations) in a formula, and using f-strings for clean output.

---

## What I Learned

### 1. Type Casting

`input()` always returns a string, even when the user types a number. Before doing any math, the values need to be converted to the right numeric type:

- `float()` was used for the bill — because totals can include cents (e.g. `$47.50`)
- `int()` was used for the tip percentage and number of people — whole numbers only

Without this conversion, Python would throw a `TypeError` when trying to do arithmetic on a string.

### 2. The `round()` Function

Floating-point arithmetic in Python can produce long, messy decimals like `$12.749999999...`. The `round()` function takes two arguments — the number to round and the number of decimal places — to produce a clean currency value:

```python
round(payment, 2)
```

This ensures the output always looks like a real dollar amount.

### 3. PEMDAS — Order of Operations

The core formula puts Python's order of operations to work:

```python
payment = round((bill / people) * (1 + (tip/100)), 2)
```

Python evaluates this left to right, respecting parentheses first:

1. `tip / 100` — converts the percentage to a decimal (e.g. `15` → `0.15`)
2. `1 + 0.15` — builds the tip multiplier (`1.15`)
3. `bill / people` — calculates each person's share before tip
4. Multiply both results to get the final per-person total

Without the parentheses, Python's default precedence would produce the wrong answer entirely.

### 4. f-Strings

An f-string (formatted string literal) lets you embed variables directly inside a string using `{}` curly braces, rather than joining pieces together with `+`. The `f` prefix before the quote tells Python to look for expressions inside the string:

```python
print(f"Each person should pay ${payment}")
```

This is cleaner and easier to read than string concatenation.

---

## Code

```python
print("Welcome to the tip calculator!")
bill = float(input("What was the total bill? $"))
tip = int(input("What percentage tip would you like to give? 10 12 15 "))
people = int(input("How many people to split the bill? "))

payment = round((bill / people) * (1 + (tip/100)), 2)

print(f"Each person should pay ${payment}")
```

---

## Example Output

```
Welcome to the tip calculator!
What was the total bill? $85.50
What percentage tip would you like to give? 10 12 15  15
How many people to split the bill? 4
Each person should pay $24.56
```
