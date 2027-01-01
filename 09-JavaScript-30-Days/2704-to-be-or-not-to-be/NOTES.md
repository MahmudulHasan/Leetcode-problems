# 2704. To Be Or Not To Be

## Idea

A tiny testing helper: `expect(a).toBe(b)` or `expect(a).notToBe(b)`.

## How the code works

1. `expect(val)` remembers `val` and returns two functions.
2. `toBe(value)` returns true if both are strictly equal (`===`), otherwise it throws `"Not Equal"`.
3. `notToBe(value)` returns true if they differ, otherwise it throws `"Equal"`.

Example: `expect(5).toBe(5)` → true. `expect(5).notToBe(5)` → throws `"Equal"`.

## Complexity

- **Time: O(1)**, because one comparison.
- **Space: O(1)**, because only `val` is remembered.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Using `unknown` instead of `any` would keep type checking on. Nothing else to change.
