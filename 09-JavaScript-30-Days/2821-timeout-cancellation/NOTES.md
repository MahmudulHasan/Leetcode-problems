# 2715. Timeout Cancellation

## Idea

Run a function after `t` milliseconds, and give the caller a way to cancel it before then.

## How the code works

1. `setTimeout` schedules `fn(...args)` and returns a timer id.
2. The returned function calls `clearTimeout` with that id.
3. Calling it before `t` ms stops `fn`. Calling it later does nothing.

## Complexity

- **Time:** **O(1)** to schedule and to cancel (not counting what `fn` does).
- **Space:** **O(k)** for k arguments held until the timer fires.

## What can be better

Already good. A more exact return type than `Function` is `() => void`.
