# Time and space complexity, in simple words

Complexity describes how the work (time) and the extra memory (space) **grow** when the input gets bigger. It is not a measure in seconds or bytes.

- **Time complexity:** how many steps the code takes.
- **Space complexity:** how much extra memory it needs, including the result it builds, unless a note says otherwise.

| Big-O | Name | If the input gets 10× bigger | Typical code |
|---|---|---|---|
| O(1) | constant | same work | a formula, one lookup |
| O(log n) | logarithmic | only a few more steps | binary search |
| O(√n) | square root | about 3× more work | checking for a prime |
| O(n) | linear | 10× more work | one loop |
| O(n log n) | linearithmic | a bit more than 10× | sorting |
| O(n²) | quadratic | 100× more work | a loop inside a loop |

## How to work it out

1. **One loop** over n items is O(n).
2. **Loops one after another** add: O(n + n) is still O(n), because constant factors are dropped.
3. **Loops inside loops** multiply: O(n × n) = O(n²).
4. **Halving** the remaining input each step is O(log n).
5. Keep only the **largest term**: O(n² + n) is O(n²).
6. Remember **hidden loops**: `indexOf`, `includes`, `split`, `shift` and `sort` all take time too.
7. For space, count what **grows with the input**: new arrays, sets, maps, strings. A few variables are O(1).

The letters (n, m, d, L, S) stand for input sizes. Each problem's `NOTES.md` says what they mean when it is not obvious.
