# 2665. Counter II

## Idea

Return an object with three functions that share one private variable (a closure).

## How the code works

1. The variable starts at `init` and can only be reached through these functions.
2. `increment` adds 1 first, then returns.
3. `decrement` subtracts 1 first, then returns.
4. `reset` puts back `init` and returns it.

Example: init 5 → increment 6, reset 5, decrement 4.

## Complexity

- **Time: O(1)**, because every method does a single update.
- **Space: O(1)**, because only `init` and the current value are remembered.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Only naming: `current` says more than `samesamebutdifferent`.
