# Inverted Right-Angled Triangle (Left-Aligned)

This Python script prints an **inverted left-aligned right-angled triangle** using asterisks (`*`).

---

## What Is an Inverted Left-Aligned Triangle?

An **inverted left-aligned triangle** is a pattern where the right angle is at the **top-left corner**, and the number of stars decreases in each row from top to bottom.

---

## How It Works

1. Prompts the user to enter the number of rows (`n`).
2. Uses a `for` loop to iterate from `n` down to `1`.
3. In each iteration, prints that many asterisks (`*`).

**Core Logic:**
```python
for i in range(n, 0, -1):
    print("*" * i)
```

## Features

- Simple and beginner-friendly.

- Demonstrates reverse looping in Python.

- Useful for pattern-based programming practice and DSA preparation.

## How to Run

Save the file as inverted_left_triangle.py and run it:

```bash
python inverted_left_triangle.py
```
