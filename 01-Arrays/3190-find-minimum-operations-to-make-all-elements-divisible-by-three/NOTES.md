# 3190. Minimum Operations to Make All Elements Divisible by Three

## Idea

Any number is 0, 1 or 2 away from a multiple of 3 (remainder). If the remainder is 1, subtract 1. If it is 2, add 1. So every non-multiple needs exactly one operation.

## How the code works

1. Loop through the numbers.
2. If the number is 1, change it to 0 and count it.
3. Else if it is not divisible by 3, move it by -1 or +1 depending on the remainder and count it.

Example: `[1,2,3,4]` → 1, 2 and 4 each need one step → 3.

## Complexity

- **Time: O(n)**, because each number gets a fixed amount of work.
- **Space: O(1)**, because only a counter and a temporary remainder.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The code changes the numbers, but only the **count** is asked for. The `nums[i] === 1` branch is also a repeat of the remainder-1 case. All of it becomes:

```ts
let count = 0;
for (const x of nums) if (x % 3 !== 0) count++;
return count;
```

This also leaves the input unchanged.
