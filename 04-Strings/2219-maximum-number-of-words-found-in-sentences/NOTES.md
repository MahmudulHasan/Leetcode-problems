# 2114. Maximum Number of Words Found in Sentences

## Idea

Words are separated by single spaces, so the word count is the number of pieces after splitting on a space.

## How the code works

1. Split each sentence on `" "`.
2. Keep the largest number of pieces.

Example: `["alice and bob", "this is great thanks"]` → 3 and 4 → 4.

## Complexity

- **Time: O(S)**, because splitting reads every character of every sentence once (S = total characters).
- **Space: O(L)**, because the split array for one sentence at a time (L = longest sentence).

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

To avoid building arrays, count the spaces in each sentence and add 1 (O(1) space). The current code is clear and good enough.
