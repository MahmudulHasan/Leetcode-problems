# 1920. Build Array from Permutation

## Idea

Create `ans` where `ans[i] = nums[nums[i]]`: use the value at `i` as a second index.

## How the code works

1. For each index `i`, read `nums[i]`.
2. Use that number as an index into `nums` again and store the result.

Example: `[0,2,1,5,3,4]`. For i=1: `nums[1]=2`, `nums[2]=1`, so `ans[1]=1`. Full answer: `[0,1,2,4,5,3]`.

## Complexity

- **Time: O(n)**, because one step per index, and each step does two array reads.
- **Space: O(n)**, because `ans` is a second array of the same length.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The follow-up asks for **O(1)** extra space. Since values are in `0..n-1`, each slot can hold both the old and new value:

```ts
const n = nums.length;
for (let i = 0; i < n; i++) nums[i] += n * (nums[nums[i]] % n); // keep old, add new
for (let i = 0; i < n; i++) nums[i] = Math.floor(nums[i] / n);  // keep only new
return nums;
```
