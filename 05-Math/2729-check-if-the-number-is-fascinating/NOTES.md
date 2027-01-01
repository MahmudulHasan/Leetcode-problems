# 2729. Check if The Number is Fascinating

## Idea

Join `n`, `2n` and `3n`. The number is fascinating if that string uses each digit 1-9 exactly once.

## How the code works

1. Build `String(n) + String(2n) + String(3n)`.
2. Sort its characters.
3. It must equal `"123456789"`.

Example: `192` → `"192" + "384" + "576"` → sorted `123456789` → true.

## Complexity

- **Time: O(1)**, because n always has 3 digits, so the string has about 9 characters and the work is fixed.
- **Space: O(1)**, because the strings have a fixed small size.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The last two lines can be `return nStr.split("").sort().join("") === fascinating;`. The default sort is enough for single characters. Checking `nStr.length === 9` first would skip needless work.
