# 88. Merge Sorted Array

## Idea

`nums1` has empty space at the end. Fill it from the **back** with the largest remaining value, so no unread value is overwritten.

## How the code works

1. `lastIndex` is the last slot of `nums1`.
2. Compare the last unused values `nums1[m-1]` and `nums2[n-1]`, write the larger one at `lastIndex`, and step back.
3. If `nums2` still has values, copy them. Values left in `nums1` are already in the right place.

Example: `nums1=[1,2,3,0,0,0]`, `nums2=[2,5,6]` → writes 6, 5, 3, 2, 2 → `[1,2,2,3,5,6]`.

## Complexity

- **Time: O(m + n)**, because every step writes one value at the back, and there are m+n slots.
- **Space: O(1)**, because `nums1` already has room, so no new array is made.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal. The two loops can be merged into one `while (n > 0)` that takes from `nums1` only when `m > 0 && nums1[m-1] > nums2[n-1]`.
