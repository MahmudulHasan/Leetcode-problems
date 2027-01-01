# 2942. Find Words Containing Character

## Idea

Return the indexes of the words that contain the letter `x`.

## How the code works

1. Go through each word with its index.
2. Scan its letters. On the first match, save the index and `break`, so a word is listed only once.

Example: `words=["leet","code"]`, `x="e"` → `[0,1]`.

## Complexity

- **Time: O(S)**, because in the worst case every character of every word is checked.
- **Space: O(1)**, because apart from the returned indexes, only loop variables.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

`includes` replaces the inner loop:

```ts
const result: number[] = [];
words.forEach((word, i) => { if (word.includes(x)) result.push(i); });
return result;
```
