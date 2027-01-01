# 2667. Create Hello World Function

## Idea

A function that returns another function.

## How the code works

`createHelloWorld()` returns a function that always returns `"Hello World"`, whatever arguments it gets.

## Complexity

- **Time: O(1)**, because it just returns a fixed string.
- **Space: O(1)**, because nothing grows with the input.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

`...args` is never used, so it can be removed: `return () => "Hello World";`
