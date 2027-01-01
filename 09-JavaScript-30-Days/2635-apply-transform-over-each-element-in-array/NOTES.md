# 2635. Apply Transform Over Each Element in Array

## Idea

Write your own `map`: build a new array by applying `fn` to every item.

## How the code works

1. Create an empty array.
2. For each index, store `fn(arr[i], i)`.
3. Return the new array. The original is not changed.

Example: `[1,2,3]` with `n => n + 1` → `[2,3,4]`.

## Complexity

- **Time: O(n)**, because `fn` is called once per element.
- **Space: O(n)**, because the new array is as long as the input.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already good. `const newArray = new Array(arr.length)` sets the size up front and gives a clearer type.
