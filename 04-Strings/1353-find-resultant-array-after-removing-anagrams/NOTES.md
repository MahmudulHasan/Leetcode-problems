# 2273. Find Resultant Array After Removing Anagrams

## Idea

Walk through the words and drop a word if it is an anagram of the last word you kept.

## How the code works

1. Keep the first word.
2. For each next word, compare it with the last kept word by sorting both.
3. If they are not anagrams, keep it.

Example: `["abba","baba","bbaa","cd","cd"]` → `["abba","cd"]`.

## Complexity

- **Time: O(n × L log L)**, because each of the n words is compared by sorting two words of length up to L.
- **Space: O(n + L)**, because up to n words in the result, plus temporary sorted copies of length L.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The last kept word is sorted again on every comparison. Remember its sorted form instead:

```ts
const result: string[] = [];
let lastKey = "";
for (const word of words) {
    const key = word.split('').sort().join('');
    if (key !== lastKey) result.push(word);
    lastKey = key;
}
return result;
```

The Big-O is the same, with about half the sorting.
