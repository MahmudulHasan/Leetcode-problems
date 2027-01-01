# Final Array State After K Multiplication Operations I

## Idea

Do exactly what the problem says `k` times: find the smallest number and multiply it.

## How the code works

1. Repeat `k` times.
2. Scan the array to find the index of the smallest value. Only a strictly smaller value replaces it, so ties keep the **first** one.
3. Multiply that element by `multiplier`.

Example: `[2,1,3,5,6]`, k=2, multiplier=2 → `[2,2,3,5,6]` → `[4,2,3,5,6]`.

## Complexity

- **Time: O(k × n)**, because each of the k operations scans all n numbers to find the smallest.
- **Space: O(1)**, because the input array is updated in place.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

With the small limits here this is fine. For large inputs, keep the values in a **min-heap** ordered by (value, index). Each operation is then O(log n), for **O(n + k log n)** total and O(n) space.
