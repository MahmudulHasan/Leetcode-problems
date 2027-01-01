# 1684. Count the Number of Consistent Strings

## Idea

A word is consistent if every letter in it is in `allowed`. A `Set` answers "is this letter allowed?" instantly.

## How the code works

1. Put the allowed letters in a `Set`.
2. For each word, `every` checks all its letters and stops at the first bad one.
3. Count the words that pass.

Example: `allowed = "ab"`, `words = ["ad","bd","aaab","baa","badab"]` → only `aaab` and `baa` → 2.

## Complexity

- **Time:** **O(a + L)**, where `a` is the length of `allowed` and `L` is the total number of letters in all words.
- **Space:** **O(k)**, where k is the longest word (`[...word]` makes a temporary array). The set holds at most 26 letters.

## What can be better

Optimal in time. Use `for (const char of word)` to avoid the temporary array.
