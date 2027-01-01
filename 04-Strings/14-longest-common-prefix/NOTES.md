# 14. Longest Common Prefix

## Idea

Start by guessing that the whole first word is the prefix, then shorten the guess until every word starts with it.

## How the code works

1. `prefix = strs[0]`.
2. For each other word, while the word does not start with `prefix` (`indexOf(prefix) !== 0`), cut the last letter off.
3. If the prefix becomes empty, return `""`.

Example: `["flower","flow","flight"]` → `flower` → `flow` → `fl`.

## Complexity

- **Time: O(S + L²)**, because words are read to find the prefix (S = all characters), and each time the prefix is cut by one letter it is copied and compared again, up to L times. `indexOf` can search a whole word, so the worst case is higher.
- **Space: O(L)**, because only the shrinking prefix string.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Use `startsWith`, which only checks the beginning. Or compare column by column, which is **O(S)** and stops at the first difference:

```ts
for (let i = 0; i < strs[0].length; i++) {
    for (const s of strs) {
        if (s[i] !== strs[0][i]) return strs[0].slice(0, i);
    }
}
return strs[0];
```
