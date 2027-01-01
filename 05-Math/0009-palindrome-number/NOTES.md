# 9. Palindrome Number

## Idea

A palindrome reads the same both ways. Turn the number into a string, reverse it and compare.

## How the code works

1. `x.toString()` → split into characters → reverse → join.
2. Compare with the original string.

Example: `121` → `"121"` → true. `-121` → reversed is `"121-"` → false.

## Complexity

- **Time: O(d)**, because converting, splitting, reversing and joining each handle the d digits once.
- **Space: O(d)**, because the strings and array hold d characters.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The follow-up asks for no string. Reverse only **half** of the digits, for O(1) space:

```ts
if (x < 0 || (x % 10 === 0 && x !== 0)) return false;
let half = 0;
while (x > half) {
    half = half * 10 + (x % 10);
    x = Math.floor(x / 10);
}
return x === half || x === Math.floor(half / 10); // second case: odd number of digits
```
