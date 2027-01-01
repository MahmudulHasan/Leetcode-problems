# 3065. Minimum Operations to Exceed Threshold Value I

## Idea

One operation removes the smallest element. You must keep removing until everything is at least `k`, so every element below `k` has to be removed, one operation each.

## How the code works

1. Loop through `nums`.
2. Count the elements that are smaller than `k`.
3. That count is the answer. No real removing or sorting is needed.

Example: `[2,11,10,1,3]`, `k = 10` → 2, 1 and 3 are below 10 → 3.

## Complexity

- **Time: O(n)**, because each number is compared with k once.
- **Space: O(1)**, because only a counter.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal. Counting is better than sorting and removing, which would be O(n log n) or worse.
