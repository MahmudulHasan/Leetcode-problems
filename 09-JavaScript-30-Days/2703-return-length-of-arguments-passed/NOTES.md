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

- **Time:** **O(n)** for n arguments (to collect them; reading `length` is O(1)).
- **Space:** **O(n)** for the `args` array.

## What can be better

Add the solution file to this folder.
