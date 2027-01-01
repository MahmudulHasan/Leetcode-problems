# Count Pairs Whose Sum is Less than Target

## Idea

Check every pair once and count those with a sum below `target`.

## How the code works

1. The outer loop picks the first number at `i`.
2. The inner loop starts at `i+1`, so a pair is never counted twice and a number is never paired with itself.
3. Count the pair if the sum is less than `target`.

Example: `[-1,1,2,3,1]`, `target = 2` → 3 pairs.

## Complexity

- **Time: O(n²)**, because every pair is checked: (n−1) + (n−2) + ... + 1 = n(n−1)/2 pairs, which grows like n².
- **Space: O(1)**, because only a counter.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Sort, then use two pointers for **O(n log n)**:

```ts
nums.sort((a, b) => a - b);
let l = 0, r = nums.length - 1, count = 0;
while (l < r) {
    if (nums[l] + nums[r] < target) { count += r - l; l++; } // l pairs with everything up to r
    else r--;
}
return count;
```
