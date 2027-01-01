# 13. Roman to Integer

## Idea

Normally add each symbol's value. But if a smaller symbol comes before a bigger one (like `IV`), it means "bigger minus smaller".

## How the code works

1. A lookup table stores the value of each symbol.
2. Look at the current symbol and the next one.
3. If the current one is smaller, add `next - current` and skip both.
4. Otherwise add the current value and move one step.

At the last symbol there is no next one (`undefined`), and the comparison is simply false.

Example: `"MCMXCIV"` → M 1000 + CM 900 + XC 90 + IV 4 = 1994.

## Complexity

- **Time: O(n)**, because each symbol is visited once and the table lookup is constant.
- **Space: O(n)**, because `split` makes an array of n characters.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Read the string directly for **O(1)** space. Subtract a symbol if a bigger one follows it:

```ts
const value: Record<string, number> = { I: 1, V: 5, X: 10, L: 50, C: 100, D: 500, M: 1000 };
let total = 0;
for (let i = 0; i < s.length; i++) {
    const v = value[s[i]];
    total += v < value[s[i + 1]] ? -v : v;
}
return total;
```
