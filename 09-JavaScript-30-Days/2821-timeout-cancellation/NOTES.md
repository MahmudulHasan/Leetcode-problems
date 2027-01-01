# 2715. Timeout Cancellation

## Idea

Run a function after `t` milliseconds, and give the caller a way to cancel it before then.

## How the code works

1. `setTimeout` schedules `fn(...args)` and returns a timer id.
2. The returned function calls `clearTimeout` with that id.
3. Calling it before `t` ms stops `fn`. Calling it later does nothing.

## Complexity

- **Time: O(1)**, because setting and clearing a timer are single operations (the work inside `fn` is not counted).
- **Space: O(k)**, because the k arguments are kept until the timer fires or is cancelled.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already good. A more exact return type than `Function` is `() => void`.
