# 2769. Find the Maximum Achievable Number

## Idea

In each step you can decrease `x` by 1 while increasing `num` by 1, closing a gap of 2.

## How the code works

With `t` steps the largest gap you can close is `2t`, so the answer is `num + 2t`.

Example: `num=4`, `t=1` → 6.

## Complexity

- **Time: O(1)**, because one calculation.
- **Space: O(1)**, because nothing is stored.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal.
