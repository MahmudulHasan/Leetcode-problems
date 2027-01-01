# 2894. Divisible and Non-divisible Sums Difference

## Idea

Add the numbers from 1 to n into two groups: divisible by `m` and not divisible. Return the difference.

## How the code works

1. Loop `i` from 1 to n.
2. If `i % m != 0` add it to `sum1`, else to `sum2`.
3. Return `sum1 - sum2`.

Example: `n=10`, `m=3` → 37 - 18 = 19.

## Complexity

- **Time: O(n)**, because the loop runs from 1 to n.
- **Space: O(1)**, because two running sums.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Use formulas for **O(1)** time. The multiples of `m` are `m × (1..k)` with `k = floor(n / m)`:

```ts
const k = Math.floor(n / m);
const total = (n * (n + 1)) / 2;
const divisible = (m * k * (k + 1)) / 2;
return total - 2 * divisible;
```
