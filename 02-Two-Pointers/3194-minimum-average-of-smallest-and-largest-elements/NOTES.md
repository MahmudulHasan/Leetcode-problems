# 3194. Minimum Average of Smallest and Largest Elements

## Idea

Sort the numbers, repeatedly pair the smallest with the largest, and return the lowest average of those pairs.

## How the code works

1. Sort ascending.
2. Loop n/2 times: average the first and last elements, save it, then remove both (`shift` and `pop`).
3. Sort the averages and return the first (smallest) one.

Note: `n` is saved before the loop, so removing elements does not change the loop count.

Example: `[7,8,3,4,15,13,4,1]` → averages 8, 8, 8.5, 5.5 in that loop order → answer 5.5.

## Complexity

- **Time: O(n²)**, because the loop runs n/2 times and each `shift()` can move all remaining elements; sorting costs only O(n log n).
- **Space: O(n)**, because `averages` holds n/2 numbers.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Don't remove elements; move indexes instead, and keep the minimum as you go. This is **O(n log n)** time with no extra array:

```ts
nums.sort((a, b) => a - b);
let best = Infinity;
for (let l = 0, r = nums.length - 1; l < r; l++, r--) {
    best = Math.min(best, (nums[l] + nums[r]) / 2);
}
return best;
```
