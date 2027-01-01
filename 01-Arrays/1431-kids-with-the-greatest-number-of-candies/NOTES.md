# 1431. Kids With the Greatest Number of Candies

## Idea

For each kid, check: if they get all the extra candies, do they have at least as many as the current maximum?

## How the code works

1. Find the largest value with `Math.max(...candies)`.
2. For each kid, compare `candies[i] + extraCandies` with that maximum.
3. Push `false` if it is smaller, otherwise `true`.

Example: `candies = [2,3,5]`, `extra = 2`. Max is 5. Totals are 4, 5, 7 → `[false, true, true]`.

## Complexity

- **Time: O(n)**, because one pass finds the maximum and a second pass checks each kid; n + n is still O(n).
- **Space: O(n)**, because the answer array holds one boolean per kid.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The if/else can be one line with `map`:

```ts
const max = Math.max(...candies);
return candies.map(c => c + extraCandies >= max);
```

The complexity stays the same; the code is just easier to read.
