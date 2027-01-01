# 1. Two Sum

## Idea

Try every pair until one adds up to `target`.

## How the code works

1. Pick index `i`.
2. Try every later index `j`.
3. If `nums[i] + nums[j] === target`, return `[i, j]`.

Example: `[2,7,11,15]`, `target = 9` → 2 + 7 → `[0,1]`.

## Complexity

- **Time: O(n²)**, because in the worst case every pair is tried, n(n−1)/2 pairs.
- **Space: O(1)**, because only the indexes `i` and `j`.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Use a hash map and look for the "partner" of each number. This is **O(n)** time and O(n) space:

```ts
const seen = new Map<number, number>(); // value -> index
for (let i = 0; i < nums.length; i++) {
    const j = seen.get(target - nums[i]);
    if (j !== undefined) return [j, i];
    seen.set(nums[i], i);
}
return [];
```
