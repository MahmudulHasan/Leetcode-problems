# 26. Remove Duplicates from Sorted Array

## Idea

Because the array is sorted, equal values sit next to each other. Use one pointer to read and another (`k`) to write the unique values at the front.

## How the code works

1. The first element is always unique, so `k` starts at 1.
2. `i` reads from index 1. If `nums[i]` differs from the one before it, it is new: write it at `nums[k]` and increase `k`.
3. Return `k`, the number of unique values. The first `k` slots hold them.

Example: `[1,1,2,2,3]` → front becomes `[1,2,3]`, returns 3.

## Complexity

- **Time: O(n)**, because `i` moves through the array once.
- **Space: O(1)**, because values are moved inside the same array; only `i` and `k` are added.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already optimal. It assumes the array is not empty (the problem guarantees this). For an empty array you would need `if (!nums.length) return 0;`.
