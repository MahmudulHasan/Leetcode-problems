# 2626. Array Reduce Transformation

## Idea

Write your own `reduce`: combine all items into one value using `fn`.

## How the code works

1. Start with `init`.
2. For each number, set `init = fn(init, number)`.
3. Return the final value. An empty array returns `init`.

Example: `[1,2,3,4]`, sum function, init 0 → 1, 3, 6, 10.

## Complexity

- **Time: O(n)**, because `fn` is called once per element.
- **Space: O(1)**, because one accumulated value.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The `if (nums.length == 0)` check is not needed, because the loop does nothing for an empty array:

```ts
let result = init;
for (const x of nums) result = fn(result, x);
return result;
```
