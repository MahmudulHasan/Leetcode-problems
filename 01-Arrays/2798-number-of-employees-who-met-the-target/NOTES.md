# 2798. Number of Employees Who Met the Target

## Idea

Count how many numbers are greater than or equal to `target`.

## How the code works

1. Start `count` at 0.
2. For each employee, if `hours[i] >= target`, increase `count`.

Example: `hours = [0,1,2,3,4]`, `target = 2` → 2, 3 and 4 qualify → 3.

## Complexity

- **Time: O(n)**, because each employee is compared with the target once.
- **Space: O(1)**, because only a counter.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal. Shorter form: `return hours.filter(h => h >= target).length;` (that builds a temporary array, so it uses O(n) space).
