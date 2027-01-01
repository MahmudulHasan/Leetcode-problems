# 3289. The Two Sneaky Numbers of Digitville

## Idea

Exactly two numbers appear twice. Compare every pair and collect the values that match.

## How the code works

1. For each `i`, compare with every later `j`.
2. When two values are equal, push that value. Each repeated number matches once.

Example: `[0,3,2,1,3,2]` → `[3,2]`.

## Complexity

- **Time:** **O(n²)**.
- **Space:** **O(1)** extra (the answer always has two items).

## What can be better

Remember what you have seen, for **O(n)** time and O(n) space:

```ts
const seen = new Set<number>();
const result: number[] = [];
for (const x of nums) {
    if (seen.has(x)) result.push(x);
    else seen.add(x);
}
return result;
```
