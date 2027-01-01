# 2620. Counter

## Idea

Return a function that remembers a number between calls. This is called a **closure**.

## How the code works

1. `createCounter(n)` returns an inner function.
2. The inner function can still use `n` after `createCounter` has finished.
3. `n++` returns the current value first, then adds 1.

Example: `createCounter(10)` → 10, 11, 12.

## Complexity

- **Time: O(1)**, because each call returns and increases one number.
- **Space: O(1)**, because each counter keeps only `n`.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Nothing to improve.
