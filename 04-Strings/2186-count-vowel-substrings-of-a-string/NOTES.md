# 2062. Count Vowel Substrings of a String

## Idea

Count substrings that contain **only** vowels and have all five of them.

## How the code works

1. Start a substring at every vowel `i`.
2. Extend it to the right, adding letters to a `Set`.
3. Each time the set has all 5 vowels, count it.
4. Stop at the first consonant.

Example: `"aeiouu"` → `"aeiou"` and `"aeiouu"` → 2.

## Complexity

- **Time: O(n²)**, because from each starting vowel the inner loop may run to the end of the word.
- **Space: O(1)**, because the set never holds more than 5 letters.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Fine for n ≤ 100. A **O(n)** sliding window remembers the last position of each vowel and of the last consonant:

```ts
const last: Record<string, number> = { a: -1, e: -1, i: -1, o: -1, u: -1 };
let bad = -1, count = 0;
for (let i = 0; i < word.length; i++) {
    const c = word[i];
    if (c in last) {
        last[c] = i;
        // valid starts: after the last consonant, up to the oldest of the five
        count += Math.max(0, Math.min(...Object.values(last)) - bad);
    } else bad = i;
}
return count;
```
