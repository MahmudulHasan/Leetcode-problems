# 2723. Add Two Promises

## Idea

Wait for two promises and return the sum of their values.

## How the code works

1. `Promise.all` waits for both at the same time, not one after the other.
2. The two results are unpacked into `val1` and `val2`.
3. Return the sum. An `async` function wraps it in a promise.

If either promise fails, the whole call fails.

Example: promises of 2 and 2 → 4.

## Complexity

- **Time:** **O(1)** work. The waiting time is that of the slower promise.
- **Space:** **O(1)**.

## What can be better

Nothing to improve. The return type is normally written `Promise<number>` (here `P` is the same thing).
