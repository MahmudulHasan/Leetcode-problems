# 242. Valid Anagram

## Idea

Two words are anagrams if their letters, sorted, are identical.

## How the code works

1. Split each string into letters.
2. Sort them and join back into a string.
3. Compare the two strings.

Example: `"anagram"` and `"nagaram"` both sort to `"aaagmnr"` → true.

## Complexity

- **Time: O(n log n)**, because each string is split (n), sorted (n log n) and joined (n); sorting is the largest part.
- **Space: O(n)**, because the character arrays and sorted strings grow with the input.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Count the letters instead, for **O(n)**:

```ts
if (s.length !== t.length) return false;
const count = new Map<string, number>();
for (const c of s) count.set(c, (count.get(c) ?? 0) + 1);
for (const c of t) {
    const left = count.get(c);
    if (!left) return false;
    count.set(c, left - 1);
}
return true;
```
