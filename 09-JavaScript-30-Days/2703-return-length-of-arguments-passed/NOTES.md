# 2703. Return Length of Arguments Passed

## Idea

Return how many arguments a function received.

## How the code works

There is **no solution file** in this folder yet. A solution looks like this:

```ts
function argumentsLength(...args: unknown[]): number {
    return args.length;
}
```

The rest parameter `...args` collects all the arguments into an array, and `length` counts them.

Example: `argumentsLength(1, 2, 3)` → 3.

## Complexity

- **Time: O(n)**, because collecting n arguments takes n steps; reading `length` is instant.
- **Space: O(n)**, because the `args` array holds all n arguments.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Add the solution file to this folder.
