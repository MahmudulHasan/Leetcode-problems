# Permutation Difference between Two Strings

## Idea

Each letter appears once in `s`, and `t` is a shuffle of `s`. Add up how far each letter moved.

## How the code works

1. For each position `i` in `t`, find where that letter is in `s` with `indexOf`.
2. Add the absolute difference of the two positions.

Example: `s="abc"`, `t="bac"` → b moved 1, a moved 1, c moved 0 → 2.

## Complexity

- **Time: O(n²)**, because for each of the n letters, `indexOf` may scan all of `s`.
- **Space: O(1)**, because only a running sum (single characters are constant size).

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Record each letter's position once, for **O(n)**:

```ts
const pos = new Map<string, number>();
for (let i = 0; i < s.length; i++) pos.set(s[i], i);
let sum = 0;
for (let i = 0; i < t.length; i++) sum += Math.abs(pos.get(t[i])! - i);
return sum;
```
