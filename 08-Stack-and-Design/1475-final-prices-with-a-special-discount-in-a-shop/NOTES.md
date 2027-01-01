# 1475. Final Prices With a Special Discount in a Shop

## Idea

The discount for an item is the first later price that is less than or equal to it.

## How the code works

1. For each item, look to the right.
2. At the first price `<=` the current one, subtract it and stop.
3. Push the final price.

Changing `prices[i]` is safe because later steps only read positions after `i`.

Example: `[8,4,6,2,3]` → `[4,2,4,2,3]`.

## Complexity

- **Time: O(n²)**, because for each item the inner loop may scan all later items.
- **Space: O(n)**, because `finalArr` holds one price per item.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Use a **monotonic stack** of indexes still waiting for a discount, for **O(n)**:

```ts
const result = [...prices];
const waiting: number[] = [];
for (let i = 0; i < prices.length; i++) {
    while (waiting.length && prices[waiting[waiting.length - 1]] >= prices[i]) {
        result[waiting.pop()!] -= prices[i];
    }
    waiting.push(i);
}
return result;
```
