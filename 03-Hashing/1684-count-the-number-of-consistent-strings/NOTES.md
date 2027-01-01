# 1684. Count the Number of Consistent Strings

## Idea

A word is consistent if every letter in it is in `allowed`. A `Set` answers "is this letter allowed?" instantly.

## How the code works

1. Put the allowed letters in a `Set`.
2. For each word, `every` checks all its letters and stops at the first bad one.
3. Count the words that pass.

Example: `allowed = "ab"`, `words = ["ad","bd","aaab","baa","badab"]` → only `aaab` and `baa` → 2.

## Complexity

- **Time: O(a + L)**, because building the set reads the a allowed letters, then each of the L letters in all words is looked up once in constant time.
- **Space: O(k)**, because `[...word]` copies one word at a time (k = longest word); the set has at most 26 letters.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal in time. Use `for (const char of word)` to avoid the temporary array.
