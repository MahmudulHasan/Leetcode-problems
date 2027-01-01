# 35. Search Insert Position

## Idea

Binary search: look at the middle of a sorted array and throw away the half that cannot contain the target.

## How the code works

1. If the target is larger than everything, return the length. If smaller than everything, return 0.
2. Take `mid` (`~~` just drops the decimals).
3. If the target falls between `nums[mid]` and `nums[mid+1]`, return `mid+1`.
4. If `nums[mid]` is the target, return `mid`.
5. Otherwise search the right half (`left = mid+1`) or the left half (`right = mid-1`).

Example: `[1,3,5,6]`, target 2 → mid is index 1 (3), go left; mid is index 0 (1), and 2 lies between 1 and 3 → 1.

## Complexity

- **Time: O(log n)**, because each step throws away half of the remaining range: 1,000,000 items need only about 20 steps.
- **Space: O(1)**, because only `left`, `right` and `mid`.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

All the special checks are unnecessary. When the loop ends, `left` is exactly the insert position:

```ts
let left = 0, right = nums.length - 1;
while (left <= right) {
    const mid = (left + right) >> 1;
    if (nums[mid] === target) return mid;
    if (nums[mid] < target) left = mid + 1;
    else right = mid - 1;
}
return left;
```
