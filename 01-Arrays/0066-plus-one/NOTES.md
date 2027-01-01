# 66. Plus One

## Idea

A number is stored as an array of digits. Add 1 to it the same way you would on paper, starting from the last digit.

## How the code works

1. Walk the array from right to left.
2. If the digit is less than 9, add 1 and return. Nothing else changes.
3. If the digit is 9, it becomes 0 and the 1 is carried to the digit on the left (the next loop step).
4. If the loop ends, every digit was 9, so put a `1` in front.

Example: `[1,2,9]` → the 9 becomes 0, then 2 becomes 3 → `[1,3,0]`.
Example: `[9,9]` → both become 0, then add 1 in front → `[1,0,0]`.

## Complexity

- **Time: O(n)**, because in the worst case (all 9s) the loop visits every one of the n digits; otherwise it stops early.
- **Space: O(n)**, because only the all-9s case builds a new array of n+1 digits; every other case changes the input and uses O(1).

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

This is already optimal. Note that it changes the input array; copy it first (`[...digits]`) if the caller still needs the original.
