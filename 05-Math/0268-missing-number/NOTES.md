# 268. Missing Number

## Idea

The array holds n different numbers from `0..n` with one missing. After sorting, the first position where the value differs from the index is the missing number.

## How the code works

1. Sort ascending.
2. Loop `i` from 0 to n. Return the first `i` where `nums[i] != i`.
3. If all match, `nums[n]` is `undefined`, so it returns `n`.

Example: `[3,0,1]` → sorted `[0,1,3]` → at i=2 the value is 3 → answer 2.

## Complexity

- **Time: O(n log n)**, because sorting dominates; the search afterwards is only O(n).
- **Space: O(1)**, because no new array is made (the sort may use some internal memory).

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The sum of `0..n` is `n(n+1)/2`. Subtract the real sum and what is left is the missing number: **O(n)** time, O(1) space, and the input is not changed.

```ts
const n = nums.length;
return (n * (n + 1)) / 2 - nums.reduce((a, b) => a + b, 0);
```

Also remove the `console.log` and the unused `missingNum` variable.
