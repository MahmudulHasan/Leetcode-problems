# 771. Jewels and Stones

## Idea

Count how many stones are also jewels. Letters are case-sensitive.

## How the code works

1. Compare every jewel letter with every stone letter.
2. Count each match. Jewel letters are unique, so a stone is never counted twice.

Example: `jewels="aA"`, `stones="aAAbbbb"` → 3.

## Complexity

- **Time:** Worse than it looks: **O(J × S²)** for J jewels and S stones. `stones.split("")` sits in the loop condition, so a new array of all the stones is built on **every** inner step (the same happens with `jewels` in the outer loop).
- **Space:** **O(S + J)** for the temporary arrays.

## What can be better

Strings already have `.length`, and a `Set` removes the inner loop. This is **O(J + S)**:

```ts
const set = new Set(jewels);
let count = 0;
for (const stone of stones) if (set.has(stone)) count++;
return count;
```
