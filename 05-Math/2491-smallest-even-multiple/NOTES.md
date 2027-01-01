# 2413. Smallest Even Multiple

## Idea

Find the smallest number divisible by both 2 and `n`.

## How the code works

1. If `n` is even, it already works.
2. If `n` is odd, the answer is `2 × n`.

Example: `5` → 10. `6` → 6.

## Complexity

- **Time: O(1)**, because one remainder check and at most one multiplication.
- **Space: O(1)**, because nothing grows with n.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal. It can be written as `return n % 2 === 0 ? n : n * 2;`.
