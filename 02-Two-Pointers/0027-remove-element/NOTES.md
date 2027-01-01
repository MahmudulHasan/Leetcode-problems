# 27. Remove Element

## Idea

Copy every value you want to **keep** to the front of the same array.

## How the code works

1. `i` reads each element. `nextIndex` is where the next kept value goes.
2. If `nums[i]` is not `val`, write it at `nextIndex` and move `nextIndex` forward.
3. Return `nextIndex`, the new length.

Example: `[3,2,2,3]`, `val = 3` → front becomes `[2,2]`, returns 2.

## Complexity

- **Time: O(n)**, because `i` moves through the array once.
- **Space: O(1)**, because the same array is reused.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already optimal. If `val` is very rare, you can swap matches with the last element and shrink the array, which does fewer writes (the order then changes, which the problem allows).
