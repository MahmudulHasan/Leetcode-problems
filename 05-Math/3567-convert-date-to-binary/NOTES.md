# 3280. Convert Date to Binary

## Idea

Convert year, month and day to binary separately and keep the dashes.

## How the code works

1. Split on `-` into `[year, month, day]`.
2. `Number()` drops leading zeros, and `toString(2)` converts to binary.
3. Join with `-`.

Example: `"2080-02-29"` → `"100000100000-10-11101"`.

## Complexity

- **Time: O(1)**, because a date is always 10 characters, so there is a fixed amount of work.
- **Space: O(1)**, because a fixed small number of strings.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Nothing important. Shorter: `return date.split('-').map(p => (+p).toString(2)).join('-');`
