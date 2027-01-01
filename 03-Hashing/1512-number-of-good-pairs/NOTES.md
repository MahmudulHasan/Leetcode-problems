# 1512. Number of Good Pairs

## Idea

A good pair is two equal numbers at different positions (`i < j`). Check every pair.

## How the code works

1. For each `i`, look at every later `j`.
2. If the values are equal, count it.

Example: `[1,2,3,1,1,3]` → three 1s give 3 pairs, two 3s give 1 pair → 4.

## Complexity

- **Time: O(n²)**, because every pair is compared, n(n−1)/2 pairs.
- **Space: O(1)**, because only a counter.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

When you meet a number, it forms one pair with every earlier copy of it. Keep a tally for **O(n)**:

```ts
const seen = new Map<number, number>();
let pairs = 0;
for (const x of nums) {
    const c = seen.get(x) ?? 0;
    pairs += c;
    seen.set(x, c + 1);
}
return pairs;
```

Also, `&& i < j` in the current code is always true, because `j` starts at `i+1`.
