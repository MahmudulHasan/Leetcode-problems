# 1470. Shuffle the Array

## Idea

The array is `[x1..xn, y1..yn]`. Build `[x1,y1,x2,y2,...]` by picking one item from each half in turn.

## How the code works

1. Loop `i` from 0 to n-1.
2. `nums[i]` is from the first half and `nums[n+i]` is its partner in the second half.
3. Push both.

Example: `[2,5,1,3,4,7]`, n=3 → pairs (2,3), (5,4), (1,7) → `[2,3,5,4,1,7]`.

## Complexity

- **Time: O(n)**, because the loop runs n times and pushes two items each time, 2n steps in total.
- **Space: O(n)**, because the new array holds all 2n numbers.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already optimal in time. As a follow-up you can do it in **O(1)** extra space by packing two numbers into one slot with bit operations (values are at most 1000, so 10 bits each). It is harder to read, so this version is usually preferred.
