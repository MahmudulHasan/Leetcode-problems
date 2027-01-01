# 771. Jewels and Stones

## Idea

Count how many stones are also jewels. Letters are case-sensitive.

## How the code works

1. Compare every jewel letter with every stone letter.
2. Count each match. Jewel letters are unique, so a stone is never counted twice.

Example: `jewels="aA"`, `stones="aAAbbbb"` → 3.

## Complexity

- **Time: O(J × S²)**, because for each of J jewels the inner loop runs S times, and each time its condition rebuilds an array of S stones.
- **Space: O(J + S)**, because the temporary arrays made by `split` (the old ones are discarded).

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Strings already have `.length`, and a `Set` removes the inner loop. This is **O(J + S)**:

```ts
const set = new Set(jewels);
let count = 0;
for (const stone of stones) if (set.has(stone)) count++;
return count;
```
