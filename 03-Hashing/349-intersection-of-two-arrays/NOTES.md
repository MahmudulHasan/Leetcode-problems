# 349. Intersection of Two Arrays

## Idea

Find values that are in both arrays, each listed once.

## How the code works

1. Put `nums1` in a `Set` for fast lookup.
2. Keep only the items of `nums2` found in that set.
3. Put the result in another `Set` to remove duplicates and turn it back into an array.

Example: `[1,2,2,1]` and `[2,2]` → `[2]`.

## Complexity

- **Time: O(n + m)**, because building a set, filtering and de-duplicating each touch every element once, and set lookups are constant on average.
- **Space: O(n + m)**, because the sets and arrays can hold all the input values.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The complexity is optimal. It can be written as `return [...new Set(nums2.filter(x => set.has(x)))];`, and descriptive names (`inFirst`, `common`) would read better than `set`, `arr`, `set2`.
