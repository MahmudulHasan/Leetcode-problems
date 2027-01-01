# 206. Reverse Linked List

## Idea

Walk the list once and turn every arrow to point backwards.

## How the code works

For each node:
1. Save the next node (or it would be lost).
2. Point the current node to `prev`.
3. Move `prev` and `current` one step forward.

When `current` is `null`, `prev` is the new head.

Example: `1→2→3` → `3→2→1`.

## Complexity

- **Time: O(n)**, because each node is visited once.
- **Space: O(1)**, because three pointers only.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already optimal. A recursive solution also works but uses O(n) stack space.
