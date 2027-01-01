# 485. Max Consecutive Ones

## Idea

Keep a running count of 1s. A 0 breaks the streak, so reset the count. Remember the longest streak seen.

## How the code works

1. If the element is 1, increase `count` and update `max` if needed.
2. Otherwise set `count` back to 0.

Example: `[1,1,0,1,1,1]` → streaks of 2 and 3 → answer 3.

## Complexity

- **Time: O(n)**, because a single pass over the array.
- **Space: O(1)**, because two counters, `count` and `max`.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already optimal. `max = Math.max(max, count)` is a slightly clearer way to update the maximum.
