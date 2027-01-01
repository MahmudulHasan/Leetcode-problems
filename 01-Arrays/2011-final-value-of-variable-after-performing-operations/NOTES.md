# 2011. Final Value of Variable After Performing Operations

## Idea

Start at 0. Each operation either adds 1 (`++X`, `X++`) or subtracts 1 (`--X`, `X--`).

## How the code works

1. Go through every operation.
2. If it is `X++` or `++X`, add 1. Otherwise subtract 1.

Example: `["--X","X++","X++"]` → -1, 0, 1 → answer 1.

## Complexity

- **Time: O(n)**, because each of the n operations is checked once.
- **Space: O(1)**, because only the number `value` is stored.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Every operation has `+` or `-` as its middle character, so one check is enough. `for...of` also removes the unused index:

```ts
let value = 0;
for (const op of operations) value += op[1] === '+' ? 1 : -1;
return value;
```
