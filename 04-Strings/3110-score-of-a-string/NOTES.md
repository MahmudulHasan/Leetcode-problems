# 3110. Score of a String

## Idea

Add up the differences between the character codes of neighbouring letters.

## How the code works

1. Loop over every neighbouring pair (stop one before the end).
2. `charCodeAt` gives the ASCII number of a letter.
3. Add the absolute difference.

Example: `"hello"` (104,101,108,108,111) → 3 + 7 + 0 + 3 = 13.

## Complexity

- **Time:** **O(n)**.
- **Space:** **O(1)**.

## What can be better

Already optimal.
