# 4. Median of Two Sorted Arrays

## Idea

Join both arrays, sort them and take the middle.

## How the code works

1. Put both arrays into one.
2. Sort it.
3. Odd length: return the middle element. Even length: return the average of the two middle elements.

Example: `[1,2]` and `[3,4]` → `[1,2,3,4]` → (2+3)/2 = 2.5.

## Complexity

- **Time: O((m+n) log(m+n))**, because the arrays are joined (m+n) and then sorted, which is the slowest part.
- **Space: O(m + n)**, because a new array holds all values from both inputs.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The problem **requires O(log(m+n))**, so this solution does not meet that rule even though it is accepted. The intended method is a binary search on the shorter array, finding a cut where everything on the left is ≤ everything on the right. That is **O(log(min(m,n)))** time and O(1) space:

```ts
if (nums1.length > nums2.length) [nums1, nums2] = [nums2, nums1];
const m = nums1.length, n = nums2.length;
const half = (m + n + 1) >> 1; // size of the left side
let lo = 0, hi = m;
while (lo <= hi) {
    const i = (lo + hi) >> 1; // items taken from nums1
    const j = half - i;       // items taken from nums2
    const l1 = i > 0 ? nums1[i - 1] : -Infinity;
    const r1 = i < m ? nums1[i] : Infinity;
    const l2 = j > 0 ? nums2[j - 1] : -Infinity;
    const r2 = j < n ? nums2[j] : Infinity;
    if (l1 > r2) hi = i - 1;
    else if (l2 > r1) lo = i + 1;
    else if ((m + n) % 2) return Math.max(l1, l2);
    else return (Math.max(l1, l2) + Math.min(r1, r2)) / 2;
}
return 0; // not reached for sorted input
```
