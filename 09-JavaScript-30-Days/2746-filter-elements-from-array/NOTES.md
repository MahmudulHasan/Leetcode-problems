# 2634. Filter Elements from Array

## Idea

Keep the items for which `fn(item, index)` is truthy.

## How the code works

1. The built-in `arr.filter` visits each item.
2. For each one it calls `fn(arr[i], i)` and keeps the item if the result is truthy.

Example: `[0,10,20,30]` with `n => n > 10` → `[20,30]`.

## Complexity

- **Time: O(n)**, because `fn` runs once per element.
- **Space: O(n)**, because the result can hold all n elements.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The problem asks you to solve it **without `Array.filter`**, which this code uses. Write the loop yourself:

```ts
const result: number[] = [];
for (let i = 0; i < arr.length; i++) {
    if (fn(arr[i], i)) result.push(arr[i]);
}
return result;
```
