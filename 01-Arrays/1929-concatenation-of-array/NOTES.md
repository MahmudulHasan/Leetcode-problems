# 1929. Concatenation of Array

## Idea

Return the array written twice in a row.

## How the code works

1. For each index `i`, write `nums[i]` at position `i`.
2. Also write it at position `i + n` (the second copy).

Example: `[1,2,1]` → `[1,2,1,1,2,1]`.

## Complexity

- **Time: O(n)**, because one loop over n items, writing two values each time.
- **Space: O(n)**, because the result has 2n items.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Same complexity, but much shorter: `return [...nums, ...nums];` or `return nums.concat(nums);`
